

# 📄🎲 DocQ — PDF 퀴즈 배틀

![DocQ - PDF 퀴즈 배틀](assets/main.png)**문서를 퀴즈로, 학습을 게임처럼**

PDF를 올리면 AI가 퀴즈를 만들고, 최대 4명이 보드게임처럼 실시간으로 대결하는 서비스입니다.

![기간](https://img.shields.io/badge/기간-2026.01.06~02.13_(6주)-6DB33F)
![인원](https://img.shields.io/badge/인원-6명-4A90E2)
![담당](https://img.shields.io/badge/담당-Infra_·_AI_서버_아키텍처-F5A623)

---

## 🙋 My Role — 안성훈 (Infra)

> 6인 팀에서 **인프라 전체와 AI 서버 아키텍처**를 맡았습니다.
> AI 퀴즈 생성 요청을 **Redis 큐와 분산 락으로 비동기 처리하고 여러 GPU 워커에 나눠 병렬 처리**하도록 설계했고,
> **Jenkins · Docker · Nginx(HTTPS)** 로 CI/CD와 운영 배포 환경을 구축했습니다.

| 영역 | 내용 |
| --- | --- |
| ⭐ AI 파이프라인 | Redis 큐 스케줄러, GPU 워커 분산 락 + 병렬 처리, Webhook 콜백 |
| 🚀 CI/CD | Jenkins Pipeline, 브랜치 전략별 빌드/배포, Docker Compose 서비스 구성 |
| 🌐 Nginx / HTTPS | SSL 적용, 리버스 프록시 라우팅, 멀티 도메인 설정 분리 |
| 🔒 보안 | 외부 포트 최소화, 민감 정보 분리 |
| 📈 모니터링 | Prometheus + Grafana |
| 🖥️ 하이브리드 GPU | EC2 ↔ 로컬 GPU 서버 SSH 터널링 |

---

## 🛠 기여 상세

> 각 항목을 펼치면 **문제 → 해결 → 결과** 순서로 볼 수 있습니다.

<details open>
<summary>⭐ 1. AI 퀴즈 생성 파이프라인 — 비동기 분산 처리 구조로 전환</summary>

#### 🔍 문제

- PDF 분석(MinerU OCR, 레이아웃 파싱)과 LLM 퀴즈 생성을 **한 HTTP 요청 안에서 동기로 처리**해 수 분씩 걸렸습니다.
- 그 결과 Nginx·클라이언트에서 **타임아웃이 나고**, 여러 명이 동시에 요청하면 GPU 하나에 작업이 몰렸습니다.

#### 💡 해결

```mermaid
sequenceDiagram
    participant C as Client
    participant B as Spring Boot
    participant A as AI Service (FastAPI)
    participant Q as ai-redis (Queue/Lock)
    participant W as MinerU GPU Workers

    C->>B: PDF 업로드 / 방 생성
    B->>A: AI 작업 등록 (비동기)
    A->>Q: LPUSH mineru:queue
    A-->>B: jobId 즉시 반환
    B-->>C: Room(aiStatus = PROCESSING)
    loop Scheduler
        A->>Q: RPOP job
        A->>Q: SET worker:{port}:lock NX EX
        A->>W: 비어 있는 워커에 작업 할당 (ThreadPool)
    end
    W-->>A: 파싱 결과 → 퀴즈 생성
    A->>B: POST /ai/callback (completed / failed)
    B->>B: Room aiStatus 갱신, 퀴즈 저장
```

- **Redis 큐 기반 작업 스케줄러** (`docq-ai/app/scheduler/scheduler.py`)
  - 업로드 요청은 큐(`mineru:queue`)에 넣고 `jobId`를 바로 반환해, 요청과 처리를 분리했습니다.
- **Redis 분산 락으로 GPU 워커 독점 사용 보장**
  - `SET mineru:worker:{port}:lock NX EX 200`으로 워커 하나에는 작업이 하나만 들어가게 했습니다.
  - TTL을 걸어 두어 작업이 비정상 종료돼도 락이 자동으로 풀립니다.
  - 비어 있는 워커가 없으면 작업을 큐에 다시 넣어 대기시킵니다.
- **ThreadPoolExecutor로 병렬 처리**
  - 워커 수만큼 스레드풀을 만들어, 스케줄러 루프를 막지 않고 여러 작업을 동시에 처리합니다.
  - 워커는 `포트 → API URL` 매핑에 한 줄만 추가하면 늘어납니다 (현재 18000~18002, 3대).
- **Webhook 콜백으로 결과 전달**
  - AI 서버가 작업을 끝내면 Spring Boot `AiCallbackController`로 결과(completed/failed)를 보냅니다.
  - Room 엔티티에 `aiJobId`와 `AiStatus`를 저장해 작업 상태를 추적합니다 (`findByAiJobId`).
- **실패 처리와 리소스 정리**
  - 파일이 없거나 페이지 수를 넘거나 예외가 나면 실패 콜백을 보내고, `finally`에서 락 해제와 임시 PDF 삭제를 보장합니다.

#### ✅ 결과

- 긴 동기 요청을 없애 **타임아웃 문제를 해결**했습니다.
- 동시 요청은 **최대 3개 GPU 워커에서 병렬 처리**되고, 워커를 쉽게 늘릴 수 있는 구조가 됐습니다.

`Python` `FastAPI` `Redis` `ThreadPoolExecutor` `Spring Boot` `Webhook`

</details>

<details>
<summary>🚀 2. CI/CD 파이프라인 구축 (Jenkins + Docker)</summary>

- **Jenkins Pipeline**: `Checkout → Prepare Env Files → Build → Deploy`
- **브랜치 전략**
  - `master` / `develop`만 빌드하고, **`master`일 때만 운영 서버에 자동 배포**합니다.
  - GitLab Webhook을 연동해 push하면 바로 빌드가 시작됩니다.
- **민감 정보 분리**
  - API 키 같은 값은 Jenkins Credentials로 넣고, `application-local/prod.properties`와 `.env`는 git에서 뺐습니다.
- **컨테이너화**
  - Backend·Frontend Dockerfile 작성
  - Docker Compose로 서비스 전체 구성: `nginx` · `backend` · `frontend` · `redis` · `ai-service` · `ai-redis` · `prometheus` · `grafana`
  - 게임용 Redis와 AI 큐용 Redis(`ai-redis`)를 따로 둬서 서로 영향을 주지 않게 했습니다.

`Jenkins` `Docker` `Docker Compose` `GitLab Webhook` `AWS EC2`

</details>

<details>
<summary>🌐 3. Nginx 리버스 프록시 & HTTPS</summary>

- Nginx를 **SSL과 리버스 프록시만 맡는 컨테이너로 분리**했습니다.
- `docq.site`와 `i14d209.p.ssafy.io` 두 도메인에 Let's Encrypt SSL 인증서를 적용해 HTTPS로 서비스하고, HTTPS 환경에서 생긴 **CORS 문제를 해결**했습니다.
- **경로별 라우팅**

| Path | Upstream |
| --- | --- |
| `/api/` | backend:8081 (REST) |
| `/ws-docq` | backend:8081 (WebSocket/STOMP) |
| `/ai/` | ai-service |
| `/` | frontend (SPA) |

- 설정을 공통 파일(`common.conf`)과 도메인별 파일(`conf.d/`)로 나눠 **여러 도메인을 지원**합니다.
- 대용량 PDF와 오래 걸리는 AI 처리에 맞게 **body size(40MB)와 proxy timeout(60s → 300s)을 늘렸습니다**.
- SPA 새로고침 시 나던 404를 해결하고, 알 수 없는 경로는 홈으로 리다이렉트합니다.

`Nginx` `Let's Encrypt` `HTTPS` `WebSocket Proxy`

</details>

<details>
<summary>🔒 4. 인프라 보안 강화</summary>

- 외부에는 **80/443 포트만 열고**, Backend·Redis·AI 서비스는 Docker 내부 네트워크(`docq-network`)에서만 통신합니다.
- Nginx에서 `.git`, `.env` 같은 숨김 파일 접근을 차단하고, 프론트 컨테이너로 직접 들어오는 `/api`, `/ws` 요청은 404로 막았습니다.
- AI 콜백 엔드포인트처럼 **서버끼리만 호출하는 경로**는 Security 설정을 따로 분리했습니다.

</details>

<details>
<summary>📈 5. 모니터링 시스템 구축</summary>

- Spring Boot Actuator, **Prometheus**, **Grafana**로 백엔드 메트릭을 수집하고 볼 수 있게 했습니다.
- Prometheus 설정은 디렉터리 단위로 마운트해 컨테이너를 다시 배포해도 설정이 유지되게 했습니다.

`Spring Actuator` `Prometheus` `Grafana`

</details>

<details>
<summary>🖥️ 6. 하이브리드 GPU 연동 (EC2 ↔ 로컬 GPU 서버)</summary>

- MinerU(OCR, 레이아웃 파싱)는 GPU가 있어야 하는데, 클라우드 GPU 인스턴스는 비용이 큽니다.
- 그래서 EC2의 컨테이너와 **로컬 PC의 GPU 컨테이너를 SSH 터널링으로 연결**했습니다 (`host.docker.internal` 매핑).
- 덕분에 비용을 들이지 않고 GPU 추론 환경을 확보했습니다.

`SSH Tunneling` `Docker Network` `MinerU`

</details>

<details>
<summary>🧯 7. 트러블슈팅 기록</summary>

| 이슈 | 원인 | 해결 |
| --- | --- | --- |
| 장시간 AI 요청이 504로 끊김 | Nginx 기본 timeout 60s | timeout을 300s로 늘리고, 이후 비동기 큐 구조로 근본 해결 |
| PDF 업로드 시 413 오류 | `client_max_body_size` 기본값(1MB) | 40MB로 늘림 |
| 새로고침 시 SPA 404 | Nginx가 SPA 경로를 몰라서 | `try_files` 폴백과 알 수 없는 경로는 홈으로 리다이렉트 |
| HTTPS 전환 후 CORS 오류 | Origin이 바뀜 | `docq.site`에 맞게 CORS Origin 정리 |
| Redis 연결 실패 | 환경변수 매핑 오류 | compose `env_file`로 통일하고 host를 수정 |
| Prometheus 마운트 오류 | 남아 있던 컨테이너와 볼륨 충돌 | 파이프라인에 Docker cleanup 단계 추가 |
| Jenkinsfile 파싱 에러 | 문법 오류 | 파이프라인을 다시 구성 |

</details>

<details>
<summary>📚 8. 문서화</summary>

- 포팅 매뉴얼
- EC2 Docker 컨테이너 → 로컬 PC Docker 컨테이너 API 통신 가이드
- Spring Boot 모니터링을 위한 Prometheus·Grafana 설정 가이드

</details>

---

## 🏗 아키텍처

![아키텍처](assets/gif14.png)

---

## 🧰 기술 스택

| 분야 | 스택 |
| --- | --- |
| **Infra / CI·CD** ⭐ | `AWS EC2` `RDS` `Docker` `Docker Compose` `Jenkins` `Nginx` `Prometheus` `Grafana` |
| **AI** | `Python` `FastAPI` `MinerU` `OpenAI` `Redis` |
| **BE - API** | `Java` `Spring Boot` `JPA` `Spring Security` `MySQL` |
| **BE - Game** | `WebSocket` `STOMP` `Redis` |
| **FE** | `Vue.js` `TypeScript` `Pinia` `TailwindCSS` `Three.js` `Blender` |
| **협업** | `GitLab` `Jira` `Mattermost` |

---

## 🎮 서비스 소개

<details>
<summary>기획 의도</summary>

PDF는 학습과 업무에 꼭 필요한 문서지만, 분량이 많고 정적이라 **집중하기 어렵고 쉽게 지칩니다.**

DocQ는 *"문서를 잘 이해했는지 게임으로 확인할 수는 없을까?"* 라는 질문에서 시작했습니다.

문서를 처음 배우는 서비스가 아니라, **이미 읽은 문서를 얼마나 이해했는지 확인하는 데** 초점을 둡니다.

</details>

<details open>
<summary>주요 기능 미리보기</summary>

**메인 페이지**

![메인 페이지](assets/gif13.gif)

**PDF 기반 AI 퀴즈 자동 생성** — 문서의 핵심 개념과 흐름을 중심으로 퀴즈를 만듭니다.

![AI 퀴즈 생성](assets/gif1.gif)

**실시간 멀티플레이** — 한 방에서 최대 4명이 동시에 대결합니다.

![멀티플레이](assets/gif2.gif)

**턴제 보드게임** — 퀴즈를 맞힌 플레이어가 룰렛을 돌려 보드 위를 이동합니다.

![보드게임 1](assets/gif9.gif)
![보드게임 2](assets/gif10.gif)
![보드게임 3](assets/gif4.gif)
![보드게임 4](assets/gif3.gif)

**미니게임 & 아이템**

![미니게임 1](assets/gif5.gif)
![미니게임 2](assets/gif6.gif)
![아이템 1](assets/gif7.gif)
![아이템 2](assets/gif8.gif)

**결과 & 커뮤니티** — 유저끼리 PDF 기반 퀴즈를 공유하고 저장할 수 있습니다.

![결과](assets/gif11.gif)
![커뮤니티](assets/gif12.gif)

</details>

---

## 👥 팀원

| 팀원 | 역할 |
| --- | --- |
| 김현수 (팀장, BE) | 실시간 게임 서버 구조 설계, Redis 기반 이벤트 처리, 핵심 게임 로직 |
| **안성훈 (Infra)** | **AWS 인프라 구축, CI/CD 파이프라인, Nginx 설정, AI 서버 스케일아웃** |
| 홍현기 (AI) | PDF 분석 파이프라인, MinerU OCR·레이아웃 파싱, AI 퀴즈 생성 |
| 정인호 (FE) | 프론트엔드 구조 설계, 게임 씬 전환 및 상호작용, 성능 최적화 |
| 오창민 (FE) | UI/UX 엔지니어링, 반응성 디자인, 3D 모델링·애니메이션 |
| 임보경 (FE) | UI 컴포넌트 구현, 프론트엔드 유지보수, UX 개선 |
