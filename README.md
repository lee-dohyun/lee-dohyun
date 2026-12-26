# 이도현 · Forward Deployed Engineer (FDE)

**AI 기반 유통·커머스 개발자 | 고객 문제 정의부터 개발·운영까지 | AI 에이전트 · MCP · 컨텍스트 엔지니어링**

AI 에이전트로 유통·커머스 시스템을 개발합니다.
현업과 문제를 함께 정의하고, 기존 시스템과 보안 제약이 있는 운영 환경에 맞춰 직접 만들어 적용합니다.
상품 전시, 주문, 혜택, 이벤트처럼 고객이 쓰는 서비스와 그 뒤에서 상품·협력사·계약을 관리하는 내부 시스템을 모두 개발해 왔습니다.

[LinkedIn](https://www.linkedin.com/in/leedohyun1985/) · [posselect.com](https://www.posselect.com) · [아키텍처 문서](https://architecture.leedohyun.com)

## 고객 문제를 해결한 일

- **GS리테일 MD 통합시스템** (2026.07 – 현재): 상품과 계약 업무를 개발합니다. 현업의 요청을 시스템이 검증할 수 있는 업무 규칙으로 구체화하고, 정해지지 않은 예외는 구현안을 먼저 제시해 확정합니다.
- **GS SHOP 보험몰 전면 전환** (2026.05 – 2026.06): 약 20년간 운영된 Struts·JSP 시스템을 Claude Code를 활용해 두 달 만에 Spring Boot로 전환했습니다.
- **GS SHOP 이벤트 파트 리더** (2022.04 – 2026.06): 쿠폰 발급, 참여 조건, 중복 제한처럼 복잡한 규칙이 있는 참여형 프로모션을 30건 이상 개발했고, 맡은 첫해에 운영 오류를 80% 이상 줄였습니다.

## AI 에이전트로 일하는 방식

분석, 구현, 코드 리뷰, 테스트, 문서화까지 AI 에이전트를 활용합니다. 아키텍처, 도메인 규칙, 보안, 예외 처리는 직접 판단합니다.

- **컨텍스트 엔지니어링:** 업무 규칙과 결정 사항을 `AGENTS.md` 같은 규칙 파일에 쌓아, 세션이나 도구가 바뀌어도 이어서 개발합니다.
- **도구 제작:** 조회 전용 MCP 서버, 반복 작업을 맡는 스킬, 컴파일과 코딩 규칙을 점검하는 훅을 직접 만듭니다.
- **멀티 에이전트:** 코드 탐색, 개발, 리뷰, QA를 서브에이전트에 나눠 맡기고 결과를 교차 검증합니다.
- **결과 검증:** AI가 수정한 SQL은 변경 전 SQL과 같은 조건으로 실행해 결과를 비교합니다. 개인 프로젝트에서는 push 훅과 PR 검사가 같은 [`verify.sh`](https://github.com/lee-dohyun/order.api/blob/main/scripts/verify.sh)를 실행합니다.

## posselect.com: 혼자 운영하는 커머스 플랫폼

주문, 상품, 회원, 게이트웨이를 나눈 Spring Boot 4 서비스와 Next.js 화면을 Kubernetes(K3s)에서 운영합니다.
여러 AI 코딩 도구(Claude Code, Codex, Antigravity)와 함께 개발하는 개인 프로젝트이고, 결제는 모의 결제입니다.
회사 코드는 공개할 수 없어, 이 프로젝트로 일하는 방식을 보여 드립니다.

### 풀었던 문제

| 문제 | 해결 | 코드 |
|---|---|---|
| 응답이 늦어 다시 주문하면 주문이 두 건 생김 | 멱등 키와 유니크 인덱스로 재시도를 같은 주문에 묶음 | [마이그레이션](https://github.com/lee-dohyun/order.api/blob/main/src/main/resources/db/migration/V10__orders_idempotency_key.sql) · [테스트](https://github.com/lee-dohyun/order.api/blob/main/src/test/java/com/dh/order/service/OrderIdempotencyIntegrationTest.java) |
| 동시에 주문하면 재고가 있어도 실패함 | 낙관적 락 대신 조건부 UPDATE로 차감 | [쿼리](https://github.com/lee-dohyun/product.api/blob/main/src/main/java/com/dh/product/repository/InventoryRepository.java) · [동시성 테스트](https://github.com/lee-dohyun/product.api/blob/main/src/test/java/com/dh/product/service/InventoryConcurrentDeductionIntegrationTest.java) |
| 주문과 재고 DB가 나뉘어 한쪽만 성공할 수 있음 | 복원하지 못한 재고를 기록하고 스케줄러가 재시도 | [테스트](https://github.com/lee-dohyun/order.api/blob/main/src/test/java/com/dh/order/service/InventoryCompensationIntegrationTest.java) |
| 주문 상세 조회가 주문 상품 40만 행을 모두 읽음 | 인덱스를 추가해 74.87ms에서 0.59ms로 단축(격리 DB 측정) | [마이그레이션](https://github.com/lee-dohyun/order.api/blob/main/src/main/resources/db/migration/V17__add_order_performance_indexes.sql) |
| 한동안 주문이 없다가 들어온 첫 주문이 503으로 실패함 | CPU 한도에 걸린 초기 로딩이 원인임을 계측으로 확인하고 한도와 타임아웃을 조정 | [이슈](https://github.com/lee-dohyun/gateway/issues/410) |

### 구조

```
고객·관리자·파트너 화면 (Next.js)
              │
   Spring Cloud Gateway  ← 인증(Keycloak, JWT)·라우팅의 단일 진입점
              │
   ┌──────────┼──────────┐
auth.api  product.api  order.api   (Spring Boot, 서비스별 DB)
              │
   PostgreSQL · Redis · MinIO
```

설계를 결정한 이유는 [ADR](https://github.com/lee-dohyun/gateway/wiki/Architecture-Decision-Records)에, 장애에서 배운 점은 [재고 차감 트랜잭션 전파 함정](https://github.com/lee-dohyun/order.api/wiki/재고-차감-트랜잭션-전파-함정) 같은 위키 글에 남깁니다.

## 기술

- **AI 개발:** Claude Code, MCP 서버·스킬·훅·서브에이전트 제작, 컨텍스트 엔지니어링
- **백엔드:** Java, Spring Boot, Spring Cloud Gateway, MyBatis, JPA
- **프론트엔드:** Next.js, React, TypeScript, Nexacro
- **데이터:** Oracle, MySQL, PostgreSQL, DB2, Redis
- **운영:** Kubernetes(K3s), Docker, GitHub Actions, Prometheus, Grafana, Loki, Jaeger, DataDog, ELK
