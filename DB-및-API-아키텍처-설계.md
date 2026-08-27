# 1. 데이터베이스

- [ERD Cloud](https://www.erdcloud.com/d/XvuPpxEzsBmMZjdDG)

## 1-1. 저장소

| 용도 | 저장소 | 시점 |
|---|---|---|
| 사용자·리듬·음료·토큰 | PostgreSQL | P0 |
| 챗봇 로그 | PostgreSQL (필요 시 NoSQL 검토) | P1 |

## 1-2. 테이블

| 테이블 | 역할 | 핵심 제약 |
|---|---|---|
| `users` | 카카오 사용자 + 생체 정보(nullable). `provider`는 `"kakao"` | `UNIQUE (provider, provider_id)` |
| `beverages` | 음료 마스터 (앱 쓰기 API 없음) | `UNIQUE (name)` |
| `daily_rhythms` | 하루 리듬 스냅샷 | `UNIQUE (user_id, business_date)` |
| `refresh_tokens` | Refresh Token 해시 | `UNIQUE (token_hash)` |

- PK는 전부 `INTEGER`. P0 ERD에는 위 4테이블만 둔다.
- 생체 정보 NULL = 미입력. 표준값(20~39세 / 70kg / 보통)은 계산 시점에만 적용한다.
- `beverages` ↔ `daily_rhythms`는 FK 없음. 추천은 JSONB 스냅샷이라 마스터 변경과 과거 기록을 분리한다.
- 예상 농도 곡선은 저장하지 않는다. 추천·반감기·체중으로 재계산한다.

## 1-3. `daily_rhythms` 저장 방식

JSONB는 PostgreSQL이 JSON을 **컬럼 하나**에 통째로 넣는 타입이다. 묶음으로만 읽고 쓰는 값에만 쓴다.

| 데이터 | 방식 | 이유 |
|---|---|---|
| 집중 시작·종료, 취침 시각 | **컬럼** (`TIME` 3개) | 개수가 적고 구조가 바뀔 일이 없다 |
| 음료 후보 | **배열** (`INTEGER[]`) | 개수가 가변이고 타입이 같다 |
| 생체 정보 | **JSONB** | 계산 당시 값을 통째로 남기는 스냅샷 |
| 농도 기준선 | **컬럼** (`NUMERIC` 3개) | 개수가 고정이고 셋의 의미가 각각 다르다. 그래프 기준선으로 바로 읽는다 |
| 추천 섭취 목록 | **JSONB** | 개수가 가변이고 건마다 중첩 구조 (빈 배열 허용) |

- JSONB 안의 필드는 API와 같은 `camelCase`를 쓴다.
- JSONB를 `WHERE`·`ORDER BY` 조건으로 쓰지 않는다. 조건이 필요해지는 순간이 컬럼으로 승격할 시점이다.

## 1-4. 환경 변수

비밀(카카오 키·`JWT_SECRET`·DB URL)과 환경마다 달라지는 값(리다이렉트 URI·프론트 오리진·쿠키 도메인)만 환경 변수로 뺀다. 토큰 만료 시간처럼 공개돼도 되는 값은 `application.yml`에 둔다. 로컬은 `.env` + `.gitignore`. 전체 목록은 `.env.example`로 관리한다.


## 1-5. 인덱스

- `users (provider, provider_id)`
- `daily_rhythms (user_id, business_date)`
- `refresh_tokens (token_hash)`, `(user_id)`

## 1-6. 트랜잭션

- 격리: PostgreSQL 기본 **READ COMMITTED**
- `@Transactional`은 Service에만. 계산·외부 API 호출은 트랜잭션 밖
- 같은 날 리듬 재제출 → UPSERT (마지막 제출 우선)

***

# 2. REST API
- [API 명세서](API-명세서)
## 2-1. 공통

| 항목 | 규칙 |
|---|---|
| Base | `/api/v1` |
| 인증 | `Authorization: Bearer {accessToken}` |
| Refresh | httpOnly · Secure · SameSite=None 쿠키 |
| 날짜 / 시각 | `YYYY-MM-DD` / `HH:mm` (벽시계) / UTC ISO-8601 |
| 자정 넘는 구간 | 종료 < 시작이면 다음 날로 해석 |

## 2-2. 상태 코드

| 코드 | 용도 |
|---|---|
| 200 / 201 / 204 | 조회·갱신 / 생성 / 삭제·로그아웃 |
| 400 / 401 / 403 / 404 | 입력·규칙 / 인증 / 권한 / 없음 |
| 429 / 500 | Rate Limit(P1) / 서버 오류 |

성공 응답은 봉투 없이 본문 그대로. 에러는 ProblemDetail + `code`

## 2-3. 엔드포인트

| Method | 경로 | 인증 | 설명 |
|---|---|---|---|
| GET | `/oauth2/authorization/kakao` | — | 카카오 로그인 시작 |
| GET | `/login/oauth2/code/kakao` | — | 카카오 콜백 |
| POST | `/api/v1/auth/refresh` | 쿠키 | 토큰 재발급 |
| POST | `/api/v1/auth/logout` | 필요 | 로그아웃 |
| GET / PATCH | `/api/v1/users/me` | 필요 | 내 정보 조회·수정 |
| GET | `/api/v1/beverages` | — | 음료 목록 |
| POST | `/api/v1/rhythms/preview` | — | 계산만 (비회원) |
| POST | `/api/v1/rhythms` | 필요 | 계산 + 당일 저장 |
| GET / DELETE | `/api/v1/rhythms` | 필요 | 당일 조회·삭제 |

- `preview`는 본문에 생체 정보 가능. `POST /rhythms`는 서버의 `users` 값을 사용한다.
- 카카오 콜백은 Refresh 쿠키만 심고 프론트로 리다이렉트한다. 신규 가입이면 `?signup=true`. Access Token은 프론트가 `/auth/refresh`로 받아간다.
- 리듬 응답에 **예상 농도 곡선**을 포함한다. 집중 시작 3시간 전 ~ 취침 3시간 후, 10분 간격.
- `GET /beverages`는 `id` 순으로 내려준다. 별도 정렬 컬럼을 두지 않는다.
- 비회원 승계는 로그인 후 프론트가 `localStorage` → `POST /rhythms` 1회 호출.

***

# 3. 코드 아키텍처
## 3-1. 패키지

```
com.caffeinerhythm
├─ global/     config, error, security, support
├─ auth/       api · application · domain · infra
├─ user/       api · application · domain · infra
├─ beverage/   api · application · domain · infra
└─ rhythm/     api · application · domain(model, calculator) · infra
```

- 도메인 간 참조는 **ID**. 계산기(`HalfLifeCalculator` 등)는 순수 함수, 프레임워크 의존 없음.
- 현재 시각은 `Clock` 주입. 상수는 한곳에 모은다.

## 3-2. 예외 처리

```
BusinessException(ErrorCode)
        ↓
GlobalExceptionHandler
        ↓
ProblemDetail + HTTP 상태
```

- 컨트롤러에 `try-catch`를 두지 않는다. 형식 검증은 DTO, 도메인 규칙은 도메인 계층.

## 4. 미결

| 항목 | 의미 | 시점 |
|---|---|---|
| 계정 삭제 방식 | 물리 삭제 vs 논리 삭제 | P1 |
| Rate Limit · Redis | 챗봇 출시 때 재검토 | P1 |