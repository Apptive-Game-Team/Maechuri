# 매추리 · Maechuri

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&logo=thymeleaf&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white)

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-39823B?style=flat-square&logo=springboot&logoColor=white)
![Spring WebFlux](https://img.shields.io/badge/Spring%20WebFlux-327446?style=flat-square&logo=spring&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-528321?style=flat-square&logo=springsecurity&logoColor=white)
![R2DBC](https://img.shields.io/badge/R2DBC-27796B?style=flat-square)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![BGE-M3](https://img.shields.io/badge/BGE--M3-344B75?style=flat-square)
![ONNX Runtime](https://img.shields.io/badge/ONNX%20Runtime-333333?style=flat-square&logo=onnx&logoColor=white)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-A02020?style=flat-square&logo=sqlalchemy&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-D82C20?style=flat-square&logo=redis&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white)

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-196AC2?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![GHCR](https://img.shields.io/badge/GHCR-24292F?style=flat-square&logo=github&logoColor=white)

## 프로젝트 개요

**매추리** — 매일 새로운 사건의 현장을 조사하고 용의자를 심문하는 웹 추리 게임

### 핵심 특징

- **오늘의 사건** — 공개 시각에 바로 조사할 수 있도록 전날 자정에 미리 생성
- **자유 심문** — AI가 사건 정보와 용의자의 입장에 맞춰 플레이어의 질문에 답변
- **수사 노트** — 브라우저 세션 쿠키로 발견한 단서와 진술을 이어서 확인하고 추리 결과 제출

### 프로젝트 정보

| 항목 | 내용 |
| --- | --- |
| 개발 기간 | 2025년 12월 ~ 2026년 3월 · 11주간의 [개발 기록](#history) |
| 개발 인원 | 2명 |
| 플랫폼 | 웹 브라우저 · [수사 노트 화면 예시](https://github.com/Apptive-Game-Team/MaechuriClient/blob/HEAD/docs/VISUAL_DEMO.md) |

[기술 스택](#stack) · [시스템 아키텍처](#architecture) · [심문 에이전트](#용의자-심문-에이전트) · [사건 생성](#사건-생성-워크플로) · [배포 아키텍처](#deployment) · [주요 기능](#features) · [주요 API](#api) · [테스트 전략](#tests) · [핵심 설계](#engineering) · [저장소 활동](#activity)

<a id="stack"></a>

## 기술 스택

| 저장소 | 주요 기술 | 담당 기능 |
| --- | --- | --- |
| [클라이언트](https://github.com/Apptive-Game-Team/MaechuriClient) | React | 현장 탐색, 대화 화면, 수사 노트 |
| [메인 서버](https://github.com/Apptive-Game-Team/MaechuriMainServer) | Kotlin, Spring Boot, WebFlux | 사건 생성 일정, 게임 세션, 수사 기록 |
| [AI 서버](https://github.com/Apptive-Game-Team/MaechuriAIServer) | Python, FastAPI, Gemini, PostgreSQL, pgvector, Redis | 사건 생성, 대화에 필요한 정보 검색, 추리 결과 판정 |

- **개발 도구** — Gemini CLI, GitHub Copilot

<a id="architecture"></a>

## 시스템 아키텍처

![React에서 보낸 수사 요청을 메인 서버가 처리합니다. AI 서버는 Gemini로 진술과 판정을 생성하고 Redis와 PostgreSQL에서 작업 상태와 사건 정보를 조회합니다.](docs/architecture/maechuri-system.svg)

### 용의자 심문 에이전트

![질문과 단서를 받은 용의자 에이전트가 검색된 사실을 참고하고 필요할 때 자기 정보 도구를 호출하는 구조](docs/architecture/maechuri-agent.svg)

- **[사실 검색](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/e277bef51a5985a069a858ff682a22d4b917373c/app/services/npc/chat_service.py#L255-L270)** — 질문과 관련된 사실 중 현재 심문 압박도에서 공개할 수 있는 내용만 전달
- **[도구 호출](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/e277bef51a5985a069a858ff682a22d4b917373c/app/services/agent/suspect_actor.py#L91-L155)** — 용의자 정보가 부족하면 [`resolve_self_info`](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/e277bef51a5985a069a858ff682a22d4b917373c/app/services/npc/chat_service.py#L276-L318)로 사실을 조회하거나 생성한 뒤 답변을 다시 결정
- **[심문 기록](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/e277bef51a5985a069a858ff682a22d4b917373c/app/services/npc/chat_service.py#L319-L369)** — 세션의 압박도를 갱신하고 진술과 공개된 사실 ID 반환

### 사건 생성 워크플로

![사건 개요와 설정을 바탕으로 지도, 용의자, 단서를 생성하고 해결 가능성을 검토한 뒤 저장된 사건에 공개일을 등록하거나 관리자 요청으로 용의자와 단서 이미지를 생성하는 과정](docs/architecture/maechuri-workflow.svg)

- **[LangGraph](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/e277bef51a5985a069a858ff682a22d4b917373c/app/services/scenario/scenario_generation_graph.py#L40-L47)** — [단계별 결과를 저장](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/e277bef51a5985a069a858ff682a22d4b917373c/app/services/scenario/scenario_service.py#L77-L129)해 같은 요청에서 완료한 단계 재사용
- **[공개 예약](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/scenario/scheduler/ScenarioDailyScheduler.kt#L95-L124)** — 메인 서버가 완료된 사건 ID에 다음 날 날짜를 등록
- **[관리자 API](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/admin/AdminController.kt#L230-L235)** — 용의자와 단서의 외형 설명으로 [이미지를 생성해 MinIO에 저장](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/storage/service/ImageGenerationService.kt#L157-L224)

### 수사 노트의 데이터 구조

- **[세션 필터](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/global/config/GameSessionFilter.kt#L19-L48)** — `game_session_id` 쿠키가 없거나 UUID 형식이 아니면 새 ID 발급
- **[수사 기록 저장 코드](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/game/service/InteractionService.kt#L125-L142)**

| 필드 | 용도 |
| --- | --- |
| `gameSessionId`, `scenarioId` | 플레이 세션과 사건 구분 |
| `recordTag`, `recordId` | `c:1`은 단서, `s:1`은 용의자, `f:1`은 밝혀진 사실 |
| `interactedAt` | 대화 또는 단서 조사 시각 |

- **[수사 노트 조회](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/game/service/RecordService.kt#L61-L106)** — 종류별로 한 번씩 목록을 조회하고 발견한 ID만 선택

- **비용** — 개별 DB 요청은 줄지만 미발견 단서까지 메모리에 로드

<a id="deployment"></a>

## 배포 아키텍처

- **빌드 조건** — 각 저장소의 `main` 브랜치에 푸시
- **[클라이언트 워크플로](https://github.com/Apptive-Game-Team/MaechuriClient/blob/main/.github/workflows/deploy.yml)** — `npm ci`와 `npm run build` 실행 후 GitHub Pages에 정적 파일 배포
- **서버** — 메인 서버와 AI 서버의 Docker 이미지를 GitHub Container Registry(GHCR)에 각각 게시

![GitHub Actions에서 웹은 GitHub Pages로, 두 서버 이미지는 GHCR로 게시합니다. 브라우저는 메인 서버를 통해 AI 서버에 요청합니다.](docs/architecture/maechuri-deploy.svg)

- **운영 배포** — 컨테이너 교체와 재시작은 별도 진행

### Docker 이미지 구성

- **플랫폼** — `linux/arm64`

| 서버 | 빌드 및 실행 방식 | 이미지 태그 |
| --- | --- | --- |
| [메인 서버 Dockerfile](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/main/Dockerfile) | Gradle과 JDK 21로 실행 JAR을 빌드한 뒤 JRE 21 이미지에 JAR만 복사합니다. | [메인 서버 CI](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/main/.github/workflows/ci.yml) · `latest`, 전체 커밋 SHA |
| [AI 서버 Dockerfile](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/main/Dockerfile) | Python 3.12 이미지에 BGE-M3 모델을 미리 내려받고 Uvicorn으로 FastAPI를 실행합니다. | [AI 서버 CI](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/main/.github/workflows/ci.yml) · `latest`, `sha-<짧은 커밋 SHA>` |

### AI 서버와 Redis 로컬 실행

1. [AI 서버 저장소](https://github.com/Apptive-Game-Team/MaechuriAIServer) 루트에서 [환경 변수 예시](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/main/.env.example)를 참고해 `.env` 작성
2. PostgreSQL 연결과 외부 AI 서비스 인증 정보 설정
3. [Docker Compose](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/main/docker-compose.yml)로 AI 서버와 Redis 실행

```bash
docker compose up -d --build
docker compose ps
docker compose logs --tail 50 app
```

<a id="features"></a>

## 주요 기능

| 수사 단계 | 플레이어의 행동 | 서버의 처리 |
| --- | --- | --- |
| 현장 조사 | 사건 현장에서 물건을 선택합니다. | 단서의 이름과 설명을 조회하고 발견한 단서를 저장합니다. |
| 용의자 심문 | 수집한 증거를 바탕으로 질문합니다. | 관련 정보를 검색해 진술을 생성하고 새로 밝혀진 사실을 기록합니다. |
| 수사 노트 정리 | 단서와 진술을 모아 모순을 찾습니다. | 현재 세션과 사건에 해당하는 수사 기록을 반환합니다. |
| 추리 결과 제출 | 사건의 답을 제출합니다. | 제출한 답과 사건의 실제 내용을 대조해 결과를 반환합니다. |

<a id="api"></a>

## 주요 API

### 브라우저에서 메인 서버로 보내는 요청

- **[게임 컨트롤러](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/game/controller/ScenarioController.kt#L26-L143) 기본 경로** — `/api/scenarios`

| 메서드 | 경로 | 용도 |
| --- | --- | --- |
| GET | 기본 경로 | `year`, `month`로 사건 일정을 조회합니다. 생략하면 현재 연월을 사용합니다. |
| GET | `/today/data/map` | 오늘의 사건 지도를 불러옵니다. |
| GET | `/{scenarioId}/data/map` | 선택한 사건의 지도를 불러옵니다. |
| POST | `/{scenarioId}/interact/{objectId}` | [대상 ID](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/game/service/InteractionService.kt#L35-L52)에 따라 [단서 조회](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/game/service/InteractionService.kt#L110-L123)(`c:1`) 또는 [용의자 심문](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/game/service/InteractionService.kt#L71-L99)(`s:1`) |
| GET | `/{scenarioId}/records` | 수사 노트에 모인 기록을 조회합니다. |
| GET | `/{scenarioId}/records/{recordId}` | `f:1`처럼 종류와 번호를 지정해 항목 하나를 조회합니다. |
| POST | `/{scenarioId}/solve` | 추리 결과를 제출하고 판정을 받습니다. |

- **[요청 제한](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/global/config/ApiLimitConfig.kt)** — [`api_limit` 쿠키](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/global/config/factor/CookieFactor.kt#L9-L32)와 [`fingerPrintId` 헤더](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/global/config/factor/FingerPrintFactor.kt)에 각각 하루 100회 한도 적용

### 메인 서버에서 AI 서버로 보내는 요청

| 메서드 | 경로 | 처리 내용 |
| --- | --- | --- |
| POST | [`/api/scenarios/daily`](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/e277bef51a5985a069a858ff682a22d4b917373c/app/api/routes/scenario.py#L78-L142) | 작업 키와 주제를 받아 사건 생성을 예약합니다. |
| GET | [`/api/scenarios/tasks/{key}`](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/e277bef51a5985a069a858ff682a22d4b917373c/app/api/routes/scenario.py#L321-L343) | 작업의 진행 상태와 결과를 조회합니다. |
| POST | [`/api/chats/suspect`](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/e277bef51a5985a069a858ff682a22d4b917373c/app/api/routes/chat.py#L21-L49) | 용의자의 진술과 새로 드러난 사실의 ID를 반환합니다. |
| POST | [`/api/chats/general`](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/e277bef51a5985a069a858ff682a22d4b917373c/app/api/routes/chat.py#L77-L95) | 탐정과의 대화에 답변합니다. |
| POST | [`/api/scenarios/solve`](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/e277bef51a5985a069a858ff682a22d4b917373c/app/api/routes/scenario.py#L227-L251) | 사건 정보와 플레이어의 답을 대조합니다. |

<a id="tests"></a>

## 테스트 전략

| 대상 | 확인하는 동작 |
| --- | --- |
| [사건 생성 스케줄러](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/main/src/test/kotlin/com/maechuri/mainserver/scenario/scheduler/ScenarioDailySchedulerTest.kt) | 다음 날 사건이 있으면 생성 생략, 실패·시간 초과 시 재시도 |
| [시나리오 생성](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/main/app/test/test_scenario_generation_graph.py) | 사건 작성 → 설정 확장 → 세부 콘텐츠 생성 순서 |
| [임베딩 모델](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/main/app/test/test_embedding.py) | 모델 로딩, 문장 벡터 생성, 유사도 계산과 다국어 입력 처리 |

### 시간 초과 재현

- **[스케줄러 테스트](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/test/kotlin/com/maechuri/mainserver/scenario/scheduler/ScenarioDailySchedulerTest.kt#L153-L165)** — AI 서버가 계속 `PROCESSING`을 반환하도록 설정
- **검증 조건** — 재시도 한도에 도달하면 사건 공개일 등록 생략
- **실행 위치** — 메인 서버 저장소 루트

```bash
./gradlew test --tests "*ScenarioDailySchedulerTest"
```

<a id="engineering"></a>

## 핵심 설계

### 1. 추리 근거가 부족한 사건의 부분 재생성

- **문제** — 생성한 단서와 진술만으로 사건을 풀 수 없을 때 전체 생성을 반복하면 지도 생성 비용까지 다시 발생
- **[재생성 범위](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/e277bef51a5985a069a858ff682a22d4b917373c/app/services/scenario/scenario_service.py#L175-L223)** — 평가에서 지적한 내용을 반영해 용의자와 단서만 최대 2회 재생성. 끝까지 해결할 수 없으면 해당 작업을 실패로 처리

```python
self.state_manager.clear_intermediate_state(
    request_id, "suspects_result"
)
self.state_manager.clear_intermediate_state(
    request_id, "clue_result"
)
```

### 2. 다음 날 사건 생성 작업의 재시도와 중복 방지

![메인 서버가 다음 날 사건 생성을 요청하면 AI 서버가 Redis에 작업을 등록합니다. 메인 서버는 30초마다 최대 240회 상태를 조회합니다.](docs/architecture/maechuri-queue.svg)

- **[스케줄러](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/main/src/main/kotlin/com/maechuri/mainserver/scenario/scheduler/ScenarioDailyScheduler.kt)** — 기동 시점과 자정에 다음 날 사건이 없으면 생성 요청. 요청당 최대 2시간 대기하고 최초 요청 포함 최대 5회 시도
- **[AI 서버](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/e277bef51a5985a069a858ff682a22d4b917373c/app/api/routes/scenario.py#L111-L132)** — Redis에 같은 키가 있으면 처리 중에는 HTTP 409, 완료 후에는 기존 사건 ID 반환

```python
existing_task = await task_store.get(key)
if existing_task is not None:
    if existing_task.status == ScenarioStatus.PROCESSING:
        raise HTTPException(
            status_code=409,
            detail=f"Scenario generation already in progress for key: {key}"
        )
```

- **중복 방지 한계** — [메인 서버](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/scenario/service/ScenarioGenerationService.kt#L15-L19)는 요청마다 새 UUID 발급. 응답이 늦어 재시도하면 같은 날짜의 작업이 서로 다른 키로 동시 실행될 수 있음

### 3. 소스 변경 시 임베딩 모델 다운로드 생략

![소스 변경 시 BGE-M3 다운로드 레이어의 재사용 여부](docs/architecture/maechuri-build.svg)

- **빌드 설정** — [Dockerfile](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/main/Dockerfile)에서 BGE-M3 다운로드를 소스 복사 앞으로 이동하고 [GitHub Actions](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/main/.github/workflows/ci.yml)에 빌드 캐시 저장
- **[GitHub Actions 실행 2건](https://yunseong.dev/public/blog/project/maechuri/docker-caching-optimization)** — 이미지 빌드 및 게시 시간 20분 58초 → 1분 16초

<a id="history"></a>
<a id="주간-진행-상황"></a>

## 주간 진행 상황
| 기간 | 주요 작업 |
| --- | --- |
| 1~4주 차 | 게임 화면과 이동 기능, 단서 보관함, 용의자 대화 구현 |
| 5~8주 차 | 사건 생성 비동기 처리, 서버와 클라이언트 연동, 정답 제출 기능 구현 |
| 9~11주 차 | 수사 노트 화면, 이미지 자동 생성, 시나리오 선택 기능 추가 |

<details>
<summary>11주간의 작업 내역과 관련 PR 보기</summary>

### 11주 차 (26.03.02 - 26.03.08)
- **작업 내역**: 시나리오 생성 로직 고도화
- **AI 활용**: Github Copilot을 사용한 issue to pr 생성으로 코드 구현, gemini cli를 통한 자료 조사, 코드 생성
- **완료 기능**: 시나리오 생성 로직 고도화
- **PR 로그**:
    - [시나리오 생성 고도화](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/68)
    - [시나리오 선택 페이지 - main](https://github.com/Apptive-Game-Team/MaechuriMainServer/pull/37)
    - [시나리오 선택 페이지 - client](https://github.com/Apptive-Game-Team/MaechuriClient/pull/31)
    - [오늘의 시나리오 로직 수정](https://github.com/Apptive-Game-Team/MaechuriMainServer/pull/39)

### 10주 차 (26.02.23 - 26.03.01)
- **작업 내역**: 자동 이미지 생성 기능 구현, database 구조 단순화, map 시각화 관리자 페이지
- **AI 활용**: Github Copilot을 사용한 issue to pr 생성으로 코드 구현, gemini cli를 통한 자료 조사, 코드 생성
- **완료 기능**:
- **PR 로그**:
    - [map의 시각화 페이지 구현](https://github.com/Apptive-Game-Team/MaechuriMainServer/pull/29)
    - [이미지 자동 생성 기능 구현](https://github.com/Apptive-Game-Team/MaechuriMainServer/pull/31)
    - [이미지 생성을 위한 외견 설명 생성](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/60)
    - [database 구조 단순화 - ai - 1](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/58)
    - [database 구조 단순화 - ai - 2](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/62)
    - [database 구조 단순화 - main](https://github.com/Apptive-Game-Team/MaechuriMainServer/pull/33)
    - [좌표 정상화](https://github.com/Apptive-Game-Team/MaechuriMainServer/pull/35)
    - [map 생성 개선 - 2](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/66)
    - [map 생성 개선 - 1](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/64)

### 9주 차 (26.02.16 - 26.02.22)
- **작업 내역**: 마인드 펠리스 ui 구현, fact, clue 참조 정상화
- **AI 활용**: Github Copilot을 사용한 issue to pr 생성으로 코드 구현, gemini cli를 통한 자료 조사, 코드 생성
- **완료 기능**:마인드 펠리스 UI, 하드 코딩된 Today scenario 수정, DB 마이그레이션 적용, 세션 ID 관리
- **PR 로그**:
    - [마인드 펠리스 UI](https://github.com/Apptive-Game-Team/MaechuriClient/pull/25)
    - [하드 코딩된 Today scenario 수정](https://github.com/Apptive-Game-Team/MaechuriMainServer/pull/27)
    - [DB 마이그레이션 적용](https://github.com/Apptive-Game-Team/MaechuriMainServer/pull/25)
    - [세션 ID 관리](https://github.com/Apptive-Game-Team/MaechuriMainServer/pull/23)
    - [enum 리펙터링](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/56)

### 8주 차 (26.02.09 - 26.02.15)
- **작업 내역**: solve api 연결, solve ui 구현, ai server SBERT model 로드 문제 해결
- **AI 활용**: Github Copilot을 사용한 issue to pr 생성으로 코드 구현, gemini cli를 통한 자료 조사, 코드 생성
- **완료 기능**: solve api 연결, solve ui 구현, ai server SBERT model 로드 문제 해결
- **PR 로그**: Solve UI, Solve API, 관련된 Fact Id 반환, 모델 로드 문제 해결
    - [관련된 Fact Id 반환, 모델 로드 문제 해결](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/54)
    - [Solve UI](https://github.com/Apptive-Game-Team/MaechuriClient/pull/23)
    - [Solve API](https://github.com/Apptive-Game-Team/MaechuriMainServer/pull/21)

### 7주 차 (26.02.02 - 26.02.08)
- **작업 내역**: AI <-> Main <-> client 연결, 대화에서 fact 뽑아주기
- **AI 활용**: Github Copilot을 사용한 issue to pr 생성으로 코드 구현, gemini cli를 통한 자료 조사, 코드 생성
- **완료 기능**: AI <-> Main <-> client 연결
- **PR 로그**:
    - [redis](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/49)
    - [data2prompt mapper 모으기 & 버그 고침](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/51)
    - [main <-> ai 대화 연결](https://github.com/Apptive-Game-Team/MaechuriMainServer/pull/19)
    - [지난주 수정된 데이터 구조 반영](https://github.com/Apptive-Game-Team/MaechuriMainServer/pull/17)

### 6주 차 (26.01.26 - 26.02.01)
- **작업 내역**: 발표 준비, 시나리오 데이터 구조 수정 (단순화), map 구체화 로직 구현
- **AI 활용**: Github Copilot을 사용한 issue to pr 생성으로 코드 구현, gemini cli를 통한 자료 조사, 코드 생성
- **완료 기능**: 발표 준비, 시나리오 데이터 구조 단순화, map 로직 구현
- **PR 로그**:
    - [fact 통합](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/42)
    - [데이터 구조 가지치기](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/47)

### 5주 차 (26.01.19 - 26.01.25)
- **작업 내역**: main-server <-> ai-server 소통 기능 구현, 시나리오 생성 상호작용 방식 수정 (비동기 방식으로), 엔딩 판단 로직 고도화
- **AI 활용**: Github Copilot을 사용한 issue to pr 생성으로 코드 구현, gemini cli를 통한 자료 조사, 코드 생성
- **완료 기능**: game_session 방식 구현, 시나리오 생성 상호작용 방식 수정, 엔딩 판단 로직 고도화
- **PR 로그**:
    - [ai-main 연결](https://github.com/Apptive-Game-Team/MaechuriMainServer/pull/15)
    - [rag, game session](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/32)
    - [리펙터링 (일관성1)](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/35)
    - [리펙터링 (일관성2)](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/37)
    - [엔딩 판단](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/38)

### 4주 차 (26.01.12 - 26.01.18)
- **작업 내역**: 증거 인벤토리 및 참조(Reference) 시스템 구축, AI 대화 로직 고도화(SBERT 도입), API 호출 제한(Rate Limit) 및 지문(Fingerprint) 인식 구현, 인프라 배포 자동화
- **AI 활용**: SBERT 기반 임베딩 구현을 통한 대화 고도화, 환경변수 중앙 관리 및 CI 파이프라인 최적화
- **완료 기능**: yh.yunseong.dev 서버 환경(Docker) 구축, 2단계 맵 생성 파이프라인, 용의자 단서 생성 로직, 클라이언트 카메라/채팅 UX 개선, 참조 시스템 UI/UX
- **PR 로그**: 
    - [하루 API 양 제한 구현](https://github.com/Apptive-Game-Team/MaechuriMainServer/pull/13)
    - [Map 생성 파이프라인 및 고도화](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/18)
    - [용의자 대화 시스템 구현](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/16)
    - [SBERT Embedding 구현](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/22)
    - [레퍼런스 기능 구현 (Client)](https://github.com/Apptive-Game-Team/MaechuriClient/pull/17)
    - [카메라 시스템 및 채팅 UX 개선](https://github.com/Apptive-Game-Team/MaechuriClient/pull/15)
    - [API 호출 커스텀 (Fingerprint/Cache)](https://github.com/Apptive-Game-Team/MaechuriClient/pull/19)
- **다음 주 계획**: 증거 인벤토리 시스템 연동 완료, '시스템 과부화' 및 '자백 모드' 로직 구체화, SBERT를 활용한 RAG 성능 최적화

### 3주 차 (26.01.05 - 25.01.11)
- **작업 내역**: 대화 기능 초안, api 구현 (map, interaction), main ci 구현, 전장의 안개 기능 (raycasting), map 데이터 구조 수정, client api 연결
- **AI 활용**: Github Copilot을 사용한 issue to pr 생성으로 코드 구현, gemini cli를 통한 자료 조사, 코드 생성
- **완료 기능**: map interaction api (server, client), main server ci 구현, 전장의 안개 기능, map 데이터 구조 수정
- **PR 로그**: [대화 기능 초안](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/2), [api 구현](https://github.com/Apptive-Game-Team/MaechuriMainServer/pull/8), [docker ci](https://github.com/Apptive-Game-Team/MaechuriMainServer/pull/10), [전장의 안개](https://github.com/Apptive-Game-Team/MaechuriClient/pull/8), [맵 데이터 구조 변경](https://github.com/Apptive-Game-Team/MaechuriClient/pull/10), [client api 연결](https://github.com/Apptive-Game-Team/MaechuriClient/pull/12)
- **다음 주 계획**: RAG 구현, suspect 대화 기능 고도화, 게임 엔딩 체크 Tool 구현, Client ref 기능 구현

### 2주 차 (25.12.29 - 26.01.04)
- **작업 내역**: jwt 기능 구현, history 디지털 서명 설계, asset 저장 기능 구현, asset 관리 admin 페이지 구현, 시나리오 증거 제작 기능 구현
- **AI 활용**: Github Copilot을 사용한 issue to pr 생성으로 코드 구현, gemini cli를 통한 자료 조사, 코드 생성
- **완료 기능**: jwt 기능, history 서명 기능, asset 저장 기능, asset 관리 페이지, 시나리오 제작 기능, 증거 제작 기능
- **PR 로그**: [jwt 기능, 히스토리 서명](https://github.com/Apptive-Game-Team/MaechuriMainServer/pull/4), [asset 저장, 관리](https://github.com/Apptive-Game-Team/MaechuriMainServer/pull/6), [시나리오 제작](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/7), [증거 제작](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/9)
- **다음 주 계획**: 상호작용 시스템 통합, AI 대화 엔진 안정화, 시나리오 생성 자동화, 개인화 기능 구체화

### 1주 차 (25.12.22 - 12.28)
- **작업 내역**: minio 서버 구축, interface 구현, fast api 초기화, 용의자 생성 기능 구현, react 프로젝트 초기화, 게임 화면 구현, 플레이어 이동 구현, client CICD 배포 구현, asset loading system 구현
- **AI 활용**: Github Copilot을 사용한 issue to pr 생성으로 코드 구현, 이미지 생성으로 asset 생성 
- **완료 기능**: asset loading, client cicd, client player moving, 용의자 생성 기능
- **PR 로그**: [minio 기능 구현](https://github.com/Apptive-Game-Team/MaechuriMainServer/pull/2), [init fast api](https://github.com/Apptive-Game-Team/MaechuriAIServer/pull/2), [client 기능 구현](https://github.com/Apptive-Game-Team/MaechuriClient/pull/2), [CICD](https://github.com/Apptive-Game-Team/MaechuriClient/pull/6), [asset loading](https://github.com/Apptive-Game-Team/MaechuriClient/pull/4)
- **링크**: [게임 링크](https://apptive-game-team.github.io/MaechuriClient/)
- **다음 주 계획**: 인증 및 생태 유지 시스템 구축, 데이터 영속성 및 에셋 관리, 시나리오 생성 엔진 고도화

</details>

<a id="activity"></a>
<a id="저장소별-개발-현황"></a>

## 저장소별 개발 현황

### 메인 서버
![저장소 활동 통계](https://repobeats.axiom.co/api/embed/807ba9a553e20eb1be8d9dc1e0a27d92cdbb647a.svg "Repobeats 활동 통계")

### AI 서버
![저장소 활동 통계](https://repobeats.axiom.co/api/embed/c65b64c9b11cbeb770b768974e1e19fbbe55eb88.svg "Repobeats 활동 통계")

### 클라이언트
![저장소 활동 통계](https://repobeats.axiom.co/api/embed/0004691c34d22cb3f6baaff27f39c42fa380925a.svg "Repobeats 활동 통계")
