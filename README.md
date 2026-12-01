# 🦾 FAIRINO FR5 무인 선물 세트 키팅 로봇 — 작업 흐름·예외 복구 노드 개발

> ROS 2 Humble 기반 로봇 팔 키팅 셀에서 **주문 한 건의 흐름을 지휘하고, 실패했을 때 복구하는 작업 흐름 노드**를 설계하고 구현했습니다.
> 4인 팀 프로젝트에서 **작업 흐름·복구 파트**를 맡았습니다.

<!-- TODO(시연 자료): 촬영 후 images/ 에 넣고 아래 주석을 풉니다.
<p align="center">
  <img src="images/order_demo.gif" width="49%" alt="주문 한 건이 완성되는 시연"/>
  <img src="images/recovery_demo.gif" width="49%" alt="오류 주입 뒤 자동 재시도로 복구되는 시연"/>
</p>
<p align="center"><sub>왼쪽: 주문 접수부터 상자 완성까지 · 오른쪽: 빈손 집기를 주입한 뒤 자동 재시도로 복구되는 장면</sub></p>
-->

---

## 📌 한눈에 보기

| 항목 | 내용 |
| :--- | :--- |
| 프로젝트 | 무인 선물 세트 키팅 로봇 |
| 기간 | 2026.11.18 ~ 2026.12.03 (교육과정 팀 프로젝트) |
| 인원 | 4명 (비전 / 모션 / **작업 흐름·복구 — 본인** / 화면·데이터) |
| 플랫폼 | FAIRINO FR5 협동로봇, 전동 그리퍼, RealSense D435(손목 카메라), USB 웹캠 |
| 본인 담당 | `kitting_task_manager`(작업 흐름 노드), `kitting_fake`(가짜 노드·오류 주입), 공용 인터페이스 `kitting_interfaces` 정의 |
| 사용 기술 | `Python 3.10` `ROS 2 Humble` `rclpy` `py_trees` `pytest` `PyYAML` `ruff` `Git` |

---

## 🧭 프로젝트 개요

사람이 상주하지 않는 작업 공간에서 운영자가 화면으로 선물 세트를 주문하면, 로봇 팔이 빈 상자를 꺼내 지그에 놓고 손목 카메라로 보관 테이블의 블록을 찾아 집어 상자의 맞는 구멍에 넣습니다. 다 넣은 뒤에는 상자를 검사하고, 잘못된 곳이 있으면 고친 다음 결과를 기록합니다.

비전 노드는 "무엇이 어디 있는지"만 답하고, 모션 노드는 "시킨 동작"만 수행합니다. **지금 무엇을 할 차례인지, 실패했을 때 다시 할지 멈출지**를 정하는 것이 제가 만든 작업 흐름 노드입니다.

---

## 🏗️ 시스템 구조와 작업 흐름 노드의 위치

화면은 작업 흐름 노드하고만 주고받고, 작업 흐름 노드가 비전과 모션을 부릅니다. 예외는 화면 E-STOP 하나로, 이것만 화면이 모션 노드를 직접 부릅니다.

```mermaid
flowchart TB
    UI["🖥️ 관리자 화면<br/>kitting_dashboard"]
    TM["🧠 kitting_task_manager<br/>주문 검사 · 순서 계획<br/>행동 트리 · 재시도 판단<br/>재고 · 보고서"]
    VIS["kitting_vision<br/>손목 카메라"]
    MOT["kitting_motion<br/>FR5 · 그리퍼"]
    REC["kitting_recorder<br/>SQLite · 보고서"]
    FAKE["kitting_fake<br/>가짜 비전 · 가짜 모션<br/>오류 주입"]

    UI -- "주문 · 버튼" --> TM
    TM -- "상태 · 버튼 창 · 재고" --> UI
    TM -- "서비스 5종" --> VIS
    TM -- "액션 3종 · 서비스 3종" --> MOT
    TM -- "주문 보고서" --> REC
    UI == "화면 E-STOP" ==> MOT
    VIS -.- FAKE
    MOT -.- FAKE

    style TM fill:#E3EBFD,stroke:#1D4ED8,color:#1F2937
    style FAKE fill:#E3EBFD,stroke:#1D4ED8,color:#1F2937
```

<sub>파란색이 본인 담당 패키지입니다. 점선은 가짜 모드에서 kitting_fake 가 비전·모션 자리를 대신한다는 뜻입니다.</sub>

| 방향 | 인터페이스 |
| :--- | :--- |
| 화면 → 작업 흐름 | 서비스 `/order/submit`, `/operator/command`, `/inventory/request_scan` |
| 작업 흐름 → 화면 | 토픽 `/task/state`, `/task/prompt`, `/task/event`, `/inventory/state` |
| 작업 흐름 → 비전 | 서비스 5종 (보정 점검, 블록 찾기, 재고 세기, 상자 찾기, 상자 검사) |
| 작업 흐름 → 모션 | 액션 3종 (GoPose, Pick, Place), 서비스 3종 (도달 확인, 그리퍼 상태, 정지 해제) |
| 모션 → 작업 흐름 | 토픽 `/robot/status` (10 Hz) |
| 작업 흐름 → 기록 | 토픽 `/task/order_report` |

상태(`/task/state`), 버튼 창(`/task/prompt`), 재고(`/inventory/state`)는 **reliable + transient local(depth 1)** 로 발행했습니다. 화면이 나중에 켜지거나 새로 고쳐져도 마지막 상태를 바로 받습니다.

---

## 💡 구현 내용

### 1. 판단과 ROS 통신을 나눈 구조

로봇이 없어도 시험할 수 있어야 했기 때문에, **판단하는 코드는 rclpy 를 import 하지 않는 순수 Python 모듈**로 따로 뺐습니다. `node.py` 는 그 판단을 토픽·서비스·액션에 잇는 일만 합니다.

```
kitting_task_manager/
├── node.py            # ROS 연결: 토픽·서비스·액션, 트리 tick, 상태 발행
├── cell_state.py      # 셀 상태 기계 (전이표)
├── validate.py        # 주문 검사 (상자·구멍·품목·재고)
├── planner.py         # 구멍을 채울 순서
├── policy.py          # 결과 코드 → 재시도·정지·보충 대기, 정지 뒤 재개 지점
├── prompt.py          # 관리자 버튼 창 (상황별 버튼과 문장)
├── inventory.py       # 자리별 재고와 경고 단계
├── report.py          # 시도 기록과 주문 보고서
├── order.py           # 주문 데이터 (OrderContext, HoleJob)
├── config.py          # YAML 읽기와 검사, 단위 변환 (mm·deg → m·rad)
├── codes.py           # 인터페이스 상수의 순수 Python 사본
└── tree/
    ├── behaviours.py  # 트리의 잎: ServiceCall, ActionCall, Check
    └── trees.py       # 단계별 트리 조립
```

결과 코드와 상태 번호는 빌드된 인터페이스 패키지 안에만 있어서, 같은 숫자를 `codes.py` 에 한 번 더 적어 두었습니다. 두 곳의 숫자가 어긋나지 않도록 실제 메시지 상수와 비교하는 시험(`test_codes_sync.py`)을 함께 두었습니다.

### 2. 멈추지 않는 행동 트리 (py_trees)

주문 한 건은 `순서 계획 → 상자 꺼내기 → 전체 보기 → 구멍마다 반복 → 완성 상자 검사 → 복구 → 보고서` 순서로 진행합니다. 단계마다 py_trees 트리를 만들어 10 Hz 로 tick 합니다.

구멍 하나를 채우는 트리는 여섯 단계입니다. 집은 뒤에 자리를 다시 보고, 옮기는 중간에 그리퍼 간격을 확인하고, 넣은 직후에 구멍을 다시 봅니다.

```mermaid
flowchart TB
    subgraph S1[" "]
        direction LR
        A["① 자리 관찰<br/>DetectBlock"] --> B["② 집기<br/>Pick"] --> C["③ 자리 다시 보기<br/>개수 변화 확인"]
    end
    subgraph S2[" "]
        direction LR
        D["④ 이송 중 확인<br/>그리퍼 간격"] --> E["⑤ 구멍에 넣기<br/>Place"] --> F["⑥ 끼운 직후 확인<br/>InspectBox"]
    end
    S1 --> S2
    S2 -- "합격" --> G(["다음 구멍"])

    style S1 fill:transparent,stroke:#9CA3AF
    style S2 fill:transparent,stroke:#9CA3AF
```

어느 단계에서든 실패하면 그 결과 코드를 `policy.decide` 에 넘겨, 다시 시도할지 멈출지 보충을 기다릴지를 정합니다(3번).

노드가 단일 스레드라서, 콜백 안에서 응답을 기다리면 tick 과 다른 콜백이 모두 멈춥니다. 그래서 트리의 잎은 `call_async` / `send_goal_async` 로 보내기만 하고, 응답이 올 때까지 `RUNNING` 을 돌려줍니다. 시간 제한도 잎이 스스로 세고, 넘으면 액션은 취소를 요청한 뒤 206(응답 없음)으로 끝냅니다.

```python
# tree/behaviours.py — ServiceCall (발췌)
def initialise(self) -> None:
    self._begin()                     # 단계 이름을 적고 시계를 시작한다
    self._future = None
    if self._client.service_is_ready():
        self._future = self._client.call_async(self._make_request())

def update(self) -> Status:           # tick 마다 (10 Hz)
    if self._future is None:
        return self._finish(ResultCode.NODE_TIMEOUT)    # 서버가 떠 있지 않음
    if self._future.done():
        response = self._future.result()
        # (응답이 비어 있을 때의 처리는 생략)
        code = self._on_response(response) if self._on_response else response.code
        return self._finish(code)
    if self._timed_out():
        self._future.cancel()
        return self._finish(ResultCode.NODE_TIMEOUT)
    return Status.RUNNING             # 응답 전까지 tick 을 막지 않는다
```

모든 잎은 결과 코드 하나를 블랙보드에 쓰고, 0이면 `SUCCESS`, 아니면 `FAILURE` 를 돌려줍니다. 그래서 잎은 인터페이스 종류를 몰라도 되고, 어떤 요청을 보내고 응답을 어떻게 읽을지는 트리를 조립하는 쪽이 함수로 넘겨줍니다.

### 3. 결과 코드 하나로 판단하는 예외 처리

비전·모션의 모든 응답은 결과 코드 숫자 하나를 돌려줍니다. 문자열은 비교하지 않고, **백의 자리가 처리 방법**입니다.

| 분류 | 처리 | 예 |
| :--- | :--- | :--- |
| 1xx | 자동 재시도 (구멍마다 최대 3번) | 101 블록을 못 찾음, 103 빈손, 107 덜 끼워짐, 108 다른 블록이 들어감 |
| 2xx | 즉시 정지, 관리자 버튼 대기 | 202 보호 정지, 203 떨어진 위치 모름, 204 상자 문제, 206 응답 없음, 210 화면 E-STOP |
| 3xx | 보충 대기 (시도 수에 세지 않음) | 301 재고 없음 |
| 4xx | 주문 거부, 로봇은 움직이지 않음 | 401 잘못된 주문, 403 작업 중 |

```python
# policy.py — decide (발췌)
def decide(code: int, job: HoleJob, cfg: TaskConfig, step: str = "") -> Decision:
    if code == ResultCode.OK:
        return Decision(KIND_CONTINUE)
    group = code_group(code)
    if group == 1:
        # (재관찰 단계에서만 쓰는 예외 규칙은 생략)
        if job.attempt >= attempt_limit(job, cfg):
            return Decision(KIND_HALT)            # 재시도 소진 → 관리자 버튼
        rule = retry_rule(code, step)
        if rule is None:
            return Decision(KIND_HALT)            # 표에 없는 1xx
        return Decision(KIND_RETRY, rule.pre_actions, rule.restart_step)
    if group == 3:
        return Decision(KIND_RESTOCK)
    return Decision(KIND_HALT)                    # 2xx, 4xx, 모르는 코드는 멈춘다
```

재시도는 "처음부터 다시"가 아니라, **코드마다 먼저 할 동작과 다시 시작할 단계**를 표로 정했습니다.

```python
# policy.py — RETRY_RULES (발췌)
RETRY_RULES = {
    ResultCode.EMPTY_GRASP:          RetryRule((), STEP_OBSERVE_SLOT),                      # 103 자리를 다시 본다
    ResultCode.GRASP_WIDTH_ABNORMAL: RetryRule((PRE_PLACE_SHELF_SLOT,), STEP_OBSERVE_SLOT), # 104 자리에 되돌려 놓고
    ResultCode.HELD_BLOCK_MISMATCH:  RetryRule((PRE_PLACE_NG_TRAY,), STEP_OBSERVE_SLOT),    # 106 NG 트레이에 놓고
    ResultCode.INSERT_NOT_SEATED:    RetryRule((PRE_PICK_SOURCE_HOLE,), STEP_PLACE),        # 107 빼서 바로 다시 끼운다
}
```

- 시도 수는 구멍마다 따로 셉니다. 처음 1번 + 재시도 2번이고, 횟수는 설정 파일(`task.yaml`)에서 읽습니다.
- 관리자가 [재시도]를 눌러도 시도 수를 0으로 되돌리지 않고 한 번만 더 줍니다. 그 한 번이 실패하면 바로 버튼 창으로 돌아옵니다.
- 모르는 코드가 오면 재시도하지 않고 멈춥니다.

### 4. 전이표로 만든 셀 상태 기계

셀 상태는 7개이고, `(지금 상태, 사건) → 다음 상태` 를 사전 하나에 적었습니다. 상태는 `go(사건)` 으로만 바뀌고, 표에 없는 조합이 오면 상태를 바꾸지 않고 예외를 냅니다. 엉뚱한 상태로 조용히 넘어가는 버그를 막기 위해서입니다.

```mermaid
stateDiagram-v2
    [*] --> RUNNING : 시작 · 자가 점검
    RUNNING --> SCANNING_INVENTORY : 점검 통과
    RUNNING --> WAITING_OPERATOR : 점검 실패 · 2xx · 시도 소진 · 화면 E-STOP
    SCANNING_INVENTORY --> IDLE : 스캔 끝
    SCANNING_INVENTORY --> WAITING_OPERATOR : 화면 E-STOP
    IDLE --> RUNNING : 주문 수락
    IDLE --> SCANNING_INVENTORY : 재고파악 요청
    WAITING_OPERATOR --> RUNNING : 재시도 · 건너뛰기 · 확인 후 계속
    WAITING_OPERATOR --> WAITING_OPERATOR : 정지 해제
    WAITING_OPERATOR --> ABORTED : 주문 중단
    RUNNING --> WAITING_RESTOCK : 3xx 재고 없음
    WAITING_RESTOCK --> RUNNING : 보충 완료
    WAITING_RESTOCK --> ABORTED : 주문 중단
    RUNNING --> DONE : 모든 구멍과 검사 끝
    DONE --> IDLE : 보고서 발행 뒤
    ABORTED --> IDLE : 보고서 발행 뒤
```

```python
# cell_state.py (발췌)
def go(self, event: Event) -> int:
    key = (self._state, event)
    if key not in self._table:
        raise InvalidTransition(
            f"{state_name(self._state)} 상태에서는 {event.name} 을 받을 수 없습니다"
        )
    self._state = int(self._table[key])
    return self._state
```

구현하다 보니 설계서의 전이표에 없는 상황이 나왔습니다. 예를 들어 주문을 끝내고 보고서까지 낸 뒤 HOME 으로 돌아가다 멈추면, 표대로는 버튼 창 없이 그 자리에 멈춘 채 남습니다. 이런 전이는 원래 표와 섞지 않고 "제안"으로 표시해 따로 모아 두었습니다.

### 5. 정지한 뒤 어디서부터 다시 시작할지

정상 흐름보다 까다로웠던 것이 **멈춘 뒤 다시 움직이는 부분**이었습니다. 화면 E-STOP 은 어느 단계에서나 걸릴 수 있고, 멈춘 순간 블록이 손에 있는지는 단계마다 다릅니다.

```mermaid
sequenceDiagram
    participant D as 관리자 화면
    participant C as 작업 흐름 노드
    participant B as 모션 노드
    D->>B: 화면 E-STOP
    B-->>C: 진행 중이던 액션 결과 210
    C->>D: 버튼 창 [정지 해제]
    D->>C: 정지 해제
    C->>B: /motion/reset_stop
    C->>D: 버튼 창 [재시도 · 건너뛰기 · 주문 중단]
    D->>C: 재시도 (작업 영역에 사람 없음 확인 뒤)
    C->>B: GoPose(SAFE_LIFT) 먼저
    C->>B: 멈춘 단계에 맞는 지점부터 재개
```

블록을 집는 도중에 멈춘 경우가 문제였습니다. 모션 노드는 E-STOP 때 그리퍼를 열지 않기 때문에, 잡은 뒤에 멈췄다면 블록은 손에 그대로 있습니다. 이때 빈손이라고 보고 자리 관찰부터 다시 하면, 다음 집기 동작이 그리퍼를 열면서 들고 있던 블록을 떨어뜨립니다.

그래서 집는 도중에 끝난 액션은 일단 **들고 있다**고 보고, 모션 노드가 보낸 액션 피드백의 단계(잡기 전인지 뒤인지)와 그리퍼 간격으로 한 번 더 확인합니다. 그래도 집었는지 알 수 없으면 [재시도] 때 자리를 다시 봅니다. 자리의 블록 개수가 그대로면 집지 못한 것이라 자리 관찰부터 다시 하고, 하나 줄었으면 집은 것이라 재고를 줄이고 이어서 진행합니다.

```python
# policy.py (발췌) — 집기가 도중에 끝났으면 결과를 모른다고 본다
def pick_outcome_unknown(halt_code: int, halt_step: str) -> bool:
    # 1xx(103 빈손, 104 폭 이상)는 Pick 이 끝까지 가서 간격으로 판정한 것이다.
    # 그 밖(보호 정지, 응답 없음, 취소, 화면 E-STOP)은 내려가는 중이었는지,
    # 잡은 뒤 올리는 중이었는지 알 수 없다.
    return halt_step == STEP_PICK and code_group(halt_code) != 1
```

비슷한 문제가 액션 취소에도 있었습니다. Goal 을 보냈지만 아직 수락 응답을 받기 전에 정지하면, 취소할 대상이 없어서 모션 노드가 그 Goal 을 뒤늦게 수락해 끝까지 실행합니다. 수락 응답이 오는 대로 취소를 요청하도록 콜백을 걸어 두어 막았습니다.

### 6. 상황에 맞는 버튼만 보여 주는 관리자 창

멈췄을 때 관리자 화면에 띄울 버튼 창도 작업 흐름 노드가 만듭니다. 상황마다 누를 수 있는 버튼이 다르고, 한 창에 최대 4개입니다.

| 상황 | 버튼 |
| :--- | :--- |
| 구멍 작업 중 정지 | 재시도 · 다음으로 건너뛰기 · 확인 후 계속 · 주문 중단 |
| 화면 E-STOP 직후 | 정지 해제 |
| 재고 없음 | 보충 완료 · 주문 중단 |
| 상자 꺼내기 중 정지 | 재시도 · 주문 중단 |
| 보고서를 낸 뒤 HOME 복귀 실패 | 재시도 |

지금 받아도 되는 버튼인지도 노드가 검사합니다. 창 번호가 지금 열린 창과 같은지, 그 상황에 있는 버튼인지, 로봇 오류와 비상정지가 풀렸는지, "작업 영역에 사람 없음"을 체크했는지를 차례로 확인하고 하나라도 걸리면 받지 않습니다.

### 7. 로봇 없이 돌리는 가짜 노드와 오류 주입

예외 처리를 만들면서 가장 곤란했던 것은 **예외 상황을 원할 때 만들 수 없다**는 점이었습니다. 블록을 놓치거나 덜 끼워지는 일을 실제 로봇으로 일부러 재현하기는 어렵습니다. 그래서 비전·모션 노드를 대신하는 가짜 노드(`kitting_fake`)를 만들었습니다.

- 가짜 노드는 진짜 노드와 **같은 이름·같은 타입**의 서비스와 액션을 제공합니다. 작업 흐름 노드는 상대가 가짜인지 모르고, 코드도 바꾸지 않습니다.
- 가짜 노드들은 "가짜 세계" 하나를 함께 봅니다. 자리마다 놓인 블록, 상자 위치, 구멍 상태, 그리퍼가 든 블록이 들어 있고, 가짜 모션이 블록을 집으면 가짜 비전에도 그 변화가 전해집니다.
- 초기 배치는 시나리오 YAML 로 정합니다.
- 사례 번호 하나를 주면 정해진 호출에서 정해진 결과 코드를 돌려줍니다. 서비스 시나리오 명세서의 **예외 사례 28종**에, 명세에 번호가 없던 상황 10종을 더했습니다.

```bash
# 로봇 없이 주문 흐름 확인
ros2 launch kitting_bringup kitting.launch.py mode:=fake

# 첫 집기에서 빈손(P5)을 일으킨다 → 자동 재시도
ros2 launch kitting_bringup kitting.launch.py mode:=fake inject_case:=P5

# 이송 중 낙하(T3) → 즉시 정지, 관리자 버튼 대기
ros2 launch kitting_bringup kitting.launch.py mode:=fake inject_case:=T3

# 여러 사례를 시점을 달리해 함께 준다
ros2 launch kitting_bringup kitting.launch.py mode:=fake inject_case:="Q3,I1@10"
```

가짜 로봇은 집기와 놓기를 한 번에 반영하지 않고 단계별로 반영합니다. 집기는 그리퍼를 닫은 뒤, 놓기는 그리퍼를 연 뒤에 세계가 바뀝니다. 그래서 "들어 올리는 중에 멈추면 블록은 손에 있고, 물러나는 중에 멈추면 블록은 이미 놓여 있다"는 5번의 상황을 그대로 재현할 수 있습니다.

### 8. 그 밖의 기능

- **주문 검사:** 상자 종류, 구멍 수, 품목, 재고를 순서대로 확인하고 처음 걸린 곳에서 거부합니다. 이 단계에서는 로봇이 움직이지 않습니다.
- **재고 관리:** 개수는 비전이 센 값을 그대로 쓰고, 경고 단계는 작업 흐름 노드가 계산합니다. 노드를 다시 켜면 모든 자리를 "모름"으로 시작해 다시 봅니다.
- **완성 상자 검사와 복구:** 검사는 최대 3번, 불합격 구멍은 구멍마다 한 번씩만 더 고칩니다. 빈 구멍의 블록이 상자 위에 떨어져 있으면 그 블록을 집어 다시 끼웁니다.
- **주문 보고서:** 구멍마다 시도 기록(단계, 결과 코드, 사례 번호)을 쌓아 주문이 끝날 때 한 번 발행합니다. 파일과 DB 저장은 기록 노드가 맡습니다.
- **설정 분리:** 시도 횟수, 시간 제한, 허용 오차를 코드에 숫자로 쓰지 않고 YAML 에서 읽습니다. 키 이름 끝에 단위(`_mm`, `_deg`, `_s`)를 붙이고, 읽을 때 한 번만 m·rad·초로 바꿉니다.
- **시작할 때 설정 검사:** 상자의 2x2 구멍 수가 구멍 표와 다르면 노드를 시작하지 않습니다.

---

## 🧪 테스트

로봇과 카메라 없이 pytest 로 돌리는 시험 함수가 **281개**입니다.

| 대상 | 시험 수 | 방법 |
| :--- | :---: | :--- |
| 판단 모듈 (`policy`, `prompt`, `inventory`, `report`, `validate`, `planner`, `cell_state`, `order`) | 119 | rclpy 없이 함수를 직접 호출 |
| 상수 동기화 (`codes` ↔ 인터페이스 메시지) | 3 | 실제 메시지 상수와 비교 |
| 행동 트리 (`tree`) | 13 | 가짜 클라이언트로 트리를 tick |
| 노드 흐름 (`node`) | 94 | 진짜 노드에 가짜 셀을 끼워 주문·정지·버튼·보고서까지 진행 |
| 가짜 노드 (`scenario`, `injector`, `fake_config`) | 52 | 가짜 세계와 주입 규칙을 직접 확인 |

노드 흐름 시험은 진짜 노드를 하나 만들고, 그 노드의 서비스·액션 클라이언트와 발행기를 시험용 가짜로 바꿔 끼웁니다. 타이머를 기다리지 않고 tick 을 직접 부르기 때문에, "주문 → 정지 → 버튼 → 보고서" 같은 흐름을 한 프로세스 안에서 빠르게 돌릴 수 있습니다.

```python
rig = NodeRig(config_dir)
rig.boot()            # 자가 점검과 시작 재고파악까지
rig.submit()          # 주문 접수
rig.run_until(...)    # 원하는 상태가 될 때까지 tick
```

이 도구를 만든 뒤 노드 흐름을 돌려 보면서 버그 여덟 개를 찾아 고쳤고, 재현 시험을 함께 남겼습니다.

| 가짜 모드에서 확인한 시나리오 | 확인 내용 |
| :--- | :--- |
| 정상 주문 | 순서 계획 → 상자 꺼내기 → 전체 보기 → 구멍 채우기 → 검사 → 보고서 → 대기 상태 복귀 |
| 자동 재시도 | 빈손·자리로 되떨어짐 등 1xx 는 버튼 창 없이 다시 시도 |
| 상자 꺼내기 실패 | 상자 없음·종류 불일치·잡기 실패는 재시도 없이 204 로 정지 |
| 재고 없음 | 보충 대기 → [보충 완료] 뒤 그 자리만 다시 보고 계속 |
| 화면 E-STOP | [정지 해제] → 상황에 맞는 버튼 → SAFE_LIFT 뒤 재개 |
| 집는 도중 정지 | 재개할 때 자리를 다시 봐서 집었는지 가린 뒤, 든 블록을 떨어뜨리지 않고 이어서 진행 |
| 주문 중단 | 든 블록 정리 → HOME 복귀 → 중단 보고서 발행 |

<!-- TODO(실물 결과): 실제 로봇 시험이 끝나면 아래 표를 채우고 주석을 풉니다.
### 실제 로봇 시험

| 항목 | 결과 |
| :--- | :--- |
| 주문 1건 완성 | N회 중 N회 |
| 오류 주입 뒤 자동 복구 | N회 주입 중 N회 자동 복구 |
| 화면 E-STOP 뒤 재개 | 확인 내용 |
-->

---

## 🤝 협업 방식

- **인터페이스 먼저 합의:** 네 파트가 주고받는 메시지·서비스·액션(msg 14, srv 11, action 3)을 공용 패키지 하나에 먼저 정의하고 각자 개발했습니다. 정의를 바꿀 때는 네 명 모두에게 알리는 것을 규칙으로 했습니다.
- **설계서와 다르게 만든 부분을 기록:** 구현하다 설계서에 없거나 다르게 해야 하는 부분이 나오면, 파일 머리말의 `[설계서와의 차이]` 에 무엇을 왜 다르게 했는지 적고 "제안"으로 표시해 두었다가 팀과 맞춰 나갔습니다.
- **가짜 노드로 병렬 개발:** 비전·모션 노드가 완성되기 전에도 가짜 노드로 작업 흐름을 먼저 개발하고 시험했습니다.
- **브랜치와 PR:** `main` / `develop` / 작업 브랜치로 나누고, 작업 브랜치에서 PR 로 `develop` 에 병합했습니다. `main`·`develop` 직접 커밋과 빌드 산출물 커밋은 pre-commit 훅으로 막았습니다.

---

## 📝 배운 점

- **판단과 통신을 나누면 로봇 없이도 대부분을 시험할 수 있습니다.** 재시도 규칙, 버튼 창, 재고 계산을 ROS 와 떼어 놓았더니 로봇과 카메라가 없는 자리에서도 시험을 계속 늘려 갈 수 있었습니다.
- **실패를 숫자 하나로 통일하니 예외 처리가 표가 되었습니다.** 경우마다 if 문을 늘리는 대신 "이 코드면 이 동작 뒤 이 단계부터"라는 표를 고치면 되어, 팀에서 규칙이 바뀌어도 고칠 곳이 분명했습니다.
- **정상 흐름보다 멈춘 뒤 다시 움직이는 쪽이 훨씬 어려웠습니다.** 멈춘 순간 로봇이 무엇을 들고 있는지 확실하지 않다는 것을 전제로 두고, 모를 때는 더 안전한 쪽으로 가정하도록 만들었습니다.
- **예외 상황은 떠올리는 것만으로는 부족했습니다.** 그 상황을 직접 만들어 볼 수 있는 가짜 노드와 주입 도구를 갖춘 뒤에야, 생각하지 못했던 경로의 버그가 보였습니다.

---

<sub>※ 팀 저장소는 비공개이므로, 이 저장소에는 본인 담당 파트를 중심으로 설명과 핵심 코드 일부만 정리했습니다.</sub>
