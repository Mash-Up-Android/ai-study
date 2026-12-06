# Week 01 · 이재성

## 💡 인사이트

### 전체 흐름

![전체 흐름](flow.png)

1. FastAPI 서버에서 분류형 LLM(OpenAI)으로 자연어 분기 후 데이터 조회
2. 단순 API 조회를 위한 질문일 경우 질문을 QUERY/ACTION으로 분류
   - QUERY는 실시간 쿼리를 생성해 RDB 조회 후 응답 처리 (Text-To-SQL)
   - ACTION은 API 명세를 제공해 해당 ACTION을 처리하기 위해 실행할 함수를 선택 (Tool Calling)해 RDB 조회 후 응답 처리
3. 민감 사용자 정보 조회는 RDB 조회 후 보안상 안전한 로컬 LLM으로 응답 처리 (sLLM)
4. 비구조화 질의는 VectorDB를 활용해 문자열 유사도 기반 조회 후 응답 처리
   - 기존 RDB는 유사도 검색이 거의 불가능

### OpenAI

- 언어별 토큰 차이 존재
  - 1자 기준 영어 1\~1.3 토큰, 한글 2\~3 토큰
- GPT-4 계열의 모델이 응답 처리에 주로 사용
  - 4.1 : Tool Calling
  - 4.1-mini : 응답/분류
  - 4.1-nano : 성능 별로
- Vector화에는 임베딩 모델 사용

### Tool Calling

- 도구 사용을 위한 프롬프트를 제공할 수 있지만 응답이 다 다를 수 있음
  - e.g. "get_my_orders 입니다"같은 응답은 분기처리에 곤란
- json 형태의 구조화된 형태로 사용하는 것이 좋음

### OpenAI 라이브러리 vs LangChain 라이브러리

1. 모델 교체
   - OpenAI: OpenAI 모델 전용이라 다른 모델로 바꾸면 호출 코드를 다시 작성해야 함
   - LangChain: 표준화된 모델 객체를 제공해 모델을 바꿔도 리팩토링 공수가 덜 듦
     - `ChatOpenAI` → `ChatGoogleGenerativeAI`, `ChatAnthropic` 등으로 교체
2. 문법 차이
   - OpenAI: response 객체에서 응답 메시지를 꺼내는데 표준 파이썬 문법이 필요 (다소 불편)
   - LangChain: LCEL(LangChain Expression Language) 지원 : 파이프라인 형태로 묶어서 사용 (`chain = prompt | llm_chat | StrOutputParser()`)
3. Tool Calling 차이
   - OpenAI: `chat.completions.create`에 `tools`를 매번 전달

     ```python
     response = client.chat.completions.create(
         model=..,
         messages=[..],
         tools=TOOLS,
         tool_choice=..,
         temperature=..,
     )
     ```

   - LangChain: `bind_tools`로 모델에 도구를 묶어서 사용

     ```python
     llm_classify = ChatOpenAI(...)
     llm_with_tools = llm_classify.bind_tools(TOOLS)
     ```

### 질문 분기 Query - 실시간 SQL 생성

- 사용자 질의로 SELECT Query를 생성하기 위해 다음 컨텍스트를 제공해야 함
  1. 전체 테이블 정의서를 통한 테이블 목록 및 연관 테이블 목록
  2. 예시 기반 프롬프트 (Rules + Few-Shot)
     - 예시에도 LIMIT이 필요
- 생성 → 실행 → 검증 → 치유 과정이 필요
- 다음 내용에 대한 SQL 검증 필요
  1. SQL 내 주석 제거 - 공격자 스푸핑 방지
  2. SELECT only
  3. 화이트리스트 테이블 조회 제한 - 불필요 테이블 조회 방지
  4. 타인 데이터 조회 방지
  5. 조회 데이터 갯수 제한 - DB 부하 방지

### 질문 분기 ACTION - 기존 API 활용

- 사용자 질의 + API 명세를 포함한 프롬프트로 요청
- 요청 시 Tool Calling으로 실행 가능한 함수 및 파라미터를 취사 선택
  - Tool Calling에는 ACTION_LIST 활용 (함수에 대한 설명, 어떤 파라미터가 필요한지에 대한 구조화 JSON)

## ❓ 질문

<!-- 질문은 Discussions Q&A에 올리고 링크만 남겨 주세요 -->

- 

## 🛠 실습

- 링크: [JaesungLeee/ai-chatbot-lecture](https://github.com/JaesungLeee/ai-chatbot-lecture)
- 관련 커밋
  - [`a8777b2`](https://github.com/JaesungLeee/ai-chatbot-lecture/commit/a8777b2) Add project docs and Korean comments to models, schemas, services
  - [`3987ef3`](https://github.com/JaesungLeee/ai-chatbot-lecture/commit/3987ef3) Add Korean comments on Tool Calling usage in llm_use
  - [`b053bf0`](https://github.com/JaesungLeee/ai-chatbot-lecture/commit/b053bf0) Switch chat router to LangChain classifier and general response
  - [`5e4aa0e`](https://github.com/JaesungLeee/ai-chatbot-lecture/commit/5e4aa0e) Add LLM calling and query pipeline docs, switch classifier to gpt-5
  - [`cab1fbf`](https://github.com/JaesungLeee/ai-chatbot-lecture/commit/cab1fbf) Add Action pipeline docs and reorganize docs into llm/ and query/
- 한 줄 요약: 생각보다 재밌네?
- 막혔던 점 / 배운 점: