# IF: 1997 — Backend

1997년 IMF 외환위기 시대를 배경으로 한 주식·경제 시뮬레이션 웹 게임의 백엔드 저장소입니다.
외부 주식 API 없이 자체 경제·시세 엔진으로 거래일 단위 가상 시장을 만듭니다.

## 역할
- 게임 상태 관리, 날짜 진행, 시세·경제·기업 상태 계산
- 주문 처리, 자산·잔고 관리, 배당금 지급, 이벤트 발생
- 게임 저장 및 금융 데이터 정합성 검증

## 아키텍처
모듈러 모놀리스: 하나의 Spring Boot 애플리케이션 안에서 기능을 모듈로 나눕니다.

```
게임 관리 · 시간 엔진 · 국가 경제 엔진 · 산업 엔진 · 기업 엔진
시세 생성 엔진 · 뉴스/이벤트 엔진 · 주식 거래 · 계좌/원장 · 기업 경영 · 저장/복구
```

## 기술 스택
| 영역 | 기술 |
| --- | --- |
| Language | Java 21 |
| Framework | Spring Boot, Spring Data JPA |
| Security | Spring Security, JWT |
| DB | PostgreSQL, Flyway |
| Infra | Docker, AWS, GitHub Actions |
| Test | JUnit, Testcontainers, k6 |
| Docs | Swagger / OpenAPI |

## 핵심 원칙
- 금액은 부동소수점 금지 (`Long`, `BigDecimal`)
- 모든 자금 변동은 원장(ledger)에 추가 전용으로 기록
- 매수·매도·날짜 진행은 트랜잭션 + 요청 ID로 멱등성 보장