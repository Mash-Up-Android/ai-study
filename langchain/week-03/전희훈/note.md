# Week 03 · 전희훈

## 💡 인사이트

### LangGraph개요
- ai agent를 그래프 구조로 설계 및 실행하는 프레임워크
- Node(노드): 각종 작업의 흐름
- State(상태): 노드간 정보
- Edge(엣지): 노드 사이의 이동 규칙
- 워크플로우의 복잡한 분기, 반복루프, 노드상태저장, 중단/재개, HITL 등의 흐름을 구현할 때 적합


### Graph 생성 흐름
- LangGraph 요소: Node, State, State, Graph
- 그래프 생성 단계: State 정의 -> Node 정의 -> Graph 생성 및 구성 -> Graph 완성
- 수업 흐름
	- main 그래프에서 메시지 성격에 따라 1차 분류하여 작업 분기 처리

### Graph 실행 작업
- edge에 따른 node 실행
	- edge -> START -> 노드 -> edge -> 노드

### LangGraph의 핵심코드(장점)
- 서브그래프
	- 복잡도 감소, 관심사 분리
	- 영향도 최소화

- LangGraph 장점
	- state 활용

### LangGraph 핵심요소
- State: 작업 메모리
	- 그래프 내 모든 노드가 읽고 갱신하는 구조화된 데이터
	- 일반적으로 dictionary 형태로 선언
- 서브그래프에서 State 분리
- Node: 작업 메모리
- Edge: 실행흐름

### CheckPointer적용
- 상태와 실행이력 저장
- 저장되는 요소
	- 사용자마다의 대화ID(thread_id)
	- node 정보
	- state
- checkpoint 저장을 위한 설정
	- langgraphdptj postgressaver 클래스를 이용하여 postgresqldb 연동


## ❓ 질문
<!-- 질문은 Discussions Q&A에 올리고 링크만 남겨 주세요 -->
- https://github.com/Mash-Up-Android/ai-study/discussions/17

## 🛠 실습
- 링크: -
- 한 줄 요약: orbit 쓸 때와 같은 느낌, 편하긴한데 라이브러리는 러닝커브가 벽이 아닐까
- 막혔던 점 / 배운 점: 대체적으로 이론 배우는 느낌이라 거의 다 배운거 같고
LangChain이랑 연달아서 배우니까 좀 헷갈리기 시작

