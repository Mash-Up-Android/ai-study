# Week 01 · 이재성

## 💡 인사이트

### 전체 흐름
![전체 흐름](flow.png)

1. FastAPI 서버에서 분류형 LLM(OpenAI)으로 자연어 분기 후 데이터 조회
2. 단순 API 조회를 위한 질문일 경우 질문을 QUERY/ACTION으로 분류
   - QUERY는 실시간 쿼리를 생성 (Text-To-SQL)
   - ACTION은 API 명세를 제공해 해당 ACTION을 처리하기 위해 실행할 함수를 선택 (Tool Calling)
3. 민감 사용자 정보 조회는 RDB 조회 후 보안상 안전한 로컬 LLM으로 응답하게 처리 (sLLM)
4. 비구조화 질의는 VectorDB를 활용해 문자열 유사도 검색으로 질의 처리
   - 기존 RDB는 유사도 검색이 거의 불가능

## ❓ 질문
<!-- 질문은 Discussions Q&A에 올리고 링크만 남겨 주세요 -->
- 

## 🛠 실습
- 링크: `practice/이재성/<주제>`
- 한 줄 요약:
- 막혔던 점 / 배운 점:
