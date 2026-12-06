# HOUME

![HOUME Logo](https://img.shields.io/badge/HOUME-나다운%20집을%20만들어주는%20여정-FF6B6B?style=for-the-badge)
<img width="7680" height="4320" alt="image" src="https://github.com/user-attachments/assets/65321324-88d0-47c2-a17c-5fe9ed640ab9" />

<br/> <strong>"나다운 집을 만들어주는 여정, 하우미"</strong>

나만의 개성과 취향이 담긴 공간을 만들어가는 특별한 경험을 제공하는 서비스입니다.

---

## 📌 서비스 소개

HOUME는 내 집 사진을 기반으로 AI가 인테리어를 제안하고, 마음에 드는 가구를 찾아 가격까지 비교해볼 수 있는 서비스입니다.

### 주요 기능
- **AI 인테리어 이미지 생성** — 공간 사진과 취향을 바탕으로 인테리어 이미지를 생성
- **가구 탐색 · 추천** — 생성된 공간에 어울리는 가구 조회 및 추천
- **가격 비교** — 상품 URL 기반으로 유사 상품을 찾아 쿠팡·eBay 등 가격 비교
- **하우스 · 취향 · 크레딧 관리** — 사용자 공간 정보, 취향 설정, 이미지 생성 크레딧
- **어드민** — 가구/배너/가격비교 프리셋 등 운영 관리

---

## 🛠 Tech Stack

| 구분 | 기술 |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot, Spring Security, Spring Data JPA, OpenFeign |
| Database | PostgreSQL, Redis (Redisson) |
| Query | QueryDSL |
| Resilience | Resilience4j |
| Docs | Swagger (springdoc-openapi) |
| Monitoring | Sentry, Prometheus, Logstash(JSON 로깅), Discord 알림 |
| Load Test | k6 |
| Build | Gradle (멀티모듈) |

---

## 🏗 Architecture

**헥사고날(포트 & 어댑터) 아키텍처 + Gradle 7모듈** 구조입니다.
서비스 계층이 JPA 엔티티/리포지토리를 import 할 수 없도록 **gradle 의존 그래프로 컴파일 시점에 강제**합니다.

```
api ─▶ application, auth, external   (+ runtimeOnly infra)
application ─▶ domain, external, auth, common
infra ─▶ application, domain, external, auth, common
auth ─▶ domain, common
external ─▶ domain, common
domain ─▶ common
```

| 모듈 | 역할 |
|---|---|
| `houme-api` | 컨트롤러, 예외 처리, Security/Swagger 설정, 진입점 |
| `houme-application` | 서비스(유즈케이스), 요청/응답 DTO |
| `houme-domain` | 순수 도메인 모델, 포트(인터페이스) — Spring/JPA 의존 없음 |
| `houme-infra` | JPA 엔티티, 리포지토리, 어댑터, 스케줄러/크롤러 |
| `houme-auth` | JWT, 인증 필터 |
| `houme-external` | 외부 API 클라이언트 (Kakao, Naver, Gemini, FastAPI, Discord 등) |
| `houme-common` | 공통 응답(`ApiResponse`), 에러코드, 공유 DTO |

자세한 내용은 [`docs/architecture.md`](./docs/architecture.md), 새 도메인 추가 절차는 [`docs/hexagonal-pattern-guide.md`](./docs/hexagonal-pattern-guide.md)를 참고하세요.

---

## 🚀 Getting Started

```bash
# 빌드
./gradlew build

# 실행 (houme-api)
./gradlew :houme-api:bootRun
```

- 요구사항: JDK 21, PostgreSQL, Redis
- 환경 변수/설정은 `houme-api/src/main/resources`의 설정 파일을 참고하세요.
- API 문서: 실행 후 `/swagger-ui/index.html`

---

## 📂 Project Structure

```
HOUME-SERVER
├── houme-api            # Presentation
├── houme-application    # Use cases
├── houme-domain         # Domain model & ports
├── houme-infra          # Persistence adapters
├── houme-auth           # Authentication
├── houme-external       # External API clients
├── houme-common         # Shared
├── docs                 # 설계/가이드 문서
├── monitoring           # Prometheus/Grafana 등 모니터링 구성
└── k6                   # 부하 테스트
```

---

## 🏡 HOUME Server Developers

<div align="center">
  <table>
    <thead>
      <tr>
        <th>전재연</th>
        <th>임채륜</th>
        <th>구본탁</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
          <img style="width: 360px;" alt="전재연" src="https://github.com/user-attachments/assets/f3b23cf6-d4b2-4f40-9408-05157cd236bc" />
        </td>
        <td>
          <img style="width: 360px;" alt="임채륜" src="https://github.com/user-attachments/assets/64e4999c-be4e-483b-b888-b620369e684e" />
        </td>
        <td>
          <img style="width: 360px;" alt="구본탁"  src="https://github.com/user-attachments/assets/4f3aaa59-b88f-4ebf-9bf7-269c82eef80c" />
        </td>
      </tr>
      <tr align="center">
        <td>
          <a href="https://github.com/gdbs1107" target="_blank">@gdbs1107</a>
        </td>
        <td>
          <a href="https://github.com/PBEM22" target="_blank">@PBEM22</a>
        </td>
        <td>
          <a href="https://github.com/kbt82883" target="_blank">@kbt82883</a>
        </td>
      </tr>
    </tbody>
  </table>
</div>

<br />

---

## 🏡 Architecture

<img width="1940" height="1262" alt="image" src="https://github.com/user-attachments/assets/6a43109d-fb2d-40f5-b044-26f24ae0fa61" />
