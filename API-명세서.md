# API 명세서 (P0)

> Base `/api/v1` · `camelCase` · Access: `Authorization: Bearer` · Refresh: httpOnly 쿠키  
> 리듬 GET/DELETE `/rhythms`는 당일 리듬만 다룬다. 귀속일은 서버가 계산한다.

| Depth1 | Depth2 | Request Method | URL | Request body | Response body | HTTP status / Error code | Message |
|---|---|---|---|---|---|---|---|
| 인증 | 카카오 로그인 시작 | GET | `/oauth2/authorization/kakao` | — | 카카오 로그인으로 리다이렉트 | 302 | — |
| 인증 | 카카오 콜백 | GET | `/login/oauth2/code/kakao` | — | 프론트로 리다이렉트 (Access Token 전달, Refresh 쿠키 설정) | 302 | — |
| 인증 | 카카오 콜백 | GET | `/login/oauth2/code/kakao` | — | — | 401 / `OAUTH_FAILED` | 인증에 실패했습니다. |
| 인증 | 토큰 재발급 | POST | `/api/v1/auth/refresh` | — (Refresh 쿠키) | `{"accessToken":"..."}` | 200 | — |
| 인증 | 토큰 재발급 | POST | `/api/v1/auth/refresh` | — | — | 401 / `TOKEN_EXPIRED` | 로그인이 만료되었어요. 다시 로그인해 주세요. |
| 인증 | 토큰 재발급 | POST | `/api/v1/auth/refresh` | — | — | 401 / `TOKEN_INVALID` | 유효하지 않은 인증 정보예요. |
| 인증 | 로그아웃 | POST | `/api/v1/auth/logout` | — | — | 204 | — |
| 사용자 | 조회 | GET | `/api/v1/users/me` | — | `{"id":1,"nickname":"유저","ageYears":27,"weightKg":62.5,"sensitivityLevel":3}` | 200 | — |
| 사용자 | 조회 | GET | `/api/v1/users/me` | — | — | 401 / `TOKEN_EXPIRED` | 로그인이 만료되었어요. 다시 로그인해 주세요. |
| 사용자 | 수정 | PATCH | `/api/v1/users/me` | `{"nickname":"유저","ageYears":27,"weightKg":64.0,"sensitivityLevel":4}` (보낸 필드만 변경, `null`이면 미입력) | GET과 동일 | 200 | — |
| 사용자 | 수정 | PATCH | `/api/v1/users/me` | — | — | 400 / `INVALID_NICKNAME` | 닉네임은 공백·특수문자 없이 10자 이내로 입력해 주세요. |
| 사용자 | 수정 | PATCH | `/api/v1/users/me` | — | — | 400 / `INVALID_BIOMETRIC` | 올바른 신체 치수를 입력해 주세요. |
| 음료 | 목록 조회 | GET | `/api/v1/beverages` | — | `[{"id":1,"name":"아메리카노","category":"COFFEE","containerType":"CUP","servingSizeMl":355,"caffeineMg":125}]` | 200 | — |
| 리듬 | 체험 | POST | `/api/v1/rhythms/preview` | `{"schedule":{"focusStartTime":"10:00","focusEndTime":"17:00","sleepTime":"23:00","candidateBeverageIds":[1,4]},"biometricProfile":{"ageYears":27,"weightKg":62.5,"sensitivityLevel":3}}` (생체 생략 시 표준값) | 아래 리듬 응답 | 200 | — |
| 리듬 | 체험 | POST | `/api/v1/rhythms/preview` | — | — | 400 / `SCHEDULE_OVERLAP` | 집중 시간과 취침 시간은 겹칠 수 없습니다. |
| 리듬 | 체험 | POST | `/api/v1/rhythms/preview` | — | — | 400 / `INVALID_BIOMETRIC` | 올바른 신체 치수를 입력해 주세요. |
| 리듬 | 체험 | POST | `/api/v1/rhythms/preview` | — | — | 400 / `BEVERAGE_NOT_FOUND` | 선택할 수 없는 음료가 포함되어 있어요. |
| 리듬 | 저장 | POST | `/api/v1/rhythms` | `{"schedule":{"focusStartTime":"10:00","focusEndTime":"17:00","sleepTime":"23:00","candidateBeverageIds":[1]}}` (생체는 `users`에서 조회) | 아래 리듬 응답 | 201 | 신규 저장 |
| 리듬 | 저장 | POST | `/api/v1/rhythms` | — | 아래 리듬 응답 | 200 | 당일 리듬 갱신 |
| 리듬 | 저장 | POST | `/api/v1/rhythms` | — | — | 400 / `SCHEDULE_OVERLAP` | 집중 시간과 취침 시간은 겹칠 수 없습니다. |
| 리듬 | 저장 | POST | `/api/v1/rhythms` | — | — | 400 / `BEVERAGE_NOT_FOUND` | 선택할 수 없는 음료가 포함되어 있어요. |
| 리듬 | 저장 | POST | `/api/v1/rhythms` | — | — | 401 / `TOKEN_EXPIRED` | 로그인이 만료되었어요. 다시 로그인해 주세요. |
| 리듬 | 조회 | GET | `/api/v1/rhythms` | — | 아래 리듬 응답 | 200 | — |
| 리듬 | 조회 | GET | `/api/v1/rhythms` | — | — | 404 / `RHYTHM_NOT_FOUND` | 오늘의 리듬이 아직 없어요. |
| 리듬 | 조회 | GET | `/api/v1/rhythms` | — | — | 401 / `TOKEN_EXPIRED` | 로그인이 만료되었어요. 다시 로그인해 주세요. |
| 리듬 | 삭제 | DELETE | `/api/v1/rhythms` | — | — | 204 | — |
| 리듬 | 삭제 | DELETE | `/api/v1/rhythms` | — | — | 404 / `RHYTHM_NOT_FOUND` | 오늘의 리듬이 아직 없어요. |

**리듬 응답 (체험 / 저장 / 조회 공통)**

```json
{
  "businessDate": "2026-08-24",
  "halfLifeHours": 5.0,
  "biometricProfile": {
    "ageYears": 27,
    "weightKg": 62.5,
    "sensitivityLevel": 3,
    "defaultsApplied": []
  },
  "thresholds": {
    "focusLowerMgPerL": 1.4,
    "focusUpperMgPerL": 4.7,
    "sleepUpperMgPerL": 1.4
  },
  "recommendations": [
    {
      "beverageId": 1,
      "beverageName": "아메리카노",
      "containerType": "CUP",
      "startTime": "09:00",
      "endTime": "11:00",
      "multiplier": 1.0,
      "caffeineMg": 125
    }
  ],
  "totalCaffeineMg": 125,
  "dailyLimitMg": 400,
  "concentrationCurve": {
    "intervalMinutes": 10,
    "points": [{ "at": "2026-08-23T22:00:00Z", "mgPerL": 0.0 }]
  },
  "warnings": ["MEDICAL_DISCLAIMER"]
}
```

- `warnings`: `MEDICAL_DISCLAIMER`(항상) · `YOUTH_ENERGY_DRINK` · `NO_CAFFEINE_TODAY`(추천 없음, 그래도 200)
- 공통 서버 오류: `500` / `INTERNAL_ERROR` — 일시적인 오류가 발생했어요. 잠시 후 다시 시도해 주세요.
