# 이도현 · 커머스 백엔드 개발자

리워드와 프로모션 시스템을 만들고 운영해 온 백엔드 개발자입니다.
혜택이 두 번 나가거나 새지 않게 만드는 일과, 불안정한 레거시를 운영하면서 고치는 일을 가장 잘합니다.
AI 에이전트로 개발하고, 그 결과를 검증하는 도구와 규칙도 직접 만듭니다.

`Java` `Spring Boot` `PostgreSQL` `Oracle` `Redis` `Kubernetes` `Claude Code`

[LinkedIn](https://www.linkedin.com/in/leedohyun1985/) · [posselect.com](https://www.posselect.com) · [아키텍처 문서](https://architecture.leedohyun.com)

## 경력 요약

- **GS SHOP 이벤트·프로모션 파트 리더** (GS ITM, 2022.04 – 2026.06): 적립금·쿠폰의 중복 지급을 막고, 룰렛·출석·선착순 등 참여형 프로모션을 30건 이상 개발했습니다. 맡은 첫해에 운영 오류를 80% 이상 줄였습니다.
- **GS SHOP 보험몰 전환** (2026.05 – 2026.06): 약 20년 된 Struts·JSP 시스템을 AI 코딩 에이전트를 활용해 두 달 만에 Spring Boot로 전환했습니다.
- **GS리테일 MD 통합시스템** (2026.07 – 현재): 상품속성 관리와 계약·승인 업무를 개발하고 있습니다.

회사 코드는 공개할 수 없어, 아래 개인 프로젝트로 일하는 방식을 보여 드립니다.

## posselect.com: 혼자 운영하는 커머스 플랫폼

주문, 상품, 회원, 게이트웨이를 나눈 Spring Boot 4 서비스와 Next.js 화면을 Kubernetes(K3s)에서 운영합니다.
개인 프로젝트이고, 결제는 모의 결제입니다.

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

## AI 에이전트와 일하는 방식

여러 AI 코딩 도구(Claude Code, Codex, Antigravity)가 같은 저장소에서 일해도 품질 기준이 같도록 세 단계로 나눴습니다.

1. **공통 규칙:** `AGENTS.md`에 트랜잭션, 멱등성, 마이그레이션, 배포 규칙을 두고 모든 도구가 같은 내용을 읽습니다.
2. **영역별 검수:** 트랜잭션·멱등성, DB 마이그레이션, 캐시, 게이트웨이 경로를 맡은 서브에이전트가 변경을 검토합니다.
3. **자동 검사:** push 훅과 PR 검사가 같은 [`verify.sh`](https://github.com/lee-dohyun/order.api/blob/main/scripts/verify.sh)를 실행합니다. 수정본이 나온 CRITICAL 취약점이 있으면 배포가 멈춥니다.

AI의 의견은 참고로 쓰고, 통과 여부는 테스트와 스크립트로 판단합니다.

## 기술

- **백엔드:** Java, Spring Boot, Spring Cloud Gateway, MyBatis, JPA
- **데이터:** Oracle, MySQL, PostgreSQL, DB2, Redis
- **운영:** Kubernetes(K3s), Docker, GitHub Actions, Prometheus, Grafana, Loki, Jaeger, DataDog, ELK
- **프론트엔드:** Next.js, React, TypeScript
- **AI 개발:** Claude Code, MCP 서버·훅·서브에이전트 제작
