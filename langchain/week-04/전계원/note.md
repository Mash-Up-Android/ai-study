# Week 04 · 전계원

## 💡 인사이트

### LangGraph: HITL

사용자 판단이 필요한 작업은 그래프를 잠시 중단하고 답변을 받아 재개할 수 있다. 중단된 상태를 복원하려면 체크포인터가 필요하다.

`interrupt()`는 실행을 중단하고 상태를 저장한다. `Command(resume=...)`로 재개하면 해당 노드가 처음부터 다시 실행되므로 interrupt 이전의 작업도 다시 실행될 수 있다. 같은 thread ID로 상태를 조회해 중단 여부를 확인한다.

`Command`는 State와는 다른 제어 수단이다. resume으로 재개 값을 전달하고, goto로 이동할 노드를 지정하거나 update로 State를 갱신할 수 있다.

### LangGraph: 병렬 실행, 스트리밍, 재시도

여러 노드를 병렬로 실행하고 이후 하나의 노드로 합칠 수 있다. 병렬 결과를 덮어쓰지 않고 모으려면 State에 reducer를 정의한다. `operator.add`는 숫자 누적이나 리스트 추가에, `add_messages`는 대화 메시지 관리에 사용할 수 있으며 custom reducer도 가능하다.

`stream()`과 `astream()`은 각각 동기·비동기 스트리밍으로, 전체 응답이 완성되기 전에 결과를 전달한다. 전송 단위를 정해야 하며 SSE 테스트 시 Accept 헤더를 `text/event-stream`으로 설정한다.

예상하지 못한 오류의 노드 재실행에는 `RetryPolicy`를 사용할 수 있다. `max_attempts`로 최대 시도 횟수, `retry_on`으로 재시도할 오류를 정한다. 비즈니스 로직의 반복과 예외 재시도는 구분한다.

### LangSmith: 추적과 모니터링

LangSmith는 AI Agent 실행을 추적·평가·모니터링하는 도구다. 요청마다 결과가 달라질 수 있는 복잡한 Agent에서 프롬프트와 실행 흐름을 확인해 원인을 분석한다.

LangChain / LangGraph 연동을 설정하면 `invoke()`나 `stream()` 실행을 추적할 수 있다. 추적되지 않는 일반 함수는 `@traceable`로 감쌀 수 있고, 여러 추적 함수가 중첩되면 부모·자식 관계로 연결된다.

실행 단위인 Run에서 LLM 호출 프롬프트, tool 호출, 노드별 실행 시간과 토큰 사용량을 확인한다. attributes에는 모델, temperature, thread ID, 라이브러리·버전·환경 등의 정보가 담기며, 오류가 발생한 Run의 상세 로그를 확인할 수 있다.

Monitoring 대시보드에서 trace 수, latency, 입출력 토큰 등의 통계를 보고, 오류에 대한 alert와 webhook을 설정할 수 있다. 글에서 본 범위에서는 Grafana / Datadog 같은 범용 도구보다 대시보드 기능이 제한적이었다.

### Dataset, Experiment, Evaluator, Prompt

테스트 시나리오를 JSONL 등으로 dataset에 올리고, 로컬에서 테스트한 결과를 다시 업로드하거나 playground에서 experiment를 실행한다. 결과와 함께 latency, 토큰 사용량, 비용을 비교할 수 있다.

LLM-as-judge evaluator는 별도 LLM을 사용해 응답을 평가한다. 평가 프롬프트에 기준과 점수 척도를 명확히 정의해야 한다. 프롬프트는 코드에 고정하지 않고 원격으로 관리하고 수정 이력을 확인하며, 클라이언트에서 가져와 사용할 수 있다.

LangSmith의 장점은 LLM 앱에 특화된 tracing·모니터링, dataset / prompt / 테스트 관리, LangChain·LangGraph와의 통합이다. 클라우드 서비스 의존에 따른 보안·비용과 범용 모니터링 대비 기능 범위는 고려할 점이다.

### Langfuse

Langfuse도 Agent 실행 추적, dataset / experiment / evaluator, prompt management를 제공한다. LangChain 생태계에 독립적인 오픈소스 플랫폼으로, callback SDK 등을 통한 연동과 self-hosting을 지원한다. 두 도구는 기능뿐 아니라 연동 방식과 운영 환경을 함께 비교한다.

## ❓ 질문

- [Interrupt와 Command는 LangChain에서도 사용할 수 있을까?](https://github.com/Mash-Up-Android/ai-study/discussions/20)
- [Command도 일종의 State인가?](https://github.com/Mash-Up-Android/ai-study/discussions/21)

## 🛠 실습

링크: `practice/전계원/<주제>` (실습 경로 미기재)

한 줄 요약: 블로그의 LangGraph 사례에서 체크포인트를 이용한 대화 중단·재개, 병렬 노드와 스트리밍, 노드 오류 재시도를 정리했다.

막혔던 점 / 배운 점: 재개는 중단 지점 직후가 아니라 해당 노드의 시작부터 실행된다. 병렬 실행 결과를 모을 때는 reducer가 필요하고, 예외 재시도와 업무 흐름의 반복은 별도로 설계한다.

## 참고

