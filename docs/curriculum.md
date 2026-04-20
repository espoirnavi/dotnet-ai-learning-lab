# Study Curriculum

이 문서는 이 저장소의 실제 학습 커리큘럼을 정리한 문서입니다.

## 전체 기간

- 핵심 과정: 16주
- 권장 학습 시간: 주 6~8시간
- 목표: AI 개념을 C#/.NET 기준으로 체득하고, 실습 + 문서화까지 연결하기

---

## Week 00 - Setup

### 목표
- 학습 저장소 구조 만들기
- GitHub 업로드
- GitHub Pages 연결
- 문서 구조 정리

### 산출물
- README
- docs 구조
- Pages 사이트 연결

---

## Week 01 - First Chat App

### 목표
- LLM 앱의 최소 구조 이해
- .NET에서 첫 번째 chat app 만들기

### 읽을 것
- .NET AI overview
- Microsoft.Extensions.AI libraries
- Quickstart - Build an AI chat app with .NET

### 실습
- 최소 콘솔 chat app 만들기
- system message 추가
- conversation history 흐름 보기

### 산출물
- `labs/01-chat`
- `docs/weekly/week01.md`

### 배울 점
- 모델 호출은 앱의 한 부분이라는 점
- system message / history / input 구조

---

## Week 02 - Prompt Contracts

### 목표
- 프롬프트를 계약처럼 다루는 법 익히기

### 읽을 것
- Prompt guidance for GPT-5.4
- Prompt engineering

### 실습
- 작업 3개에 대해 입력/출력/완료 조건 정리

### 산출물
- `labs/02-prompts`
- `docs/concepts/prompt-contracts.md`
- `docs/weekly/week02.md`

### 배울 점
- 프롬프트는 감각이 아니라 계약이라는 점

---

## Week 03 - Function / Tool Calling

### 목표
- 모델과 앱 실행 루프 이해

### 읽을 것
- Invoke .NET functions using an AI model
- AI tool calling - .NET

### 실습
- local function 3개 tool로 연결
- tool description과 parameter 설계

### 산출물
- `labs/03-tools`
- `docs/concepts/tool-calling.md`
- `docs/weekly/week03.md`

### 배울 점
- 모델이 직접 실행하지 않고 앱이 실행한다는 구조

---

## Week 04 - State / Session

### 목표
- multi-turn 대화와 상태 유지 이해

### 읽을 것
- 지난주 코드 복습
- Agent/assistant형 대화 흐름 관련 메모 정리

### 실습
- 최근 대화 history 유지
- 세션 상태 객체 도입

### 산출물
- `labs/04-state`
- `docs/weekly/week04.md`

### 배울 점
- state가 없으면 assistant 경험이 약해진다는 점

---

## Week 05 - Semantic Search

### 목표
- RAG 전에 검색 구조부터 이해

### 읽을 것
- vector search 관련 .NET 자료
- RAG 개념 자료

### 실습
- 작은 문서셋으로 top-k 검색

### 산출물
- `labs/05-search`
- `docs/concepts/rag.md`
- `docs/weekly/week05.md`

### 배울 점
- RAG의 핵심은 검색이라는 점

---

## Week 06 - Data Ingestion

### 목표
- 문서를 청크로 나누고 검색 가능하게 만드는 과정 이해

### 읽을 것
- custom data / ingestion 관련 .NET 자료

### 실습
- 문서 읽기
- chunking
- metadata 정리

### 산출물
- `labs/06-ingestion`
- `docs/weekly/week06.md`

### 배울 점
- 검색 품질은 문서 전처리에서 많이 결정된다는 점

---

## Week 07 - RAG App

### 목표
- 검색 결과를 근거로 답변하는 앱 만들기

### 읽을 것
- AI app template 또는 RAG 관련 .NET 자료

### 실습
- 검색 → prompt 구성 → grounded answer

### 산출물
- `labs/07-rag`
- `docs/projects/rag-assistant.md`
- `docs/weekly/week07.md`

### 배울 점
- 검색 앱과 RAG 앱의 차이

---

## Week 08 - Eval Basics

### 목표
- AI 결과를 감이 아니라 기준으로 보기

### 읽을 것
- Evaluation best practices
- .NET evaluation quickstart

### 실습
- 질문 20개 평가셋 만들기
- pass/fail 기준 만들기

### 산출물
- `labs/08-evals`
- `docs/concepts/eval.md`
- `docs/weekly/week08.md`

### 배울 점
- eval이 있어야 개선이 가능하다는 점

---

## Week 09 - Eval Iteration

### 목표
- 점검 결과를 바탕으로 개선하기

### 읽을 것
- 실패 케이스 로그
- eval 개선 포인트 정리

### 실습
- 프롬프트/검색/구조 수정
- 개선 전후 비교

### 산출물
- `labs/09-eval-iteration`
- `docs/weekly/week09.md`

### 배울 점
- AI 개발은 회귀 관리가 중요하다는 점

---

## Week 10 - Agent Basics

### 목표
- chat app과 agent app의 차이 이해

### 읽을 것
- Microsoft Agent Framework Overview

### 실습
- single-agent 구조 맛보기

### 산출물
- `labs/10-agent`
- `docs/weekly/week10.md`

### 배울 점
- agent는 마법이 아니라 오케스트레이션 구조라는 점

---

## Week 11 - Workflow

### 목표
- agent와 deterministic workflow 구분하기

### 읽을 것
- Agent Framework 관련 workflow 자료

### 실습
- 질문 → 검색 → 검증 → 답변의 단계화

### 산출물
- `labs/11-workflow`
- `docs/weekly/week11.md`

### 배울 점
- 모든 걸 agent로 만들 필요는 없다는 점

---

## Week 12 - MCP Concept

### 목표
- 내 기능을 AI가 호출 가능한 능력으로 바꾸는 관점 익히기

### 읽을 것
- Get started with .NET AI and MCP

### 실습
- MCP로 노출할 기능 후보 정리

### 산출물
- `docs/concepts/mcp.md`
- `docs/weekly/week12.md`

### 배울 점
- 연결 구조가 모델 자체만큼 중요하다는 점

---

## Week 13 - MCP Server

### 목표
- 최소 MCP 서버 만들기

### 읽을 것
- Create a minimal MCP server using C#

### 실습
- tool 1~2개를 가진 최소 MCP 서버 만들기

### 산출물
- `labs/13-mcp-server`
- `docs/weekly/week13.md`

### 배울 점
- 기존 기능을 AI가 부를 수 있게 만드는 감각

---

## Week 14 - UI Layer

### 목표
- 지금까지 만든 기능에 얇은 UI 붙이기

### 읽을 것
- .NET AI app template

### 실습
- 질문 입력 / 답변 / 근거 표시 화면

### 산출물
- `labs/14-ui`
- `docs/weekly/week14.md`

### 배울 점
- 콘솔과 UI는 경험이 다르다는 점

---

## Week 15 - Local vs Cloud

### 목표
- 로컬 모델과 클라우드 모델의 차이 이해

### 읽을 것
- local model 연결 자료
- 기존 구조 복습

### 실습
- 같은 질문셋으로 품질/속도/비용 비교

### 산출물
- `labs/15-local-vs-cloud`
- `docs/weekly/week15.md`

### 배울 점
- 모델 선택과 시스템 구조를 구분해서 볼 것

---

## Week 16 - Capstone

### 목표
- 작은 업무형 assistant 하나 완성하기

### 후보 주제
- 기술자료 Q&A
- 로그/예외 triage
- 체크리스트/작업 분해 assistant

### 필수 포함 요소
- tool 2개 이상
- 검색/RAG
- 최소 평가셋
- 문서화

### 산출물
- `capstone/` 또는 `labs/16-capstone`
- 프로젝트 문서
- 회고 문서

### 배울 점
- 조각 기술을 하나의 시스템으로 묶는 경험