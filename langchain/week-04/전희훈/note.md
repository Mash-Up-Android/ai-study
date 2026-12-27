# Week 04 · 전희훈

## 💡 인사이트

### 대화재개(HITL) 구현
- HITL(Human-in-the-loop)
	- 사람의 판단이 필요한 시점에 일시 중단하고 사람의 입력을 받은 후 재개하는 흐름
	- interrupt: 일시 중단하고 사람의 입력을 기다림
	- command: 중단을 재개하거나 그래프 흐름 제어

- HITL 실행 흐름
	- 최초 실행
	- 재개 요청: 사용자에게 승인 요청 -> 실행 중단 -> CheckPointer에 저장 -> 저장된 시점 이후 부터 재개

- interrupt 함수
	- 실행되는 시점에 코드는 즉시 중지

### 병렬실행과 스트리밍
- Reducer: 노드 병렬 실행
	- Node가 반환한 새로운 값과 기존 State 값을 어떻게 합칠지 정의하는 함수
	- Reducer가 있으면 State 병합처리

- .astream 기반 스트리밍
	- 그래프 실행 과정에서 발생하는 이벤트를 실시간으로 스트리밍 해주는 함수

- 노드 레벨 RetryPolicy
	- Node에서 예외가 발생할걸로 예상되는 경우에 설정
	- 시스템 에러가 났을 때 단순 재실행해야 하는 node의 경우에 적합

### LangGraph 정리

### Tracing과 Monitoring
- Langsmith: tracing, evaluation, monitoring하는 관찰 도구
- 복잡한 절차로 실행되기 때문에 적절한 관찰 도구가 필요

- Langsmith 핵심 기능
	- tracing, monitoring
	- dataset, evaluator
	- prompt 관리

### Dataset과 테스트자동화
- Dataset: AI 어플리케이션의 테스트케이스 모음
- Experiment: Dataset으로 실제 Agent에 테스트 돌려본 한 번의 실행 결과
- Evaluator: Agent의 응답 결과가 얼마나 적절한지 평가하는 기준

### Langsmith마무리 및 Langfuse 소개
- prompt: Langsmith에서 prompt 저장 및 버전 관리, 애플리케이션에서 가져가 쓸 수 있는 기능 제공

- Langsmith 장점
	- llm에 특화된 tracing, 평가, 모니터링 제공
	- 데이터셋, prompt 등 개발, 테스트 관리
	- langchain / langgraph와 높은 통합성

- Langsmith 단점
	- 클라우드 서비스 의존성
	- 모니터링 기능 제한적
	- 기능의 완성도 및 기능 자체의 한계 존재

- Langfuse: Langsmith와 기능이 유사하고 클라우드 뿐만 아니라 self-hosting 지원
	- 핵심 기능
		- tracing, observability
		- dataset, experiment, evaluator
		- prompt management
	- langsmith와 차이점
		- session 관리

### 수업 마무리

## ❓ 질문
<!-- 질문은 Discussions Q&A에 올리고 링크만 남겨 주세요 -->
- [interrupt로 재개하면 왜 노드가 처음부터 다시 실행될까?](https://github.com/Mash-Up-Android/ai-study/discussions/22)
- [Reducer가 없는 State에 병렬 노드가 동시에 값을 쓰면 어떻게 될까?](https://github.com/Mash-Up-Android/ai-study/discussions/23)

## 🛠 실습
- 링크: -
- 한 줄 요약: LangChain, LangGraph, Langsmith 어렵다
- 막혔던 점 / 배운 점: HITL, interrupt, reducer 알고 있었던 개념도 있고 새로운 개념도 있어서 배운 것 같고 Langsmith, Langfuse 이거는 모니터링 용도로 필요한건 알겠으나 유료 서비스를 가져올만한 그런 이유는 있는게 맞나? 싶은 생각
