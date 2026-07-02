## 설계 목적

원본 M2 ERD의 테이블 구조·컬럼·관계·DDL은 전혀 변경하지 않고, `products`·`orders`·`gifts` 테이블에 들어갈 **샘플 데이터(시드 값)** 만 익산 상권 버전으로 확정함.

---

# 테이블 구성

*(원본과 동일 — 변경 없음)*

- users
- products
- orders
- gifts

---

# MySQL DDL

*(원본과 100% 동일 — 컬럼 추가/삭제/타입 변경 없음)*

## users

```sql
CREATE TABLE users (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(100) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    nickname VARCHAR(50) NOT NULL,
    refresh_token VARCHAR(255) NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at DATETIME NULL
);
```

## products

```sql
CREATE TABLE products (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    price INT NOT NULL,
    image_url VARCHAR(255),
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

## orders

```sql
CREATE TABLE orders (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    receiver_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    quantity INT DEFAULT 1,
    message TEXT,
    total_price INT NOT NULL,
    status ENUM (
        'PENDING',
        'PAID',
        'CANCELLED'
    ) DEFAULT 'PENDING',
    paid_at DATETIME NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id)
        REFERENCES users(id),
    FOREIGN KEY (receiver_id)
        REFERENCES users(id),
    FOREIGN KEY (product_id)
        REFERENCES products(id)
);
```

## gifts

```sql
CREATE TABLE gifts (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    order_id BIGINT NOT NULL UNIQUE,
    receiver_id BIGINT NOT NULL,
    barcode VARCHAR(100) NOT NULL UNIQUE,
    status ENUM (
        'UNUSED',
        'USED'
    ) DEFAULT 'UNUSED',
    used_at DATETIME NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (order_id)
        REFERENCES orders(id),
    FOREIGN KEY (receiver_id)
        REFERENCES users(id)
);
```

---

# 테이블 관계

*(원본과 동일 — 변경 없음)*

```
users
 ├──────────────┐
 │              │
 │1:N           │1:N
 │              │
orders        gifts
 │
 │N:1
 │
products

orders
 │
 │1:1
 │
gifts
```

- User 1 : N Order
- Product 1 : N Order
- Order 1 : 1 Gift
- User 1 : N Gift (수신자 기준)

---

# 샘플 데이터 (익산 상권 버전)

> 컬럼은 원본 DDL과 동일. `name`/`description` 값 안에만 매장명·위치·유효기간을 텍스트로 반영.

## products 샘플

| id | name | description | price | image_url |
|---|---|---|---|---|
| 1 | [익산역 로컬푸드마켓] 로컬푸드 선물세트 | 익산역 도보 5분, 전북 익산시 익산대로 1. 발급일로부터 3개월간 유효합니다. | 15000 | url |
| 2 | [중앙시장 떡갈비거리] 떡갈비 상품권 | 익산 중앙시장 내 떡갈비거리 제휴 매장 전용. 발급일로부터 3개월간 유효합니다. | 20000 | url |
| 3 | [익산 원도심 카페거리] 커피 교환권 | 익산역 인근 원도심 카페거리 제휴 매장에서 사용 가능. 발급일로부터 6개월간 유효합니다. | 8000 | url |

## orders 샘플

| id | user_id | receiver_id | product_id | quantity | message | total_price | status |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 2 | 1 | 1 | 익산 여행 잘 다녀와! | 15000 | PAID |

## gifts 샘플

| id | order_id | receiver_id | barcode | status |
|---|---|---|---|---|
| 1 | 1 | 2 | 1234567890 | UNUSED |

*(gifts 테이블 자체에는 상품 정보가 없고 `orders.product_id`를 통해 `products.name`을 참조하는 구조이므로, 화면에 노출되는 매장명·유효기간은 API 조회 시 join된 `products.name`/`description` 값을 그대로 사용하면 됨 — 테이블 구조 변경 불필요)*

---

# API ↔ 테이블 매핑

*(원본과 동일 — 변경 없음)*

| API | 사용 테이블 |
|------|------------|
| 회원가입 | users |
| 로그인 | users |
| 로그인 상태 확인 | users |
| 상품 목록 조회 | products |
| 상품 상세 조회 | products |
| 주문 생성 | orders |
| 주문 취소 | orders |
| 주문 조회 | orders |
| 결제(Mock) | orders → gifts 생성 |
| 선물함 조회 | gifts |
| 바코드 조회 | gifts |
| 바코드 사용 | gifts |

---
