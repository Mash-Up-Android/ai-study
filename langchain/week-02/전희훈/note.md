# Week 02 · 전희훈

## 💡 인사이트

### sllm활용
- sLLM
	- small Large Language Model
	- 대형 LLM 대비 파라미터 수가 작은 언어 모델
	- 1B ~ 14B 파라미터 모델
	- 성능 이슈가 없을 때 가능 -> 근거 데이터가 많은 경우

- 오픈소스 모델
	- Llama 계열
	- Qwen 계열

- 오픈소스 모델 실행
	- ollma

### 벡터DB활용
- 유사도 검색 흐름
	- postagreSQL, pgvector
	- 비구조화된 문장 형식으로 vectorDB에 저장
	- 질의가 들어오면 이와 유사한 문장을 vectorDB에 검색 후 LLM으로 응답(RAG 패턴)

- vectorDB란
	- 단어 또는 문장을 vector로 변환하여 DB에 저장
	- 사용자의 질의가 들어왔을 때 질문(vector)과 저장된 문장(vector)의 숫자배열을 유사성을 비교하여 검색
	- 데이터의 vector화를 임베딩이라고 함

- RAG 핵심요소 3가지
	- RAG(Retrieval-Augmented-Generation) 검색-증강-생성

- LangChain
	- VectorDB에 문장을 숫자 vector로 바꿔 저장할 때 편의 함수 제공

### RAG고도화전략
- 이전 대화 히스토리 포함
	- chat history 조회
		- LangChain이 지원하는 객체

- 토큰 비용 절감을 위한 캐싱 전략
	- 캐싱 흐름
		- 사용자의 모든 질문/응답을 redis의 vectorDB에 저장
		- 이후 모든 질문은 최우선적으로 redis의 vectorDB를 조회
		- redis에 매우 유사한 질문이 있다면 해당 응답을 질문 단계에서 바로 응답
	- 캐싱 효과
		- 비용 절감
		- 지연 최적화

### LangChain총정리
- LangChain 이란
	- LLM을 중심으로 하는 애플리케이션을 위한 오픈소스 프레임워크
	- llm 호출, vectorDB 관리, RAG 구축, 대화 이력 등 전반의 편의 함수 제공
	- 사용 이유
		- 생산성: llm 호출 간결, RAG 요소 구성 등 반복적인 작업 감소
		- 유지보수성: 코드 교체 용이
		- 효율성

- LangChain 핵심 기능
	- LLM 호출 공통 모듈
		- LLM 인터페이스
		- 프롬프트 템플릿 (LCEL - LangChain Expression Language)
		- ToolCalling
	- RAG 파이프라인 구축
	- 대화 상태 이력 관리
	- ai agent 서버 모니터링 관련 Langsmith와 연동 편의 제공


## ❓ 질문
<!-- 질문은 Discussions Q&A에 올리고 링크만 남겨 주세요 -->
- 

## 🛠 실습
- 링크: -
- 한 줄 요약: rag 더 공부해야할듯
- 막혔던 점 / 배운 점:

### 막혔던 점
- ollama model run 시킬 때 모델 없어서 막히는 현상
	- ollama pull bge-m3

### 배운 점
- 강의를 듣고 사내에서 DGX Spark + Qwen3.8-Flash-Next-FP4-Local 조합으로 로컬 LLM 서빙해둔거 왜 하는지 이제 이해를 조금 한 느낌

- LangChain 핵심 기능을 통해 왜 써야하는지 조금이라도 더 와닿았음
