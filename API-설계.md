# API 명세서 — 팀1 상권 (테마②) / 익산역 인근 제휴 매장 버전

> 각 기능마다 **① 요청 정보** → **② 응답 예시** 순서로 구성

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

### 3. 로그아웃

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/auth/logout` | - | 필수<br>쿠키/세션 인증 필요 (로그아웃 및 세션 파기 처리) |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "message": "logout_success" }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

---

### 4. 로그인 상태 확인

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

## 상품 (익산역 인근 제휴 매장 상품)



### 5. 상품목록 조회

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/products` | `page: Number`<br>`limit: Number` | 선택<br>page: Number<br>limit: Number |

**② 응답 예시**

| status code | 내용 |
| --- | --- |
| 200 (성공) | `{ "data": [ { "id": 1, "name": "[익산역 로컬푸드마켓] 로컬푸드 선물세트", "price": 15000, "image": "url" }, { "id": 2, "name": "[중앙시장 떡갈비거리] 떡갈비 상품권", "price": 20000, "image": "url" } ] }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

▶ **변경 요약**: `name` 필드 값 안에 매장명을 `[매장명] 상품명` 형태로 포함. **필드 추가 없음.**

---

### 6. 상품 상세조회

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/products/:id` | - | 필수<br>id: Number (params) |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "id": 1, "name": "[익산역 로컬푸드마켓] 로컬푸드 선물세트", "price": 15000, "description": "익산역 도보 5분, 전북 익산시 익산대로 1. 익산역 도착 후 도보 5분 거리 제휴 매장에서 사용 가능하며, 발급일로부터 3개월간 유효합니다.", "image": "url" }` |
| 404 | `{ "status": 404, "message": "product_not_found", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

▶ **변경 요약**: 매장 주소·유효기간 안내 문구를 기존 `description` 필드 값 안에 포함. **필드 추가 없음.**


---

## 주문서

### 7. 주문생성

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/orders` | `productId: Number, quantity: Number, message: String` | 필수<br>productId, quantity<br>선택<br>message (받는 사람 메시지) |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 201 (성공) | `{ "orderId": 1, "status": "pending", "totalPrice": 15000 }` |
| 400 | `{ status: 400, message: 'required_productId', data: null }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 404 | `{ "status": 404, "message": "product_not_found", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

*(변경 없음 — 예시 금액만 상품 시드에 맞게 조정)*

---

### 8. 주문내역

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/orders` | - | 필수<br>인증 필요 (로그인 사용자 기준) |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "data": [ { "orderId": 1, "status": "paid", "productName": "익산역 로컬푸드 선물세트" } ] }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

*(변경 없음 — 예시 상품명만 교체)*

---

### 9. 주문 상세보기

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/orders/:id` | - | 필수<br>id: Number (params) |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "orderId": 1, "product": {...}, "message": "익산 여행 잘 다녀와!", "status": "paid" }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 404 | `{ "status": 404, "message": "order_not_found", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

*(변경 없음 — 예시 메시지만 교체)*

---

## 결제

### 10. 결제 완료 처리 (MOCK)

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/orders/:id/complete` | - (mock이므로 별도 파라미터 없어도 무방) | 필수<br>id: Number (params)<br>실제 PG 연동 없이 결제완료 처리, gift(기프트콘) 자동 생성 |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "orderId": 1, "status": "paid", "giftId": 5 }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 404 | `{ "status": 404, "message": "order_not_found", "data": null }` |
| 409 | `{ "status": 409, "message": "already_paid", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

*(변경 없음 — 결제 완료 시 생성되는 gift가 "매장 교환용 기프트콘"을 의미하도록 설명만 보강)*

---

## 선물함 (기프트콘함)

### 11. 받은 선물 조회
**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/gifts?status=unused` | - | 필수<br>status: String (`unused`/`used`, query)<br>인증 필요 (owner 기준) |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "data": [ { "giftId": 5, "status": "unused", "productName": "[익산역 로컬푸드마켓] 로컬푸드 선물세트" } ] }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

▶ **변경 요약**: `productName` 값에 매장명 포함. **필드 추가 없음.**

---

### 12. 선물 바코드 상세 조회
**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/gifts/:id` | - | 필수<br>id: Number (params)<br>인증 필요 (owner 기준) |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "giftId": 5, "barcode": "1234567890", "status": "unused", "productName": "[익산역 로컬푸드마켓] 로컬푸드 선물세트 (전북 익산시 익산대로 1 · 발급일로부터 3개월 유효)" }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 404 | `{ "status": 404, "message": "gift_not_found", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

▶ **변경 요약**: 매장 정보·유효기간을 `productName` 값 안에 텍스트로 포함. 원본 필드(giftId, barcode, status, productName) 그대로 4개 유지.


---

## 바코드

### 13. 바코드 사용

**① 요청 정보**

| Request method | url | body | 설명 |
|---|---|---|---|
| PATCH | `/api/gifts/:id/use` | - | 필수<br>id: Number (params)<br>오프라인 제휴 매장에서 바코드 제시 후 매장 직원이 사용 처리 (선물 사용과 동일 엔드포인트) |

**② 응답 예시**

| status code | 내용 |
|---|---|
| 200 (성공) | `{ "giftId": 5, "status": "used", "usedAt": "2024-03-26T09:59:50.000Z" }` |
| 401 | `{ "status": 401, "message": "unauthorized", "data": null }` |
| 404 | `{ "status": 404, "message": "gift_not_found", "data": null }` |
| 409 | `{ "status": 409, "message": "already_used", "data": null }` |
| 500 | `{ "status": 500, "message": "internal_server_error", "data": null }` |

▶ **변경 요약**
- 설명 문구를 "오프라인 제휴 매장 제시 시 사용"으로 명확화 (엔드포인트·응답 구조는 원본 그대로)

---