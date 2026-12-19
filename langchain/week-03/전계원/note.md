
# Week 03 · 전계원

## 💡 인사이트

### 1. 개요

- **LangGraph** : AI Agent를 그래프 구조로 설계하는 Framework. 코드상에서 Graph로 표현하는 것임.
  - Node / State / Edge로 구성되어 있음.
  - **Node** : 개발자의 작업 단위로 묶은 흐름을 Node라고 표현함.
  - **Edge** : 작업의 흐름을 결정하는 것 (다음에 어떤 Node를 실행해야 하는가).
  - **State** : Graph 전체의 상태값을 관리하는 Class임. Node 실행 결과를 저장할 수 있음.
    - Node 간 정보는 State로 공유됨.
    - 하위 Graph에서 상위 Graph의 State의 상태를 읽을 수 있음.
- LangGraph는 Node 간의 이동이 자유로운 편임. 실패하면 상위 Node나 상위 Graph로 이동할 수 있음.
- 워크플로우 분기가 복잡하고, 반복 루프 처리할 때 편함.
- 전체 State 값을 DB에 저장했다가 다시 불러올 수 있음.
  - 노드 상태 저장 / 중단 및 재개 / HITL(Human In The Loop) 등을 구현할 때 편함.
  - **HITL** : 사용자에게 진짜 이 작업을 진행할지 동의를 구할지 등의 사람 의사결정을 포함하는 작업.

### 2. LangGraph Code 기반 상세설명

#### 기본 구성요소

- **Node** : 작업 단위
- **State** : 데이터 구조
- **Edge** : Node의 실행 순서와 이동 규칙
- **Graph** : State / Node / Edge를 담는 그래프

#### Graph 생성 단계

- State 정의 → Node 정의 → Graph 생성 및 구성 → Graph 완성(`compile()`)

#### Graph 실행 단계

- Graph 실행(`invoke()`) → 초기 State 주입 → START → Node 실행 → Edge → Node → ... → END → 최종 State 반환
- Node는 여러 Node 갈래로 퍼질 수도 있고, 여러 갈래의 Node가 하나의 Node로 합쳐질 수도 있음.

#### SubGraph

- Graph를 Node처럼 넣어서 사용하는 것임.
- Main Graph에 추가되는 SubGraph는 Main Graph의 상태를 공유한다.
- 특정 업무 흐름을 SubGraph로 분리하여 복잡도 감소 / 관심사 분리함.
- SubGraph를 `invoke()`로 독립 실행하면 SubGraph만의 State를 가지게 됨. 그래서 State 공유를 안 하게 됨.
  - 특수한 상황이 아니라면 SubGraph는 `invoke()`하지 않는 것이 좋다.
- State를 어떻게 활용하는지가 중요함.

#### QueryGraph 실행 흐름

- QueryGraph 내에서는 쿼리 생성 → 쿼리 검증 → 쿼리 검증 등의 Node 간의 이동을 Loop로 반복함.
- 몇 번 실패했는지 공용 State에 업데이트해서 관리하는 것임.
- QueryGraph 내에서 N회 실패하면 최상위 Graph로 작업 흐름을 옮김.
- 최상위 Graph는 State를 확인해서 실패 사항 확인 가능.
- 그래도 문제가 발생하면 작업 종료시키는 거지.

### 3. LangGraph 핵심요소

#### State

- Class 선언, 내부 변수 사용 예정, Type 설정도 해야 하는데 일반적으로 `TypedDict`라는 Type 설정할 수 있는 Dictionary를 사용함.
- `StateGraph`에 State 넣어주면 됨.
- `graph.invoke()` 시점에 Param으로 초기 State 값을 넣어주어야 함.

#### RunnableConfig 객체

- Graph 실행 시 전달하는 매개변수.
- DB 세션 객체 등 실행 환경 정보를 저장함.
- Config에서 가져올 땐 우리가 `graph.invoke()` 시 전달하는 JSON 구조에서 우리가 지정한 값으로 가져오는 것임.
- Config는 상위 Graph에서 하위 Graph / Node에 전달하는 단방향 데이터임.

#### SubGraph의 State 분리

- SubGraph에서 State 분리하면 부모 Graph와 별도의 State로 정의해서 독립 상태를 관리할 수 있음.
- 이를 사용하면 Main State 복잡도를 축소할 수 있음.
  - 완전히 서비스 성격이 다른 Graph가 있을 때 분리하는 게 좋습니다.

#### Node

- State를 입력받아서 작업 수행하고 결과로 Return 값을 통해 State를 반환하는 함수.
- 유연하게 Node 간 이동할 수 있어서 유연하게 로직 처리 가능함.

#### Edge

- Node와 Node 사이의 실행 흐름 결정함.
- 단방향 연결도 가능하고, 조건부로 결과 Return 값에 따라서 다음 Node를 결정하게 할 수 있음.
- Node의 실행 흐름이 여러 Node로 퍼질 수도 있고, 여러 Node의 실행 흐름이 하나의 Node로 합쳐질 수 있음.

### 4. CheckPointer

#### 개념

- 상태와 실행 이력을 중간에 저장하는 것. HITL이랑 CheckPointer는 어느 정도 연결되어 있음.
- 변경된 State를 DB에 저장하는 게 CheckPointer임.
- 각 Node 시점마다 DB에 저장되는 상태는 Checkpoint라고 부름.
- 각 Node에서 장애가 발생하거나 임의 중단하면 DB에서 Checkpoint를 조회해서 다시 작업 재개 가능.

#### 구성요소

- **대화 ID (`thread_id`)**
  - Checkpoint 구분을 위한 ID.
  - 어떤 사용자가 어떤 작업을 했는지 기록.
- **Node 정보**
  - 어떤 실행 경로를 거쳤는지.
  - 어떤 Node에서 저장한 건지.
- **State**
  - 현재 Graph마다 가진 State 값.

#### 주요 활용

- 대화 중지 이후 재개
- 프로세스 장애 후 복구
- 요청 처리 현황 조회 / 디버깅 목적

#### 필요 설정

- 이를 위해 Column / Table을 설정해야 함.
- LangGraph에서 `PostgresSaver` Class로 PostgreSQL DB에 쉽게 연동 가능.
- `langgraph-checkpointer-postgres` 의존성 필요.

#### 설정 방법

1. `ConnectionPool`에 DB Connection Info를 넣고, `max_size` 등을 넣어야 함.
2. `ConnectionPool`을 활용해서 `PostgresSaver` 객체를 만들어서 CheckPointer 객체를 만들고, `setup()`을 하면 준비 완료.
3. `graph.compile(checkpointer=xxx)`에 CheckPointer 객체를 넣어주면 테이블이 자동으로 만들어짐.
4. 그다음 Graph 호출 시점에 `thread_id` 생성해서 넣는 작업도 필요함.
   - `graph.invoke()` 할 때 Config 값에 `thread_id` 넣어주면 되는 것임.
   - 그럼 이거 기반으로 DB에 기록함.

#### Checkpoint 저장 데이터

- `channel_values`가 상태값을 저장하는 것임.
- JSON 보면 `intent`, `message`, `escalate` 여부 등 히스토리가 저장되어 있음.

#### 전체 실행 흐름

- Checkpoint 생성 → Graph Compile → `thread_id` 부여 → 메시지 전송 → 이에 대한 Checkpoint DB 저장


## ❓ 질문
- https://github.com/Mash-Up-Android/ai-study/discussions/15
- https://github.com/Mash-Up-Android/ai-study/discussions/14
- https://github.com/Mash-Up-Android/ai-study/discussions/13

## 🛠 실습
- 링크: <생략>
- 한 줄 요약: LangGraph. MVI 에서 느꼈던 익숙한 맛. 내용은 복잡하지만 LangGraph 가 이미 다 해줬습니다. 당신은 가져다 쓰시기만 하면 됩니다.
- 막혔던 점 / 배운 점: 여러가지 궁금점들이 생겼는데 '질문' 에 남겼습니다.
