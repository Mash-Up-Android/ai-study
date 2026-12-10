# Week 02 · 전계원

## 💡 인사이트
- Query 작업
  - Retrieve 작업의 경우 필요한 정보를 찾아볼 수 있도록 Query 생성 지원함.
  - 모든 table schema 를 전달하는건 비효율적이니 'Table 정의서' 를 기반으로 LLM 에 전달해서 어떤 table 에 요청할지 먼저 찾음. 그 다음 필요한 테이블에 대해 어떻게 query 요청할지를 table schema 와 rule 과 few-shot(예시기반 프롬포팅)으로 받아옴
  - SQL 받으면 안정성 검증 먼저 하고 실행함. 실행 실패 시 에러메시지와 함께 다시 LLM에 SQL 생성하는 Self-healing 작업 함. (최대 3번정도)

- Action 작업
  - CUD 같은 DB 에 위험한 작업이면 Query 를 쓰는게 아니라 이미 존재하는 API 를 찾아서 실행하도록 처리
  - tool calling 을 통해 어떤 API 를 호출할 지 찾음. (모든 API Spec 보내는건 비효율적이라서) 찾으면 해당 API spec 을 통해 LLM 한테 함수와 param 을 어떻게 보낼지 반환받음
  - Retrieve 작업도 보안적으로 중요한건 Action 으로 처리함

- sllm
  - sLLM : param 수가 적은 언어모델 대충 1B ~ 14B (B = 10억) 크기임
  - llama (meta, 생태계 1위), Qwen (알리바바, 다국어 유리, reference 급증), Kimi, Exaone(LG), 에이닷엑스(SKT) 등이 있음. 우리는 llama 쓸 예정
  - ollama 를 사용하면 각종 오픈소스 모델 사용 가능. 테스트를 위해 llama3.2:3B 모델을 사용함
  - Langchain 은 ChatOllama 를 통해 ollama 를 연결하기 쉬움. 그리고 파이프연산자를 통해 컴포넌트 연결해서 쉽게 응답요청 가능 (LCEL, LangChain Expression Language)

- vector DB
  - postgreSQL 에 vector option 을 추가하면 pgvector 가 됨
  - 임베딩 : 데이터를 vector 화 하는 것 (우리는 OpenAI 의 text-embedding-3-large model 사용하여 embedding 함)
  - 종류 : pgvectorDB, redis stack, pinecone 등이 있음
  - LangChain 은 vector 변환 / vector 검색 / vector 추가 등의 기능들을 쉽게 함수로 지원하고 있음
 
- RAG 
  - Retrieval-Augmented-Generation (검색-증강-생성)
  - LLM 이 답변을 만들기 위해 외부지식에서 관련내용 찾아서 최선의 답을 찾는패턴
  - 사전지식을 vector 화 해서 collection 에 N:1 로 매핑하여, 문서당 vector 들을 보관저장함
  - 질의 시 vector DB 에서 유사도 높은 문장 검색 후 threshold 이상의 문서들을 함께 전달하여 답변하도록 할 수 있음
  - 유사도 검색 전략
    - Dense : vector 유사도 검색
    - Sparse : 질문을 단어별로 쪼개서 단어의 일치도 중심으로 답변 찾음 (BM25 라고도 부름)
    - Hybrid : Dense + Sparse 를 가중치 도입하여 검색
  - similarity_search_with_relevance_scores 같은 함수를 langchain 에서 지원함

- RAG 고도화
  - 대화상태 이력관리 / 후속응답
    - 이전대화를 저장하고 최근 대화내용 k개 함께 전달 (window memory 방식이라 부름)
  - 캐싱으로 토큰 비용 절감
    - 사용자의 모든 질문/응답을 redis vectorDB (redis stack) 에 key-value base 로 저장함. 
    - 이미 했던 질문에 대해 토큰 사용하지 않고 답변 가능  
    - 주의 : 캐싱된 내용이 원본과 달라질 수 있음. 원본이 변한경우 캐싱된 내용을 적절하게 삭제 해야함.

## ❓ 질문
- 

## 🛠 실습
- 링크: `practice/전계원/<주제>`
- 한 줄 요약:
- 막혔던 점 / 배운 점
  1) llama 서버 실행시 'This overrun could potentially allow a malicious user to gain control of this application.: CUDA error' 오류 발생
    - Ollama 에서 사용하는 CUDA 코드를 GPU 가 지원하지 않아서 발생하는 문제임. 알맞은 GPU 드라이버를 다운로드를 받거나 CPU 를 사용하는 형태로 해결 가능

```
// (ollama 를 작업프로세스에서 완전 제거 후)
$env:CUDA_VISIBLE_DEVICES="-1"
ollama serve

// (다른 powershell 창에서)
ollama run llama3.2:3b
```
      - 이런방식으로 CPU Base 로 실행가능

  2) redis stack 설치
    - `docker run -d --name redis-stack -p 6379:6379 redis/redis-stack-server:latest` 활용