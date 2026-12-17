# 매추리 · Maechuri

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-39823B?style=flat-square&logo=springboot&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white)

## 프로젝트 개요

**매추리는 매일 새로운 사건을 수사하는 웹 추리 게임입니다.** 플레이어는 사건 현장을 조사하고 용의자에게 직접 질문합니다.<br>
수사 노트에 모인 단서와 진술을 대조해 범인을 찾고 추리 결과를 제출합니다.

### 핵심 특징

- **매일 새로운 사건** — 매일 자정에 다음 날 공개할 사건을 미리 생성합니다.
- **자유로운 심문** — 플레이어가 질문을 입력하면 AI가 사건 정보와 용의자의 입장에 맞춰 답합니다.
- **로그인 없이 이어지는 수사** — 같은 브라우저에서 세션 쿠키를 유지하면 이전에 발견한 단서와 사실을 다시 확인할 수 있습니다.

### 프로젝트 정보

| 항목 | 내용 |
| --- | --- |
| 개발 기간 | 2025년 12월 ~ 2026년 3월 · 11주간의 [개발 기록](#history) |
| 개발 인원 | 2명 |
| 플랫폼 | 웹 브라우저 · [수사 노트 화면 예시](https://github.com/Apptive-Game-Team/MaechuriClient/blob/HEAD/docs/VISUAL_DEMO.md) |

[기술 스택](#stack) · [시스템 아키텍처](#architecture) · [배포 아키텍처](#deployment) · [주요 기능](#features) · [주요 API](#api) · [테스트 전략](#tests) · [기술적 과제](#engineering) · [저장소 활동](#activity)

<a id="stack"></a>

## 기술 스택

| 저장소 | 주요 기술 | 담당 기능 |
| --- | --- | --- |
| [클라이언트](https://github.com/Apptive-Game-Team/MaechuriClient) | React | 현장 탐색, 대화 화면, 수사 노트 |
| [메인 서버](https://github.com/Apptive-Game-Team/MaechuriMainServer) | Kotlin, Spring Boot, WebFlux | 사건 생성 일정, 게임 세션, 수사 기록 |
| [AI 서버](https://github.com/Apptive-Game-Team/MaechuriAIServer) | Python, FastAPI, Gemini, PostgreSQL, pgvector, Redis | 사건 생성, 대화에 필요한 정보 검색, 추리 결과 판정 |

개발 과정에서 Gemini CLI와 GitHub Copilot을 사용했습니다.

<a id="architecture"></a>

## 시스템 아키텍처

메인 서버가 사건 생성과 실시간 수사 요청을 구분해 처리합니다.<br>
사건 생성은 백그라운드에서 진행하며, 플레이 중에는 조사 대상에 따라 데이터베이스를 조회하거나 AI 서버에 답변을 요청합니다.

```mermaid
flowchart LR
    C["React 클라이언트"] -->|현장 조사 · 심문 · 정답 제출| M["메인 서버"]
    M -->|단서 조회 · 수사 기록 저장| D[("데이터베이스")]
    M -->|다음 날 사건 요청 · 진행 상황 확인| A["AI 서버"]
    M -->|용의자 질문 · 추리 결과| A
    A -->|진술 · 새로운 사실 · 판정| M
    M -->|조사 결과| C
```

### 사건 생성과 실시간 수사의 분리

사건 하나를 만드는 동안 플레이어가 기다리지 않도록 공개 일정과 수사 요청을 분리했습니다.<br>
메인 서버는 다음 날 사건을 미리 준비하고, 플레이어가 조사하는 동안에는 이미 생성된 사건을 사용합니다.

```mermaid
sequenceDiagram
    participant M as 메인 서버
    participant A as AI 서버
    participant R as Redis
    M->>A: 다음 날 사건 생성 요청 (key, theme)
    A->>R: 작업 등록
    A-->>M: 작업 키와 상태 반환
    A->>A: 백그라운드에서 사건 생성
    loop 완료 또는 실패까지 최대 240회
        M->>A: 30초 간격으로 작업 상태 조회
        A->>R: 키에 해당하는 상태 조회
        R-->>A: 작업 상태와 결과
        A-->>M: 진행 상태 또는 완료된 사건 ID
    end
```

### 수사 노트의 데이터 구조

[세션 필터](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/global/config/GameSessionFilter.kt#L19-L48)는 브라우저의 `game_session_id` 쿠키를 읽고, 값이 없거나 UUID 형식에 맞지 않으면 새 ID를 발급합니다.<br>
[수사 기록](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/game/service/InteractionService.kt#L125-L142)에는 단서의 설명을 복사하는 대신 어떤 대상을 언제 조사했는지 저장합니다.

| 필드 | 역할 | 예시 |
| --- | --- | --- |
| `gameSessionId`, `scenarioId` | 플레이 세션과 사건 구분 | 같은 사건을 조사하는 두 플레이어의 세션 구분 |
| `recordTag`, `recordId` | 기록 종류와 해당 항목 식별 | `c:1`은 단서, `s:1`은 용의자, `f:1`은 밝혀진 사실 |
| `interactedAt` | 조사 시각 기록 | 용의자와 대화하거나 단서를 확인한 시각 |

[수사 노트 조회](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/game/service/RecordService.kt#L61-L106)에서는 세션 기록을 종류별로 묶습니다.<br>
예를 들어 단서 5개를 발견했다면 해당 사건의 단서 목록을 한 번 조회한 뒤 발견한 ID만 골라냅니다.<br>
이 방식은 항목마다 데이터베이스에 요청하는 횟수를 줄이지만, 발견하지 않은 단서도 메모리로 읽어옵니다.

<a id="deployment"></a>

## 배포 아키텍처

각 저장소의 `main` 브랜치에 변경 사항이 올라오면 GitHub Actions가 해당 구성 요소를 빌드합니다.<br>
[클라이언트 워크플로](https://github.com/Apptive-Game-Team/MaechuriClient/blob/main/.github/workflows/deploy.yml)는 `npm ci`와 `npm run build`를 실행해 정적 파일을 GitHub Pages에 배포합니다.<br>
두 서버는 각각 Docker 이미지를 만들어 GitHub Container Registry(GHCR)에 게시합니다.

```mermaid
flowchart TB
    subgraph CI["GitHub Actions · 빌드와 게시"]
        C["클라이언트 · npm"] --> P["GitHub Pages"]
        M["메인 서버 · Docker Buildx"] --> GM["GHCR · maechuri-main"]
        A["AI 서버 · Docker Buildx"] --> GA["GHCR · maechuri-ai"]
    end
    subgraph RUN["실행 환경"]
        B["브라우저"] -->|수사 요청| S["Spring Boot"]
        S -->|사건 생성 · 대화 · 판정| F["FastAPI"]
        F -->|작업 상태| R[("Redis")]
        F -->|사건 정보 검색| D[("PostgreSQL · pgvector")]
    end
    P -->|정적 파일| B
    GM -.->|이미지 실행| S
    GA -.->|이미지 실행| F
```

점선은 게시한 이미지를 실행하는 단계입니다. 두 서버의 공개 워크플로는 GHCR에 이미지를 올리는 단계까지 포함합니다.<br>
운영 서버의 이미지 교체와 컨테이너 재시작은 이 워크플로에 포함되지 않습니다.

### Docker 이미지 구성

두 서버 모두 `linux/arm64`용 이미지를 빌드합니다. 배포 버전을 추적하려면 `latest`와 함께 게시하는 커밋 태그를 확인합니다.

| 서버 | 빌드 및 실행 방식 | 이미지 태그 |
| --- | --- | --- |
| [메인 서버 Dockerfile](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/main/Dockerfile) | Gradle과 JDK 21로 실행 JAR을 빌드한 뒤 JRE 21 이미지에 JAR만 복사합니다. | [메인 서버 CI](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/main/.github/workflows/ci.yml) · `latest`, 전체 커밋 SHA |
| [AI 서버 Dockerfile](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/main/Dockerfile) | Python 3.12 이미지에 BGE-M3 모델을 미리 내려받고 Uvicorn으로 FastAPI를 실행합니다. | [AI 서버 CI](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/main/.github/workflows/ci.yml) · `latest`, `sha-<짧은 커밋 SHA>` |

### AI 서버와 Redis 로컬 실행

[AI 서버 저장소](https://github.com/Apptive-Game-Team/MaechuriAIServer) 루트에서 [환경 변수 예시](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/main/.env.example)를 참고해 `.env`를 준비합니다.<br>
[Docker Compose](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/main/docker-compose.yml)는 AI 서버와 Redis를 실행합니다.<br>
PostgreSQL 연결과 외부 AI 서비스 인증 정보는 별도로 설정합니다.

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

[게임 컨트롤러](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/game/controller/ScenarioController.kt#L26-L143)의 기본 경로는 `/api/scenarios`입니다. 아래 경로는 기본 경로 뒤에 붙습니다.

| 메서드 | 경로 | 용도 |
| --- | --- | --- |
| GET | 기본 경로 | `year`, `month`로 사건 일정을 조회합니다. 생략하면 현재 연월을 사용합니다. |
| GET | `/today/data/map` | 오늘의 사건 지도를 불러옵니다. |
| GET | `/{scenarioId}/data/map` | 선택한 사건의 지도를 불러옵니다. |
| POST | `/{scenarioId}/interact/{objectId}` | 단서를 조사하거나 인물에게 질문합니다. |
| GET | `/{scenarioId}/records` | 수사 노트에 모인 기록을 조회합니다. |
| GET | `/{scenarioId}/records/{recordId}` | `f:1`처럼 종류와 번호를 지정해 항목 하나를 조회합니다. |
| POST | `/{scenarioId}/solve` | 추리 결과를 제출하고 판정을 받습니다. |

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
| [사건 생성 스케줄러](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/main/src/test/kotlin/com/maechuri/mainserver/scenario/scheduler/ScenarioDailySchedulerTest.kt) | 다음 날 사건이 있으면 생성을 건너뛰고, 실패하거나 시간이 초과되면 정해진 횟수만큼 재시도하는지 확인합니다. |
| [시나리오 생성](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/main/app/test/test_scenario_generation_graph.py) | 시나리오 생성 단계가 지정한 순서대로 실행되는지 확인합니다. |
| [임베딩 모델](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/main/app/test/test_embedding.py) | 모델 로딩, 문장 벡터 생성, 유사도 계산과 다국어 입력 처리를 확인합니다. |

### 시간 초과 재현

[스케줄러 테스트](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/test/kotlin/com/maechuri/mainserver/scenario/scheduler/ScenarioDailySchedulerTest.kt#L153-L165)는 AI 서버가 계속 `PROCESSING`을 반환하도록 설정합니다.<br>
이때 생성 요청이 최대 횟수에 도달하면 이미지 생성과 사건 공개일 등록이 모두 실행되지 않아야 합니다.

메인 서버 저장소 루트에서 다음 명령으로 스케줄러 테스트만 실행할 수 있습니다.

```bash
./gradlew test --tests "*ScenarioDailySchedulerTest"
```

<a id="engineering"></a>

## 기술적 도전과 해결

### 단서 조사와 용의자 심문을 한 API로 처리하기

현장에서 단서를 클릭하면 이미 작성된 설명을 보여주면 됩니다.<br>
반면 용의자는 같은 질문이라도 사건과 인물에 따라 답변이 달라져야 합니다.<br>
[상호작용 서비스](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/game/service/InteractionService.kt#L35-L52)는 `objectId`의 앞 글자를 읽어 처리 방식을 선택합니다.

```kotlin
return when (tag) {
    "s" -> handleSuspectInteraction(scenarioId, objectRealId, request, gameSessionId)
    "i" -> handleDetectiveInteraction(scenarioId, request, gameSessionId)
    "c" -> handleClueInteraction(scenarioId, objectRealId, gameSessionId)
    else -> throw IllegalArgumentException("Unknown object id type: $tag. Must be 's', 'i', or 'c'")
}
```

- [단서 조사](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/game/service/InteractionService.kt#L110-L123) — `c:1`을 선택하면 데이터베이스에서 단서의 이름과 설명을 읽습니다. 이 요청에는 AI 호출이 필요하지 않습니다.
- [용의자 심문](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/game/service/InteractionService.kt#L71-L99) — `s:1`에 질문하면 AI 서버가 진술을 생성합니다.<br>
  응답에 `revealed_fact_ids`가 있으면 해당 사실을 수사 노트에 추가합니다.

### 다음 날 사건의 중복 생성과 실패 처리

서버를 다시 시작하거나 자정에 예약 작업이 실행되면 같은 날짜의 사건을 반복해서 요청할 수 있습니다.<br>
[스케줄러](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/main/src/main/kotlin/com/maechuri/mainserver/scenario/scheduler/ScenarioDailyScheduler.kt)는 먼저 다음 날 사건이 이미 등록되어 있는지 확인합니다.

사건이 없으면 AI 서버에서 작업 키를 받아 30초마다 상태를 확인합니다.<br>
한 번에 최대 2시간까지 기다리고 실패하면 다시 요청합니다.<br>
최초 요청을 포함해 한 번의 실행에서 최대 5회까지 시도합니다.

[AI 서버](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/e277bef51a5985a069a858ff682a22d4b917373c/app/api/routes/scenario.py#L111-L132)는 같은 키로 요청이 들어오면 Redis에서 기존 작업을 확인합니다.<br>
처리 중인 작업에는 HTTP 409를 반환하고, 완료한 작업에는 기존 사건 ID를 돌려줍니다.

```python
existing_task = await task_store.get(key)
if existing_task is not None:
    if existing_task.status == ScenarioStatus.PROCESSING:
        raise HTTPException(
            status_code=409,
            detail=f"Scenario generation already in progress for key: {key}"
        )
```

**중복 방지 범위**는 작업 키에 따라 달라집니다. [메인 서버](https://github.com/Apptive-Game-Team/MaechuriMainServer/blob/11826c146c47b4feecbf9a71cb61480a4b0c7992/src/main/kotlin/com/maechuri/mainserver/scenario/service/ScenarioGenerationService.kt#L15-L19)는 생성 요청마다 UUID를 새로 발급합니다.<br>
따라서 이전 요청의 응답이 늦어 재시도하면 두 작업의 키가 달라져 같은 날짜의 사건을 동시에 생성할 수 있습니다.

### AI 서버 빌드에서 임베딩 모델 재사용

소스 코드를 복사한 뒤 모델을 내려받으면 코드만 수정해도 Docker가 모델을 다시 다운로드합니다.<br>
[Dockerfile](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/main/Dockerfile)에서 BGE-M3 다운로드를 소스 복사보다 앞에 두고 [GitHub Actions](https://github.com/Apptive-Game-Team/MaechuriAIServer/blob/main/.github/workflows/ci.yml)에 빌드 캐시를 저장했습니다.<br>
이후 소스 코드만 바뀐 빌드에서는 기존 모델 레이어를 재사용할 수 있습니다.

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
