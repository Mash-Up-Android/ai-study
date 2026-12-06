# Week 01 · 전희훈

## 💡 인사이트
- Langchain

- 수업 개요
	- 어렵다
	- Query 작업
	- Action 작업
		- Tool Calling
	- 민감 정보
		- sLLM (Meta4 llama)
	- 사내 정보
		- vectorDB
	- 그래프 핵심 요소
		- node: 각종 작업 흐름
		- edge: 노드 이동 규칙
		- state: 노드간 정보를 공유하는 용도
		- graph: 노드, 상태, 엣지를 포함하는 모든 요소
	- 그래프 핵심 기능
		- 워크플로우를 그래프로 설계
		- 필요시 세부 작업 단위를 서브 그래프로 분리
		- 작업 상태 저장을 위한 Checkpointer 도입
		- 챗봇 대화 중지 및 재개 작업을 위한 Interrupt와 Command 활용
		- 노드 병렬 실행과 Reducer 함수
		- 스트리밍 기반 챗봇 응답 처리

- 서버 실행 준비
	- 기존 API 활용 질의 응답 (FastAPI와 LLM)
	```python3
		python3 -m venv .venv
		source .venv/bin/activate
		which python3 # 경로 확인
		pip install -r requirements.txt
		uvicorn app.main:app --reload
	```
	- 민감정보 질의 응답 (sLLM 적용)
	- 비구조화 정보 질의 응답(벡터 DB 기반 유사도 검색)
	- LangChain 정리

- fast api 서버 구조 이해

- openai 활용
	- LLM 호출
	- temperature는 클로드 최신버전에서 사용 불가
	- LangChain의 SDK 직접 활용보다 장점
		- 역할: 공통 인터페이스 호출
		- 모델 변경: 공통 인터페이스를 통한 교체 용이
		- 프롬프트: Prompt 객체로 관리
		- 컴포넌트 연결: LCEL로 연결
		- 응답 처리: 메시지 파서 활용
		- Tool: bind_tools로 모델에 연결

- QUERY_ACTION 작업
	- Query - 실시간 SQL 생성
		- rule, few-shot (예시 기반 쿼리)
		- Few-shot
			- 질문과 SQL 한 쌍으로 구성
			- 과도한 비용 발생 우려가 있어서 적절한 분량 필요
		- SQL문 Validation, self-healing
			- LLM을 통해 생성된 SQL은 검증 과정이 필수
			- 검증 방식
				- 주석 제거 - 주석 공격 방지
				- SELECT only
				- 화이트리스트 테이블 제한
				- 타인 데이터 조회 방지
				- 데이터 개수 제한 - DB 부하 발생 방지

	- Action - 기존 API 활용


## ❓ 질문
<!-- 질문은 Discussions Q&A에 올리고 링크만 남겨 주세요 -->
- https://github.com/Mash-Up-Android/ai-study/discussions/7



## 🛠 실습
- 링크: https://github.com/citytexi/langchain_langgraph_langsmith
- 한 줄 요약: 나 서버를 잘 몰라서 겁나 어려움
- 막혔던 점 / 배운 점:

### 막혔던 점
- 서버 지식이 필요한 Docker, server 구조 등등이 기초 지식이 없어서 어려움
- 강의 설명 자체가 병목? 이론만 설명해주는게 아니라 코드를 설명해주는 느낌이라 뭔가뭔가였음

### 배운 점
- Docker, server 구조
- Claude로 변경하는 방식이 단순한 sdk 구조가 아니어서 변경하기 편했고 이래서 쓰는구나 하고 몸소 체험함

