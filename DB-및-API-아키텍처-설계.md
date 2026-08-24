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

## 1-3. JSONB 개요

| 컬럼 | 내용 |
|---|---|
| `schedule` | focusStart/End, sleepTime, candidateBeverageIds |
| `biometric_snapshot` | 계산에 쓴 최종값 + `defaultsApplied` |
| `thresholds` | focusLower/Upper, sleepUpper (mg/L) |
| `recommendations` | beverageId·이름·구간·배수·caffeineMg 배열 (빈 배열 허용) |

## 1-4. 인덱스 (P0)

- `users (provider, provider_id)`
- `daily_rhythms (user_id, business_date)`
- `refresh_tokens (token_hash)`, `(user_id)`

## 1-5. 트랜잭션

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
- 리듬 응답에 예상 농도 곡선을 포함한다 (서버 계산, 10분 간격).
- 비회원 승계는 로그인 후 프론트가 `localStorage` → `POST /rhythms` 1회 호출.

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
