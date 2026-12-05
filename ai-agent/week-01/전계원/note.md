# 1. Prompt 엔지니어링

## 1) 개요

- 모델이 좋아져서 차이가 사러지긴 했지만 여전히 프롬프트에 따라 퀄리티는 천차만별임
- 프롬프트 엔지니어링 best case 는 공식문서에 있음
- 모델도 버전이 달라지면 가이드가 달라짐
- 가이드 읽기 귀찮으면 AI 시키셈
- 클로드한테 claude-prompting-best-practices 문서 보고 내가 작성한 prompt 중에서 공식문서에 맞지 않게 비효율적으로 작성한게 있는지 찾아달라고 해보자

## 2) 프롬프트 원칙

### (1) Specific, Not Abstract

- 명확하게 구체적으로 지시해라. AI 가 모를법한 정보를 내가 알려줘야 한다.
- "꼼꼼하게 코드 만들어줘...." "안전하게 해줘..." "시니어 개발자처럼 만들어줘..." 같은 애매한 말 쓰지 말고, 구체적으로 스펙을 적어줘야한다는 뜻
- 원칙이 진짜인지 검증할 수 있는데 'eval' 이이라고 함. eval 은 프롬프트의 테스트코드임.
- AI 한테 Prompt A 와 Prompt B 와 ~~ 테스트케이스에 대해 eval 로 확인해달라고 요청하면 됨.
- "claude plugin eval"이라는 기능이 있음 (claude code 2.1.269 이상 지원)

### (2) Only Destination, Not Every Step

- 일일히 어디를 고쳐야한다고 알려주지 말고, 목적지만 알려줘야한다는 내용
- 어떤 결과를 원하는지 구체적으로 설명하세요.
- eval 로 확인해보니 일일히 어디를 고쳐야한다고 알려주면 알잘딱으로 연관된 화면을 안고쳐줌

### (3) Use Few shot

- 원하는 예시 output 을 보여주자
- 예시가 넣은게 원하는 방향대로 잘 나올 가능성이 높음

### (4) Why, Not Just What

- 왜 그래야하는지 같이 알려줘야 한다.

### (5) Research First

- Opus 5.5 는 요청을 받으면 작업부터 하는 경향이 있음.
- 방법들을 research 하고 적절한 3가지 정도의 방법들 중 장단점 정리해서 알려주고, 내가 하나 고르면 그걸로 구현해달라고 하면 됨

## 3) 첨언

- 똑똑하지만 새로 온 직원 처럼 생각하면 편함
- "신중하게 생각해" "단계별로 생각해" "전문가처럼 생각해" 이거 이제 옛날말임. 요즘은 안통함
- 공식문서는 모델마다 따로 적혀있음. 모델이 발전하면 옛말이 될 수 있음
- 공식문서를 신뢰하시길.

---

# 2. Context 엔지니어링

## 1) 개요

- Context Engineering 은 AI 가 올바른 결과물을 만들 수 있도록 최적으로 Context 를 주는 것
- Context Rot(썩은 Context) : Context 가 많다고 무조건 좋은 것이 아님.
  - AI 도 집중 가능한 양이 한정되어있어서 Context 가 많다고 무조건 좋은게 아님. AI 는 토큰끼리 관계를 따지기에 정보가 많아질수록 집중력이 흩어짐. 실제로 Context 80% 채운상태에서 위험한 공격을 넣으면 캐치 못할 확률이 늘어남.
- Context 가 꽉찬상태에서 compact 하면 중요 내용을 빠뜨리니까 미리미리 compact 하자
- LangWatch 라는 곳에서 25%~45% 쯤에 compact 하는게 좋다고 연구 결과 뽑았음

## 2) Tip

- 새 작업은 `/clear` 로 비우고 시작하기
- 35% 정도 되면 autocompact 되도록 설정할 수 있음
- AI 랑 말이 잘 안통하면 clear 하고 새로 세션 시작하기
- 여러번 실패했던 대화에 더 이야기 쌓아봐야 소용 없다

## 3) Context 구성요소

- **System Prompt / System tools** : 기본 지시사항 / 파일읽기쓰기 같은 기본 도구, 클로드 자체세팅으로 최적화할일이 없음
- **MCP Tools / MCP Server instruction** : MCP 가 차지하는 Context, 연결된 MCP 를 사용하기 위한 안내문
- **Custom Agents** : 내가 직접 만든 subagent, plugin 이 만든 subagent
- **Memory Files** : CLAUDE.md 나 Memory.md 등. 세션을 켜자마자 통째로 들어감
- **Skills** : 스킬을 사용하기 위한 트리거 내용, Skills 의 md 는 lazy loading 이라서 사용할 때 읽음
- **Messages** : Claude 에 입력한 말이나 내용
- **Free space** : 남아있는 Context 공간
- **Auto compact buffer** : 자동 compact 하기 위한 buffer

## 4) Context 최적화 방법

- 세션을 켜자마자 채워지는 것 (MCP, Custom Agent, Memory Files, Skills) 와 일을 하면서 쌓이는 것(Messages)을 최적화하면 된다.
- 예전에 MCP 기능에 대한 목록 설명을 적었으나 요즘은 그럴필요 없이 기능 목록만 인덱싱하고 필요할때만 찾아서 가져옴.
- 요즘은 Plugin 은 켜두기만 하면 Context 로 들어가기에 여기서 많이 먹음
  - AI 한테 찾아서 최적화 해달라고 하면 됨
- 큰 데이터(output 이 큰 경우)는 스크립트 돌려서 요약만 받아오자. (쿼리 결과 전부 받지 말자)
- 로그가 1만줄 이면 Hook 으로 미리 골라서 쌓도록 미리 필터링하자
  - AI 한테 훅 설정해달라고 하면 됨
- SubAgent 활용하기 : SubAgent 는 자기 Context 에서 돌리고 메인에게 결과만 돌려주기에 절약 가능

## 5) Claude.md 오해와 진실

- 요청을 보낼때 마다 Context 정보들을 함께 보냄. Context 가 차있을수록 입력토큰이 많아짐
- import 는 긴 파일을 정리할 수 있지만 Context 비용을 줄여주진 않음. import 는 lazy loading 구조가 아니기 때문임
- rules 에 넣어주면 lazy loading 을 할 수 있음. Claude.md 는 파일 하나에 200줄 아래로 작성하는걸로 권장함
  - 이 또한 AI 에게 시키면 됨
- Claude.md 에 실수한거 추가하고 싶으면 실수를 두번째 할 때 추가하면 됨.
  - 이 또한 Claude 에게 세션 대화 기록 읽고 고쳐달라고 하면 됨
- AI 가 일할 때 Claude.md 를 가장 최우선할 것 같다고 생각하지만, 사실 이미 작성되어있는 파일을 참조하는데에 더 집중함 (Jetbrains Research, The Complexity Trap)
- Codex 는 Repository 의 패턴을 따라하는 경우가 굉장히 많음 (OpenAI, harness-engineering)
- Migration 하다가 중간에 멈추면 이 안좋은 패턴을 유독 베낄 때가 많음 (Building Claude Code with Boris Chemy)
  - 근데 다 migration 못한 상태이면 CLAUDE.md 에 따라하면 안되는 옛날 패턴들을 적으면 됨

---

# 3. Second Brain

## 1) 개요

- AI 를 위한 제 2의 저장소
- LLM Wiki (by Andrej Karpathy) : AI 가 읽고 주제별 위키 페이지로 정리하는 곳. 질문하면 목차 기반으로 빠르게 답함. Second Brain 을 위한 수단임
  - https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
- 다 넣는게 중요한게 아니라 필요한것만 넣는게 중요함 (lazy loading)

## 2) LLM Wiki 만드는 팁

### LLM Wiki 구성요소

- **raw source** : SSOT
- **wiki** : 원본데이터를 읽어서 주제별로 저장한 백과사전
- **스키마** : CLAUDE.md / 위키가 어떤 구조와 규칙으로 돌아가고 있는지 정리되어있음
- root 의 CLAUDE.md 도 수정됨

- **Codex (Jason Liu)** : 결정한 내용, 아직 안끝난 일, 사람정보도 넣음
- **Antropic (Eugene Yan)** : CLAUDE.md 에 용어집(약어, 프로젝트명, 동료명 등)을 정리함
- **Meta** : 조직이 어떤 문제를 어떻게 해석했는지 적은 파일, 용어마다 뜻을 적은 용어집
- **Paypal (Harper Reed)** : 600건의 회의 원문을 내용을 넣어서 지식 Graph 로 만듦
- **LangChain** : 모두 넣는건 빡세니까 중요한것만 요약해서 wiki 에 정리하자

- raw 에 원본을 두고, wiki 층에 잘 정리해서 AI 는 wiki 만 읽는 것이 핵심!
- Claude.md 에 '작업하다가 새로 알게된 지식은 LLM wiki 에 넣어줘' 하면 알아서 남긴다.
  - 이때 원문은 raw 에 요약하지 말고 그대로 넣으라고 해야함
  - 이 또한 AI 에게 시키면 됨.
- 정해진시간에 알아서 Second brain 에 축적될 수 있게 update 하는 작업도 해주자. (매번 수동업데이트하지 말고 자동으로 업데이트 되게 하자)

### 주의1) Second Brain 이 최신화가 안되면 품질이 떨어짐.

- 낡은 규칙을 따르는 문제가 생김. 낡은 Agents.md 는 없는게 나을수도 있다는 의견도 있음
- PR 올릴 때 문서도 같이 고치게 하면 좋음

### 주의 2) 같은 내용이 여기저기 있으면, 한쪽이 수정되었을 때 sync 가 안맞는 문제가 생김.

- OpenAI 는 SSOT 가 있으면 복붙하지 말고 링크를 연결하게 하자고 AGENTS.md 에 적음.
- Claude 또한 SSOT 원칙에 맞게 재구성 및 수정해달라고 하면 됨

## 3) Second Brain 확장법

- Github 은 하나의 Repository 전체 용량은 1GB 이하로 두고, 한 폴더에는 3000개까지 넣는것을 권장함. 자주 바뀌는 파일이 몰리면 Git 작업이 느려진다고 말함. (raw 폴더에 영상/PDF/이미지를 repo 가 아닌 git LFS 나 S3 같은 외부 저장소에 저장하고 링크만 주는게 용량 절약하기 좋음)
- md 가 너무 많아지면 AI 가 페이지를 못찾는 문제가 생김.
  - index.md 하나로 버틸 수 있는 규모는 100개 원본, wiki 수백개 까진 괜찮음.
  - 수백개가 넘는다면 wiki 를 주제별로 쪼개고 계층으로 관리하면 됨. 문서들은 관련있는 작업만 가져오도록 함.
  - 그래도 못찾으면 검색을 붙여야함. Karpathy 는 qmd 라는 라이브러리를 활용함. (md 파일을 컴퓨터에서 빠르게 찾는 라이브러리임. 키워드 및 벡터검색하는 원리임)
- Second Brain 을 같이 고치는 사람이 많아지면, 빠지는 문서가 생긴채로 쌓이는 문제가 있음
  - AI 가 정해진 주기마다 wiki 전체를 훑으면서 위키를 보완함.
  - OpenAI 는 고치는 PR 까지 올려서 자동수정함