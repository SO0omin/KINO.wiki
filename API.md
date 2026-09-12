# API

전체 명세는 서버 기동 후 `localhost:8080/swagger-ui/index.html` 에서 확인할 수 있습니다.

## 인증 정책

| 구분 | 범위 |
|:--|:--|
| 공개 | 메인, 영화, 극장, 상영시간표, 좌석 조회, 예매번호 확인, 인증 |
| 인증 필요 | 예매, 결제, 마이페이지, 쿠폰, 좋아요 |

인증이 필요한 요청은 헤더에 토큰을 싣습니다.

```
Authorization: Bearer {token}
```

## 인증

| 메서드 | 경로 | 설명 |
|:--|:--|:--|
| `POST` | `/api/auth/signup` | 회원가입 |
| `POST` | `/api/auth/login` | 로그인 |
| `GET` | `/api/auth/check-username` | 아이디 중복 확인 |
| `POST` | `/api/auth/find-id` | 아이디 찾기 |
| `POST` | `/api/auth/reset-password-request` | 비밀번호 재설정 메일 발송 |
| `GET` | `/api/auth/reset-password-info` | 재설정 토큰 검증 |
| `POST` | `/api/auth/reset-password` | 비밀번호 변경 |
| `POST` | `/api/auth/guest-signup` | 비회원 등록 |
| `POST` | `/api/auth/guest-login` | 비회원 인증 |
| `POST` | `/api/auth/kakao` | 카카오 로그인 |
| `POST` | `/api/auth/naver` | 네이버 로그인 |
| `POST` | `/api/auth/google` | 구글 로그인 |

### 로그인 응답

```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "username": "kino_user",
  "name": "홍길동",
  "memberId": 1
}
```

### 소셜 로그인 응답

미가입자는 `isRegistered`가 `false`로 내려오고, 프론트는 받은 정보를 채운 가입 폼으로 이동합니다.

```json
{
  "isRegistered": false,
  "provider": "KAKAO",
  "username": "user_a1b2c3d4",
  "name": "홍길동",
  "providerId": "1234567890",
  "profileImage": "https://..."
}
```

## 영화

| 메서드 | 경로 | 설명 |
|:--|:--|:--|
| `GET` | `/api/movies` | 목록. `type` `keyword` `sort` `memberId` |
| `GET` | `/api/movies/{id}/detail` | 상세. 리뷰 페이징 포함 |
| `POST` | `/api/movies/{movieId}/likes` | 좋아요 토글 |
| `DELETE` | `/api/movies/{movieId}/likes` | 좋아요 해제 |
| `GET` | `/api/movies/likes` | 내가 찜한 영화 |

`type`은 `ALL` 또는 `UPCOMING`, `sort`는 `TITLE_ASC`를 받습니다.

## 극장과 상영시간표

| 메서드 | 경로 | 설명 |
|:--|:--|:--|
| `GET` | `/api/theaters` | 극장 전체 목록 |
| `GET` | `/api/theaters/regions` | 지역 목록 |
| `GET` | `/api/timetable/theater` | 극장별 시간표. `theaterId` `date` |
| `GET` | `/api/timetable/movie` | 영화별 시간표. `movieId` `date` |

## 예매 필터

| 메서드 | 경로 | 설명 |
|:--|:--|:--|
| `GET` | `/api/ticketing/regions` | 지역 목록 |
| `GET` | `/api/ticketing/theaters` | 극장 목록. `regionId` `specialType` |
| `GET` | `/api/ticketing/movies` | 영화 목록 |
| `GET` | `/api/ticketing/available-movies` | 조건에 맞는 영화 ID |
| `GET` | `/api/ticketing/available-theaters` | 조건에 맞는 극장 ID |
| `GET` | `/api/ticketing/screenings` | 상영 일정 상세 |

## 좌석과 예매

| 메서드 | 경로 | 설명 |
|:--|:--|:--|
| `GET` | `/api/screenings/{screeningId}/seats` | 좌석 배치와 상태, 요금표 |
| `POST` | `/api/reservations/hold` | 좌석 선점과 예매 생성 |
| `GET` | `/api/reservations/verify/{reservationNumber}` | 예매번호 확인 |

### 좌석 선점 요청

> [!NOTE]
> 예매 주체는 서버가 토큰에서 확정합니다. 요청 본문에 회원 식별자를 담지 않습니다.

```json
{
  "screeningId": 1,
  "tickets": [
    { "seatId": 101, "priceType": "ADULT" },
    { "seatId": 102, "priceType": "YOUTH" }
  ]
}
```

```json
{ "reservationId": 42 }
```

선점에 성공하면 좌석은 `HELD`가 되고 10분 뒤 자동 해제됩니다.

## 결제

| 메서드 | 경로 | 설명 |
|:--|:--|:--|
| `GET` | `/api/payments/{reservationId}` | 결제 화면용 예매 상세 |
| `POST` | `/api/payments/prepare` | 금액 확정과 쿠폰·포인트 선점 |
| `POST` | `/api/payments/confirm` | 승인 요청과 예매 확정 |

### 준비 요청과 응답

```json
{
  "reservationId": 42,
  "screeningId": 1,
  "tickets": [{ "seatId": 101, "priceType": "ADULT" }],
  "memberCouponId": 7,
  "usedPoints": 1000
}
```

```json
{
  "reservationId": 42,
  "orderId": "ORD-a1b2c3d4",
  "orderName": "왕과 사는 남자",
  "originalPrice": 15000,
  "discountAmount": 2000,
  "usedPoints": 1000,
  "finalAmount": 12000
}
```

### 승인 요청과 응답

```json
{
  "paymentKey": "tviva20260910...",
  "orderId": "ORD-a1b2c3d4",
  "amount": 12000
}
```

```json
{
  "paymentId": 15,
  "reservationNumber": "KINO-260910-000042"
}
```

> [!IMPORTANT]
> `amount`가 서버가 계산한 금액과 다르면 승인하지 않고 거부합니다.
> 이미 승인된 주문을 다시 요청하면 기존 결과를 그대로 돌려줍니다.

## 마이페이지

| 메서드 | 경로 | 설명 |
|:--|:--|:--|
| `GET` | `/api/mypage/summary` | 요약 정보 |
| `GET` `PUT` | `/api/mypage/profile` | 프로필 조회와 수정 |
| `DELETE` | `/api/mypage/profile/delete` | 회원 탈퇴 |
| `POST` | `/api/mypage/profile/password` | 비밀번호 변경 |
| `GET` | `/api/mypage/reservations` | 예매 내역 |
| `POST` | `/api/mypage/reservations/{id}/cancel` | 예매 취소 |
| `GET` `POST` | `/api/mypage/vouchers` | 관람권 조회와 등록 |
| `GET` `POST` | `/api/mypage/cards` | 멤버십 카드 조회와 등록 |
| `GET` | `/api/mypage/points` | 포인트 내역 |
| `POST` | `/api/mypage/point-password` | 포인트 비밀번호 설정 |
| `GET` | `/api/mypage/reviews` | 내가 쓴 리뷰 |
| `POST` `DELETE` | `/api/mypage/social/link` | 소셜 계정 연동과 해제 |

## 쿠폰

| 메서드 | 경로 | 설명 |
|:--|:--|:--|
| `GET` | `/api/coupons/my` | 보유 쿠폰 |
| `GET` | `/api/coupons/downloadables` | 받을 수 있는 쿠폰 |
| `POST` | `/api/coupons/redeem` | 코드로 등록 |
| `POST` | `/api/coupons/download-all` | 전체 받기 |
| `POST` | `/api/coupons/download-selected` | 선택 받기 |

## 리뷰

| 메서드 | 경로 | 설명 |
|:--|:--|:--|
| `POST` | `/api/reviews` | 리뷰 작성 |
| `GET` | `/api/reviews/check-availability/{reservationNumber}` | 작성 가능 여부 |

리뷰는 예매번호로 관람 사실을 확인한 뒤 작성할 수 있고, 예매 1건당 1개만 허용됩니다.

## 검표

| 메서드 | 경로 | 설명 |
|:--|:--|:--|
| `POST` | `/api/admin/tickets/verify-and-use` | 티켓 코드 검증과 발급 처리 |

## WebSocket

| 항목 | 값 |
|:--|:--|
| 엔드포인트 | `/ws-seat` SockJS |
| 구독 | `/topic/seats/{screeningId}` |

변경된 좌석만 배열로 내려옵니다.

```json
[
  { "seatId": 101, "status": "HELD" },
  { "seatId": 102, "status": "HELD" }
]
```

## 에러 응답

| 상태 | 형태 |
|:--|:--|
| `400` | `{ "error": "BUSINESS_ERROR", "message": "이미 선택된 좌석입니다." }` |
| `400` | `{ "error": "INVALID_INPUT", "message": "..." }` |
| `401` | 인증 실패 또는 토큰 만료 |

---

<div align="center">

[![Implementation](https://img.shields.io/badge/IMPLEMENTATION-1A1A1A?style=for-the-badge)](핵심-구현) [![Setup](https://img.shields.io/badge/SETUP-1A1A1A?style=for-the-badge)](로컬-개발-환경)

</div>
