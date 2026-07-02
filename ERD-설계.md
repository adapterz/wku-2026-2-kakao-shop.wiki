# ERD 설계 초안 (M2 기준)

## 설계 목적

현재 API 명세서를 기준으로 M2(핵심 선물 플로우 완성)까지 필요한 데이터만 관리하는 것을 목표로 함.

M2 핵심 플로우는 아래와 같음.

```
회원가입
    ↓
로그인
    ↓
상품 조회
    ↓
주문 생성
    ↓
결제(Mock)
    ↓
선물 생성
    ↓
선물함 조회
    ↓
바코드 사용
```

API 구현에 필요한 최소한의 테이블만 구성하며, M2 범위 밖의 엔티티는 제외함.

---

# 테이블 구성

현재 API 기준으로 필요한 테이블은 다음과 같음.

- users
- products
- orders
- gifts

※ Session, Payment 등은 M2 범위에서는 별도 테이블 생성하지 않음.

---

# 테이블 설명

## users

회원 정보 저장 테이블임.

사용 API

- 회원가입
- 로그인
- 로그인 상태 확인
- 로그아웃

---

## products

상품 정보 저장 테이블임.

사용 API

- 상품 목록 조회
- 상품 상세 조회

---

## orders

주문 정보 저장 테이블임.

관리 항목

- 주문자
- 받는 사람
- 상품
- 수량
- 메시지
- 주문 상태
- 결제 완료 시간

결제(Mock)는 별도 Payment 테이블 없이 orders.status 값으로 관리함.

상태값

- PENDING
- PAID
- CANCELLED

---

## gifts

결제 완료 후 생성되는 선물 정보 저장 테이블임.

관리 항목

- 주문 정보
- 받는 사람
- 바코드
- 사용 여부
- 사용 시간

---

# 테이블 관계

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

관계 요약

- User 1 : N Order
- Product 1 : N Order
- Order 1 : 1 Gift
- User 1 : N Gift (수신자 기준)

---

# MySQL DDL 초안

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

---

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

---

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

---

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

# API ↔ 테이블 매핑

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

# 논의 필요 사항

## 1. receiver 저장 위치

현재는 orders와 gifts 모두 receiver_id를 갖도록 설계함.

논의 필요

- orders에서만 관리할지(정규화)
- gifts에도 별도로 저장할지(반정규화)

---

## 2. Gift 생성 시점 [결정완료]

- 결론: 결제 성공 직후 `gifts` 테이블에 데이터 `INSERT` 처리함.
- 흐름: 주문 생성 -> 결제 성공 -> `gifts` 생성
- 사유 및 예외 처리:
  - 결제 완료 건만 데이터를 생성하여 불필요한 더미 데이터 누적을 방지함.
  - 결제 성공 후 서버 에러로 인한 `gifts` 생성 실패(데이터 불일치) 방어 로직은 실제 PG 연동이 없는 본 프로젝트 특성상 생략함.


---

