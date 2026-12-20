# Week 03 · 이재성

## 💡 인사이트

### LangGraph 아키텍처

![LangGraph 아키텍처](architecture.png)

### LangGraph 구성 요소

1. 노드 (Node)
   - 특정 작업 흐름의 단위, 상태를 입력받아 작업을 수행하고 그 결과로 상태를 변경하는 함수
   - `add_node`로 추가 - 노드 추가 순서와 상관없이 실행 흐름은 엣지에 의해 결정
   - 서브 그래프도 하나의 노드로 취급해 메인 그래프에 추가 가능
2. 상태 (State)
   - 하나의 그래프가 관리하는 데이터 구조
     - 노드는 상태를 변경하거나 액세스할 수 있음 (양방향 데이터)
   - 상태값 조회를 통해 원하는 노드로 실행을 변경하거나 재개할 수 있음 (실행 간 자유로운 노드 이동 가능)
   - `TypedDict`로 value에 타입 정의, 클래스로 생성
   - 그래프 생성 시 사용 상태 지정, 그래프 실행 시 초기 상태 값 주입해야 함
   - 상태는 JSON으로 직렬화 후 DB에 저장되지만, DB의 실행 정보를 담는 값들은 상태에 넣을 수 없음
     - `RunnableConfig`를 통해 별도로 관리 (단방향 데이터 : 메인 → 노드/서브그래프)
3. 엣지 (Edge)
   - 노드의 실행 순서 및 이동 규칙
   - `START` / `END`로 그래프의 시작점과 종료점을 명시함
   - 일반 분기, 조건부 분기, 팬아웃, 팬인 흐름을 지정할 수 있음
     - 조건부 분기에는 다음 실행 노드 판단을 위한 라우터 함수를 따로 만들어줘야 함
4. 그래프 (Graph)
   - 노드, 상태, 엣지 전체를 담는 워크플로우
   - 그래프 하나당 상태 하나를 갖게 됨
     - 그래프 생성 시 상태를 넣어주고 컴파일해야 하고, `invoke` 시점에 상태의 초기값을 넣어줘야 함
   - 서브 그래프를 만들어서 전체 워크플로우의 복잡도를 줄이고 관심사를 분리할 수 있음
   - 서브 그래프가 메인 그래프의 노드로 추가되면 각 상태에서 겹치는 키에 한해 자동으로 주고받음
     - 서브 그래프를 별도로 `invoke`하면 키가 다를 경우 직접 연결해야 함

### Check Pointer

- 노드의 실행 상태를 DB에 저장하고, 해당 상태를 통해 복원/디버깅하는 용도
- `thread_id`, 노드 정보, 상태가 저장되며 실행 흐름에 따른 모든 정보들이 DB에 저장됨
- LangGraph의 `PostgresSaver`를 통해 CheckPointer를 저장하기 위한 DB 테이블 생성과 저장 로직을 대신함

## ❓ 질문

<!-- 질문은 Discussions Q&A에 올리고 링크만 남겨 주세요 -->

- [LangGraph에서 State를 만들 때 어떤 기준으로 공유되는 값인지 판단해서 넣는게 좋을까?](https://github.com/Mash-Up-Android/ai-study/discussions/16)
- [서브그래프는 invoke하지 않아도 자기만의 State를 가질까?](https://github.com/Mash-Up-Android/ai-study/discussions/19)

## 🛠 실습

- 링크: [JaesungLeee/ai-chatbot-lecture](https://github.com/JaesungLeee/ai-chatbot-lecture)
- 관련 커밋
  - [`ed2badd`](https://github.com/JaesungLeee/ai-chatbot-lecture/commit/ed2badd) Route chat requests through LangGraph and log node state
  - [`3b5e0b5`](https://github.com/JaesungLeee/ai-chatbot-lecture/commit/3b5e0b5) Compile chat graph with checkpointer and pass thread_id
- 한 줄 요약:
- 막혔던 점 / 배운 점:
  - 코루틴 내부 상태머신 로직을 직접 구현해야 하는 것과 비슷한 수준의 복잡도를 느꼈음
  - 단순히 워크플로우를 그래프화시키는 거였다면 그냥 그랬을 것 같은데, CheckPointer가 들어오면서 필요성을 느꼈음
