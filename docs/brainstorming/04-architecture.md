# 04. 시스템 아키텍처

- 대화한 날: 2026-12-25
- 앞 문서: [03. 어떻게 개발할 것인가](03-development-approach.md)
- `[확정]`은 사용자가 정했거나 동의한 것, `[제안]`은 AI가 제안했고 아직 정하지 않은 것이다.

## 전체 구조 `[제안]`

```mermaid
flowchart TB
    subgraph clients["접속하는 쪽"]
        direction LR
        buyer["구매자 화면<br/>React + TypeScript"]
        sim["시뮬레이터<br/>매크로 + 가상 구매자"]
        admin["운영자 화면<br/>React + TypeScript"]
    end

    subgraph server["서버: Java 21 + Spring Boot 4 모듈리스"]
        api["REST API"]
        purchase["purchase<br/>선점과 구매 확정"]
        queue["queue<br/>줄 서기와 순번"]
        drop["drop<br/>드롭 일정과 재고 수량"]
        detection["detection<br/>단서와 의심도"]
    end

    redis[("Redis<br/>순번과 대기 상태")]
    mysql[("MySQL<br/>재고, 구매, 행동 기록")]

    buyer -->|HTTPS| api
    sim -->|같은 API| api
    admin -->|HTTPS| api

    api --> purchase
    api --> queue
    api --> drop

    purchase -->|구매 자격 확인| queue
    purchase --> drop
    queue --> drop

    queue -->|의심도 조회| detection
    queue -.->|행동 이벤트| detection
    purchase -.->|행동 이벤트| detection

    queue --> redis
    server --> mysql

    classDef client fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    classDef core fill:#f1f5f9,stroke:#475569,color:#0f172a
    classDef detect fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef store fill:#dcfce7,stroke:#15803d,color:#14532d
    class buyer,sim,admin client
    class api,purchase,queue,drop core
    class detection detect
    class redis,mysql store
```

실선은 직접 호출이고, 점선은 이벤트다.

## 정한 것 `[확정]`

- DB는 MySQL이다.
- 서버, 화면의 기술과 모듈리스는 [03 문서](03-development-approach.md)와 [ADR 0001](../adr/0001-modular-monolith.md)을 따른다.

## 제안과 이유 `[제안]`

- **Redis:** 대기 화면이 순번을 자주 조회하므로 순번과 대기 상태를 둔다. 2단계에서 추가한다.
- **재고의 정답은 MySQL에만 둔다.** Redis에 문제가 생겨도 재고보다 많이 팔지 않는다.
- **시뮬레이터는 서버와 별도 프로그램이다.** 화면 없이 구매자와 같은 API를 부른다. 누가 매크로인지는 시뮬레이터만 안다.
- **모듈의 의존은 한 방향이다.** queue와 purchase가 detection을 알고, detection은 둘을 모른다. 행동 이벤트의 형식을 detection이 정하면 순환 의존이 생기지 않는다.
- **대기 화면은 폴링으로 순번을 받는다.** 구현이 단순하고, 조회 간격이 탐지의 단서가 된다. 대안은 SSE다.

## 정하지 않은 것 `[미정]`

- 탐지가 멈췄을 때 의심도를 모르는 참가자를 통과시킬 것인가
- 배포할 곳
