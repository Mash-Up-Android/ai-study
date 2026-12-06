# Week 01 · 전계원

## 💡 인사이트

- Langchain

  - 사용자질문단계 : 어떤 질문이든 자유롭게 가능
  - 질문분류단계 : FASTAPI, OpenAI 상호작용으로 카테고리에 맞게 분류
  - 질문분기처리 : 기본 API 질문(get API) / 민감정보 질문(get my profile) / 비구조화질문(get policy)
    - 민감정보질문은 보안을 위해서 LLM 이 아니라 sLLM 을 위해 흐름이 나뉘어있음
    - 기본API 질문이나 민감정보 질문은 PostgreSQL 에서 조회할건데, 비구조화 질문은 vectorDB 에서 조회할거임. 정확하게 일치하는 키워드 문장이 없으면 유사한걸로 가져올 수 있음 (FAQ 같은것도 여기있음)
    - 완전 상관없는건 바로 LLM 으로 연결하면 됨
    - 조회는 실시간으로 처리하고, 주문/추가/수정/삭제 관련 Acton 은 기존 API 로 실행하며, Tool calling 이라 부름. Query 작업은 실시간으로 LLM 에게 스키마 전달해서 Text-To-SQL 을 통해 작업
    - sLLM 은 meta llama 를 통해 로컬 LLM 을 실행하는 것.
  - 데이터 조회
  - 챗봇 응답

- LangGraph

  - LangGraph 는 작업의 단위를 Node 로 나눔.
  - 노드간의 정보를 State 로 공유
  - 노드의 이동규칙을 Edge 로 연결
  - 노드 - 상태 - Edge 를 포함하는게 Graph
  - 세부작업은 세부 Graph 로 분리하여 설계 가능
  - LangGraph 에는 관계를 가지지 않는 Node 의 병렬처리 가능

- Langsmith

  - Tracing, Monitoring : Node 단위로 실행하고 호출여부/request/response 추적 가능
  - 실행시간, 토큰사용량, 에러모니터링 가능
  - 대규모 Dataset를 만들어서 Agent 에게 반복테스트 가능하고, 결과를 지표/결과로 확인 가능
  - 프롬프트 저장 및 버전관리 가능
  - 복잡한 설정없이도 Langchain/Langgraph 기반 프로젝트를 연동 가능
  - 클라우드서비스에서 간편한 서비스 사용 가능 (근데 일정사용량을 넘어가면 유료임)
    - Langfuse 를 사용하면 Docker Base 로 자체호스팅 가능
  - 아직 Grafana / Datadog 에 비하면 모니터링 동작은 좀 제한적임

- openai 활용

  - LLM 호출 기본 : 분류 / 응답 (+Open AI 특성)
    - OpenAI API 를 연동할거임. 우리 앱이 외부서비스(LLM)를 호출하도록 연동할 예정
    - ex) 질문 -> 백엔드서버(fastapi) -> openai api 호출 -> 답변
    - 과금은 사용량에 따라 다르고, 입력/출력 토큰값으로 구분됨. (대충 영어는 1자가 1\~1.3토큰이고,  한글은 1자가 2\~3 토큰임)
    - api 호출은 토큰부담이 높다보니 모델성능을 다운그레이드 함. 그래서 GPT-4 계열 사용함
      - 4.1-mini 가 적당히 응답/분류에 적합한 경량화 버전임. nano 는 너무 품질 떨어짐
  - LLM 호출 with Langchaing : 요게 편의성이 높아서 이걸로 LLM 호출할 예정

- 임베딩 모델

  - 문장의 vector 값 숫자배열을 뽑을 수 있음. 이를 위해 open ai 에서 text-embedding-3-large / text-embedding-3-small 라는 모델로 쓸 수 있음. small 이 large 에 비해 6-7배 저렴함.
  - 우리는 text-embedding-3-large 를 사용할거고, $0.02/1M 이라서 과금걱정 없음

- open api 호출 핵심요소

  - tool calling : 분류에 사용 (get_api, get_my_profile, get_policy, generate_response)
    - '안녕하세요' 로 request 보내서 테스트해보니 '답변이 어려운 질문입니다' 떳음.
    - generate_response 에 실제로 구현되어잇는데, role 과 content 로 구분된 메시지로 전달됨. role 은 openai 에서 지정한 규약임. content 는 우리가 변경하는 값임
    - generate_response 가 이제 Langchain 으로 변경되면서 간결해질거임
    - classify_message 는 TOOLS 에 프롬프트가 구조화되어 작성되어있음. 그리고 여기에 type function 으로 get_api, get_my_profile, get_policy 등의 타입들이 정의되어있음.
    - `tool_choice="auto"` 가 '답변이 어려운 질문입니다' 라고 찍히는게 여기 문구 덕분임.
    - temperature 는 답변의 자유도인데, 분류처리는 0으로 하고, 자유 프롬포팅은 0.5 로 해서 중간 정도의 자유도로 작업할 예정임
  - 일반 프롬포팅 : 답변 얻어오기에 사용

- SDK 직접 호출 vs LangChain vs LangGraph
  - OpenAI SDK 로 직접 호출하면 나중에 다른 모델로 전환하거나, 신규 작업 수행할 때 확장성에서 불리함. 
  - LangChain 은 공통화 인터페이스 처리가 되어있다보니 모델이 변경되어도 상황이 달라져도 쉽게 변경할 수 있고, Lang Chain Expression Language 기반으로 좀 더 간결하게 처리할 수 있음. 하지만 반복문 등 유지보수성이 아직 부족한 부분이 있음
  - LangGraph 를 사용하면 LangChain 으로 만들었을 때 유지보수성이 부족한 부분들을 해결할 수 있음

- 여담
  - API docs 가 양이 많은 경우를 위해 tool calling 을 통해 선 분류작업 후 API 호출하는 형태로 보낸 것이 인상적이었음
    - 반대로 tool calling 문서가 너무 많아지는 경우 과도한 토큰 사용과 답변 품질 저하가 우려될 수 있으며, 이 경우 대분류, 중분류로 분류를 위한 AI 호출을 depth 를 나누어 호출해볼 수 있지 않을까란 생각도 들었음


## ❓ 질문
- 없음

## 🛠 실습
- 링크: <딱히 .env 빼면 강의 자료에서 내가 추가로 작성한 코드가 없어서 링크는 첨부하지 않았습니다>
- 한 줄 요약:
- 막혔던 점 / 배운 점:
  - 막혔던 점
    - 나는 윈도우에서 작업했는데 다음과 같은 시행착오가 있었음
      - WSL v2 를 사용해야한다. (WSL v1 이었는데 제약사항이 있었음)
      - python 3.1.2 를 사용하는 것이 좋다. (python 3.9.x 를 쓰고 있었는데 이 또한 제약사항이 있었음)
  - 배운점
    - DataGrip 처음써봤는데 신기함
    - 옛날에 스프링 구조 공부를 살짝 했었는데 Fast API 여도 서버 아키텍처가 어느정도 균일해서인지 router - service 등으로 이어지는 구조가 비슷해서 학습에 도움이 되었음