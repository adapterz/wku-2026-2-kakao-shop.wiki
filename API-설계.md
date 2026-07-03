## 1. 인증

### 1-1. 회원가입

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| POST | `/api/auth/signup` | `email: String, password: String, nickname: String` | 필수: email, password, nickname |

| Response status | data |
| --- | --- |
| 201 | `{ "status":201, "code":"SIGNUP_SUCCESS", "message":null, "data":{ "userId":1, "email":"test@test.kr", "nickname":"테스트777", "createdAt":"2026-07-03T09:59:50.000Z" } }` |
| 400 | `{ "status":400, "code":"REQUIRED_EMAIL", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"REQUIRED_PASSWORD", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"REQUIRED_NICKNAME", "message":null, "data":null }` |
| 409 | `{ "status":409, "code":"EMAIL_ALREADY_EXISTS", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

### 1-2. 로그인

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| POST | `/api/auth/login` | `email: String, password: String` | 필수: email, password |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"LOGIN_SUCCESS", "message":null, "data":{ "userId":1, "email":"test@test.kr", "nickname":"테스트777" } }` |
| 400 | `{ "status":400, "code":"REQUIRED_EMAIL", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"REQUIRED_PASSWORD", "message":null, "data":null }` |
| 401 | `{ "status":401, "code":"INVALID_EMAIL_OR_PASSWORD", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

### 1-3. 로그아웃

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| POST | `/api/auth/logout` | - | 세션 종료, 인증 필요 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"LOGOUT_SUCCESS", "message":null, "data":null }` |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

### 1-4. 로그인 상태 확인

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/auth/me` | - | 세션 유효성 확인 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"SESSION_VALID", "message":null, "data":{ "userId":1, "email":"test@test.kr", "nickname":"테스트777" } }` |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

---

## 2. 상품

### 2-1. 상품 목록 조회

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/products` | - | 인증 불필요 |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"PRODUCT_LIST_SUCCESS", "message":null, "data":[ { "id":1, "name":"메쉬 핑크 쿠션 [각인+포장] 단독", "brand":"입생로랑", "price":23000, "thumbnailUrl":"https://.../p1.jpg" } ] }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

### 2-2. 상품 상세 조회

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/products/:id` | - | params: productId |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"PRODUCT_DETAIL_SUCCESS", "message":null, "data":{ "id":1, "name":"메쉬 핑크 쿠션 [각인+포장] 단독", "brand":"입생로랑", "price":23000, "thumbnailUrl":"https://.../p1.jpg", "description":"...", "usageInfo":"..." } }` |
| 404 | `{ "status":404, "code":"PRODUCT_NOT_FOUND", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

---

## 3. 주문

### 3-1. 주문 생성

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| POST | `/api/orders` | `productId: Number, quantity: Number, message: String` | 인증 필요, 필수: productId, quantity |

| Response status | data |
| --- | --- |
| 201 | `{ "status":201, "code":"ORDER_CREATE_SUCCESS", "message":null, "data":{ "orderId":101, "giftId":55 } }` |
| 400 | `{ "status":400, "code":"REQUIRED_PRODUCT_ID", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"REQUIRED_QUANTITY", "message":null, "data":null }` |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 404 | `{ "status":404, "code":"PRODUCT_NOT_FOUND", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

### 3-2. 주문 상세 조회

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/orders/:id` | - | 인증 필요, params: orderId |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"ORDER_DETAIL_SUCCESS", "message":null, "data":{ "orderId":101, "product":{ "id":1, "name":"메쉬 핑크 쿠션 [각인+포장] 단독", "brand":"입생로랑", "thumbnailUrl":"https://.../p1.jpg" }, "quantity":1, "totalPrice":23000, "message":"나는 내가 챙긴다! 소중한 나에게 주는 선물", "giftId":55, "createdAt":"2026-07-03T10:00:00Z" } }` |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 403 | `{ "status":403, "code":"FORBIDDEN_NOT_OWNER", "message":null, "data":null }` |
| 404 | `{ "status":404, "code":"ORDER_NOT_FOUND", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

---

## 4. 선물함 / 바코드

### 4-1. 받은 선물 조회

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/gifts?status=unused\|used` | - | 인증 필요, query: status |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"GIFT_LIST_SUCCESS", "message":null, "data":[ { "giftId":55, "productName":"메쉬 핑크 쿠션 [각인+포장] 단독", "thumbnailUrl":"https://.../p1.jpg", "status":"UNUSED", "createdAt":"2026-07-03T10:00:00Z" } ] }` |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

### 4-2. 선물 바코드 상세 조회

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/gifts/:id` | - | 인증 필요, params: giftId |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"GIFT_DETAIL_SUCCESS", "message":null, "data":{ "giftId":55, "productName":"메쉬 핑크 쿠션 [각인+포장] 단독", "thumbnailUrl":"https://.../p1.jpg", "barcode":"880123456789", "status":"UNUSED", "usedAt":null } }` |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 403 | `{ "status":403, "code":"FORBIDDEN_NOT_OWNER", "message":null, "data":null }` |
| 404 | `{ "status":404, "code":"GIFT_NOT_FOUND", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

### 4-3. 바코드 사용

| Request method | url | body | 설명 |
| --- | --- | --- | --- |
| PATCH | `/api/gifts/:id/use` | - | 인증 필요, params: giftId, UNUSED → USED |

| Response status | data |
| --- | --- |
| 200 | `{ "status":200, "code":"GIFT_USE_SUCCESS", "message":null, "data":{ "giftId":55, "status":"USED", "usedAt":"2026-07-03T11:00:00Z" } }` |
| 401 | `{ "status":401, "code":"UNAUTHORIZED", "message":null, "data":null }` |
| 403 | `{ "status":403, "code":"FORBIDDEN_NOT_OWNER", "message":null, "data":null }` |
| 404 | `{ "status":404, "code":"GIFT_NOT_FOUND", "message":null, "data":null }` |
| 409 | `{ "status":409, "code":"GIFT_ALREADY_USED", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |