# 한옥 경매 (Hanok Auction)

> 블록체인 기반 실시간 라이브 경매 플랫폼

한옥 관련 상품을 **라이브 스트리밍**으로 소개하고, **실시간 경매**를 통해 거래할 수 있는 플랫폼입니다.
블록체인 에스크로를 활용해 안전한 거래를 보장하며, WebRTC 기반 라이브 방송과 WebSocket 실시간 입찰을 지원합니다.

---

## 주요 기능

- **실시간 라이브 경매** — WebRTC(LiveKit) 기반 라이브 방송 + WebSocket 실시간 입찰
- **블록체인 에스크로** — Ethereum 스마트 컨트랙트를 통한 안전한 거래
- **결제 시스템** — PortOne 연동 간편 결제
- **실시간 채팅** — STOMP WebSocket 기반 라이브 채팅
- **판매자 온보딩** — 판매자 등록 및 리포트 대시보드
- **상품 검색 및 필터링** — 카테고리별 상품 탐색
- **지갑 관리** — 충전 및 거래 내역 조회

---

## 기술 스택

| 분류 | 기술 |
|------|------|
| **Frontend** | React 19, TypeScript, Vite, TanStack Query, Framer Motion |
| **Backend** | Spring Boot 3.4, Java 21, Spring Security, JPA, Flyway |
| **실시간 통신** | WebSocket (STOMP), WebRTC (LiveKit) |
| **블록체인** | Ethereum, Web3j, Solidity (에스크로 스마트 컨트랙트) |
| **DB** | MySQL, Redis (Redisson) |
| **결제** | PortOne |
| **인프라** | AWS EC2, Docker, Nginx, Jenkins (Blue/Green 무중단 배포) |
| **모니터링** | Prometheus, Grafana, Loki, Promtail, InfluxDB |
| **스토리지** | Google Cloud Storage |
| **테스트** | Vitest (FE), JUnit + Testcontainers (BE), k6 (부하 테스트) |
| **코드 품질** | SonarQube, Spotless, ESLint |

---

## 아키텍처

<!-- 아키텍처 이미지를 추가해주세요 -->
![아키텍처](아키텍처_이미지_경로를_입력해주세요)

---

## 스크린샷

| 메인 페이지 | 라이브 경매 | 경매 입찰 |
|:-----------:|:----------:|:---------:|
| ![메인](스크린샷_경로) | ![라이브](스크린샷_경로) | ![입찰](스크린샷_경로) |

---

## 프로젝트 구조

```
├── fe/                # Frontend (React + TypeScript)
├── be/                # Backend (Spring Boot)
├── blockchain/        # Ethereum 스마트 컨트랙트
├── infra/             # Docker, Nginx 설정
├── k6/                # 부하 테스트 스크립트
└── Jenkinsfile        # CI/CD 파이프라인
```

---

## 실행 방법

### Frontend
```bash
cd fe
pnpm install
pnpm dev
```

### Backend
```bash
cd be
./gradlew bootRun
```

---

## 팀 구성

| 이름 | 역할 | 담당 |
|------|------|------|
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
