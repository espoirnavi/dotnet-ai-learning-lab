# RAG

## 한 줄 정의
필요한 문맥을 검색해서 모델에게 함께 제공하는 방식.

## 기본 흐름

```mermaid
flowchart TD
    A[User Question] --> B[Search Relevant Chunks]
    B --> C[Build Prompt with Context]
    C --> D[LLM Response]
    D --> E[Show Answer with Sources]
```

## 기억할 점
- RAG의 핵심은 검색이다
- 검색 품질이 나쁘면 답변 품질도 흔들린다
- 근거를 보여주는 습관이 중요하다
