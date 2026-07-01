# API 명세서

> 각 기능마다 **① 요청 정보** → **② 응답 예시** 순서로 구성했습니다.

---

## 회원

### 1. 회원가입

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/users` | `email: String, password: String, nickname: String` | 필수<br>email: String<br>password: String<br>nickname: String |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 201 (성공) | `{ "nickname": "테스트777", "createdAt": "2024-03-26T09:59:50.000Z", "updatedAt": "2024-03-26T09:59:50.000Z", "deletedAt": null }` |
| 400 | `{ status: 400, message: 'required_email', data: null }` |
| 400 | `{ status: 400, message: 'required_password', data: null }` |
| 409 | `{ "status": 409, "message": "duplicate_email", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

---

### 2. 로그인

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/auth/login` | `email: String, password: String` | 필수<br>email: String<br>password: String |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "nickname": "테스트777", "createdAt": "...", "updatedAt": "...", "deletedAt": null, "authToken": "pGGXsa6vaKs615CYO0GpJjcDpN6WUjQa" }` |
| 400 | `{ status: 400, message: 'required_email', data: null }` |
| 400 | `{ status: 400, message: 'required_password', data: null }` |
| 401 | `{ "status": 401, "message": "invalid_email_or_password", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

---

### 3. 로그인 상태 확인

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/auth/me` | - | 필수<br>쿠키/세션 인증 필요 |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "nickname": "테스트777", "email": "test@test.com" }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

---

## 상품

### 4. 상품목록 조회

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/products` | - | 선택<br>page: Number<br>limit: Number |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "data": [ { "id": 1, "name": "상품A", "price": 10000, "image": "url" } ] }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

---

### 5. 상품 상세조회

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/products/:id` | - | 필수<br>id: Number (params) |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "id": 1, "name": "상품A", "price": 10000, "description": "상품 설명", "image": "url" }` |
| 404 | `{ "status": 404, "message": "product_not_found", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

---

## 주문서

### 6. 주문생성

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/orders` | `productId: Number, quantity: Number, message: String` | 필수<br>productId, quantity<br>선택<br>message (받는 사람 메시지) |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 201 (성공) | `{ "orderId": 1, "status": "pending", "totalPrice": 10000 }` |
| 400 | `{ status: 400, message: 'required_productId', data: null }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 404 | `{ "status": 404, "message": "product_not_found", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

---

### 7. 주문 취소

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| PATCH | `/api/orders/:id/cancel` | - | 필수<br>id: Number (params) |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "orderId": 1, "status": "cancelled" }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 404 | `{ "status": 404, "message": "order_not_found", "data": null }` |
| 409 | `{ "status": 409, "message": "already_paid", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

---

### 8. 주문내역

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/orders` | - | 필수<br>인증 필요 (로그인 사용자 기준) |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "data": [ { "orderId": 1, "status": "paid", "productName": "상품A" } ] }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

---

### 9. 주문 상세보기

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/orders/:id` | - | 필수<br>id: Number (params) |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "orderId": 1, "product": {...}, "message": "생일 축하해!", "status": "paid" }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 404 | `{ "status": 404, "message": "order_not_found", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

---

### 10. 결제 확인

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/orders/:id` | - | 필수<br>id: Number (params)<br>결제 상태 포함 조회 |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "orderId": 1, "status": "paid", "paidAt": "2024-03-26T09:59:50.000Z" }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 404 | `{ "status": 404, "message": "order_not_found", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

---

## 결제

### 11. 결제 완료 처리 (MOCK)

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/orders/:id/complete` | - (mock이므로 별도 파라미터 없어도 무방) | 필수<br>id: Number (params)<br>실제 PG 연동 없이 결제완료 처리, gift 자동 생성 |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "orderId": 1, "status": "paid", "giftId": 5 }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 404 | `{ "status": 404, "message": "order_not_found", "data": null }` |
| 409 | `{ "status": 409, "message": "already_paid", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

---

### 12. 결제 완료 확인

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/orders/:id` | - | 필수<br>id: Number (params)<br>결제 완료 화면 표시용 |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "orderId": 1, "status": "paid", "product": {...}, "message": "생일 축하해!" }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 404 | `{ "status": 404, "message": "order_not_found", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

---

## 선물함

### 13. 받은 선물 조회

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/gifts?status=unused` | - | 필수<br>status: String (unused/used, query)<br>인증 필요 (owner 기준) |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "data": [ { "giftId": 5, "status": "unused", "productName": "상품A" } ] }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

---

### 14. 선물 바코드 상세 조회

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/gifts/:id` | - | 필수<br>id: Number (params)<br>인증 필요 (owner 기준) |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "giftId": 5, "barcode": "1234567890", "status": "unused", "productName": "상품A" }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 404 | `{ "status": 404, "message": "gift_not_found", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

---

### 15. 선물 사용

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| PATCH | `/api/gifts/:id/use` | - | 필수<br>id: Number (params)<br>UNUSED → USED 상태 변경, used_at 기록 |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "giftId": 5, "status": "used", "usedAt": "2024-03-26T09:59:50.000Z" }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 404 | `{ "status": 404, "message": "gift_not_found", "data": null }` |
| 409 | `{ "status": 409, "message": "already_used", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

---

## 바코드

### 16. 바코드 사용

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| PATCH | `/api/gifts/:id/use` | - | 필수<br>id: Number (params)<br>선물 사용과 동일 엔드포인트 |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "giftId": 5, "status": "used", "usedAt": "2024-03-26T09:59:50.000Z" }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 404 | `{ "status": 404, "message": "gift_not_found", "data": null }` |
| 409 | `{ "status": 409, "message": "already_used", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

---

기능명을 소제목(`### N. 기능명`)으로 한 번만 명시하고, 그 아래 "① 요청 정보" / "② 응답 예시"로 구분해서 같은 단어가 중복되어 헷갈리는 문제를 없앴어요. 이대로 xlsx 파일로도 만들어드릴까요?