# 📚 직무별 작업 프로세스 문서

> **목적**
>
> 해당 직무를 맡게 될 팀원이 이전 작업자의 경험을 참고하여 빠르게 작업을 진행할 수 있도록 작성하는 문서입니다.
>
> 실제 작업 과정, 발생했던 문제, 해결 방법, 팁 등을 자유롭게 기록합니다.

---

# 기본 정보

- **작성자** : (본인 이름 기입)
- **작성일** : 2026-07-09
- **직무** : BE (Backend)
- **관련 브랜치** : `feature/be-db-connect`, `fix/api-connect`, `fix/field`, `fix/api_template`, `feature/deploy-pm2`
- **관련 PR** : #112 (DB 연동), #118 (pm2 설정), #122 (API 규격 수정), #126 (필드명 통일), #131 (API 연결 문제 해결)
- **관련 이슈** : -

---

# 작업 목적

> M1 마일스톤의 BE 파트를 담당하여, 프론트엔드에서 상품 목록을 표시할 수 있도록 백엔드 API 서버를 구축하고 DB와 연동하는 것

- Express 기반 서버(`app.js`) 초기 세팅 및 `public/` 정적 파일 서빙
- 헬스체크 API(`GET /api/health`) 구현
- 상품 목록 조회 API(`GET /api/products`)를 실제 DB 연동으로 구현
- FE와의 API 응답 형식(필드명, 규격) 합의 및 수정
- 배포 환경을 위한 pm2 설정 파일(`ecosystem.config.js`) 작성

---

# 작업 전 준비사항

> 작업을 시작하기 전에 필요한 환경 또는 선행 작업

- [x] Node.js 및 npm 설치 확인
- [x] 프로젝트 클론 후 `npm install`로 의존성 설치 (`express`, `mysql2`, `dotenv`)
- [x] `.env.example`을 복사하여 `.env` 파일 생성 후 DB 접속 정보 입력 (`DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`)
- [x] EC2 내부 MySQL 서버가 구동 중인지, `backend` 계정에 `GRANT` 권한이 부여되어 있는지 확인

---

# 작업 프로세스

## 1. Express 서버 초기 세팅 및 정적 파일 서빙

### 작업 내용

- `app.js`에서 Express 앱을 생성하고, `public/` 폴더를 정적 파일로 서빙하도록 설정
- 서버 상태 확인용 `GET /api/health` 엔드포인트 추가

### 진행 방법

1. `express` 패키지를 `require`하고 앱 인스턴스 생성
2. `express.json()` 미들웨어로 JSON 요청 본문 파싱 설정
3. `express.static(path.join(__dirname, 'public'))`으로 FE 정적 파일 서빙
4. `GET /api/health` 라우트에서 `{ status: 'ok' }` 응답 반환
5. `app.listen(3000)`으로 3000번 포트 서버 실행

### 결과

- `http://localhost:3000`에서 프론트엔드 페이지(`index.html`) 정상 로드
- `http://localhost:3000/api/health` 호출 시 `{ status: 'ok' }` 정상 응답

### 관련 코드

```javascript
// app.js (핵심 부분)
app.use(express.json());
app.use(express.static(path.join(__dirname, 'public')));

app.get('/api/health', (req, res) => {
  res.status(200).json({ status: 'ok' });
});

app.use('/api/products', productsRouter);
app.listen(3000);
```

---

## 2. DB 커넥션 풀 구성 및 상품 목록 API DB 연동

### 작업 내용

- `db.js`에서 `mysql2/promise`의 `createPool`을 사용해 DB 커넥션 풀 구성
- `routes/products.js`의 더미 데이터(`dummyProducts`)를 제거하고 실제 DB 조회(`SELECT * FROM products`)로 교체
- `db-test.js`로 DB 접속 테스트 스크립트 작성

### 진행 방법

1. `db.js` 생성: `.env`에서 `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`을 읽어 커넥션 풀 생성
2. `routes/products.js`에서 `pool.query('SELECT * FROM products')`로 실제 DB 조회
3. 조회 결과를 `map()`으로 가공하여 FE가 기대하는 필드(`id`, `name`, `brand`, `price`, `thumbnailUrl`)로 변환
4. 성공 시 `200` 응답, 실패 시 `catch`에서 `console.error` 로그 출력 + `500` 에러 응답
5. `db-test.js`로 DB 접속, `SHOW TABLES`, `products` 테이블 데이터 조회 테스트

### 결과

- DB 접속 및 쿼리 정상 동작 확인 (`db-test.js` 테스트 통과)
- `GET /api/products` 호출 시 DB에서 조회된 상품 목록이 JSON 배열로 반환

### 관련 코드

```javascript
// db.js
require('dotenv').config();
const mysql = require('mysql2/promise');

const pool = mysql.createPool({
  host: process.env.DB_HOST,
  port: process.env.DB_PORT,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  waitForConnections: true,
  connectionLimit: 10
});

module.exports = pool;
```

```javascript
// routes/products.js (핵심 부분)
router.get('/', async (req, res) => {
  try {
    const [rows] = await pool.query('SELECT * FROM products');
    const products = rows.map(row => ({
      id: row.id,
      name: row.name,
      brand: row.brand,
      price: row.price,
      thumbnailUrl: row.thumbnail_url || row.thumbnailUrl
    }));
    res.status(200).json({
      status: 200,
      code: "PRODUCT_LIST_SUCCESS",
      message: null,
      data: products
    });
  } catch (error) {
    console.error('Database query error (GET /api/products):', error);
    res.status(500).json({ status: 500, code: "INTERNAL_SERVER_ERROR", message: null, data: null });
  }
});
```

---

## 3. API 응답 규격 통일 및 FE-BE 필드명 매칭

### 작업 내용

- FE와 BE 간 API 응답 필드명(camelCase vs snake_case)이 일치하지 않아 프론트에서 데이터를 표시하지 못하는 문제 해결
- API 응답 규격을 명세서 기준(`status`, `code`, `message`, `data`)으로 통일

### 진행 방법

1. FE에서 기대하는 필드명 확인 (예: `thumbnailUrl`)
2. DB 컬럼명(`thumbnail_url`)과 FE 필드명(`thumbnailUrl`)이 다르므로 BE에서 `row.thumbnail_url || row.thumbnailUrl`로 매핑 처리
3. API 성공 응답을 `{ status: 200, code: "PRODUCT_LIST_SUCCESS", message: null, data: [...] }` 형태로 통일
4. 에러 응답도 동일한 규격으로 `{ status: 500, code: "INTERNAL_SERVER_ERROR", message: null, data: null }` 반환

### 결과

- FE에서 `fetch('/api/products')` 호출 후 상품 목록이 정상적으로 화면에 표시됨
- 관련 PR: #122 (API 규격 수정), #126 (필드명 통일), #131 (API 연결 문제 해결)

---

## 4. 배포용 pm2 설정 파일 작성

### 작업 내용

- EC2 배포 시 SSH 세션이 끊겨도 서버가 유지되고, 크래시 시 자동 재시작되도록 pm2 설정 파일 작성

### 진행 방법

1. `ecosystem.config.js` 파일 생성
2. 프로세스명을 `wku-2026-2-kakao-shop`으로 지정
3. `NODE_ENV: 'production'` 환경변수 설정
4. 사용법: EC2에서 `pm2 start ecosystem.config.js`로 실행

### 결과

- `ecosystem.config.js` 작성 완료, 관련 PR: #118

### 관련 코드

```javascript
// ecosystem.config.js
module.exports = {
  apps: [
    {
      name: 'wku-2026-2-kakao-shop',
      script: './app.js',
      env: {
        NODE_ENV: 'production'
      }
    }
  ]
};
```

---

# 작업 중 발생한 이슈

## 문제 1: `GET /api/products` 호출 시 500 Internal Server Error

- 브라우저에서 `http://localhost:3000/api/products` 호출 시 500 에러 발생
- 서버 콘솔에 `Database query error (GET /api/products): Error: Table 'gift.products' doesn't exist` 에러 출력

### 원인

- `db/schema.sql`과 `db/seed.sql`이 비어 있는 상태로, DB에 `products` 테이블이 생성되지 않았음
- DB 담당자가 EC2 내부 MySQL에 스키마와 시드 데이터를 아직 적용하지 않은 상태

### 해결 방법

- DB 담당자에게 `schema.sql`에 `products` 테이블 생성 쿼리, `seed.sql`에 초기 데이터 삽입 쿼리 작성 및 적용 요청
- BE 코드 자체에는 문제 없음 확인 (테이블 생성 후 정상 동작)

---

## 문제 2: FE에서 상품 데이터가 화면에 표시되지 않음

- API는 200으로 응답하지만 프론트에서 상품 카드가 렌더링되지 않음

### 원인

- BE 응답의 필드명(`thumbnail_url`)과 FE에서 기대하는 필드명(`thumbnailUrl`)이 불일치
- API 응답 구조가 FE에서 파싱하는 규격과 달랐음

### 해결 방법

- `routes/products.js`에서 `row.thumbnail_url || row.thumbnailUrl`로 매핑하여 FE 기대 필드명에 맞춤
- API 응답 전체 구조를 `{ status, code, message, data }` 형태로 명세서 기준에 맞게 통일

---

## 문제 3: `fix/api-connect` 브랜치에서 `develop`으로 전환 실패

- `git checkout develop` 실행 시 `error: Your local changes to the following files would be overwritten by checkout` 에러

### 원인

- 현재 브랜치(`fix/api-connect`)에서 `routes/products.js`를 수정하고 커밋하지 않은 상태에서 브랜치 전환 시도

### 해결 방법

- 이미 머지 완료된 브랜치였으므로 `git checkout -f develop`로 강제 전환 후 `git pull origin develop`으로 최신화

---

# 시행착오

> 처음에는 이렇게 진행했지만 비효율적이었거나 실패했던 내용

- 처음에는 `routes/products.js`에 더미 데이터(하드코딩된 JSON 배열)를 넣어서 FE 연동을 먼저 확인했음. 이후 DB 연동으로 전환할 때 응답 규격(필드명, 구조)이 달라져서 FE와의 재조정이 필요했음 → **처음부터 FE와 API 응답 규격(필드명, 응답 구조)을 확실히 합의한 뒤 작업하는 것이 효율적**
- `db-test.js`에 DB 접속 정보를 하드코딩해서 테스트했다가, 나중에 `.env` 기반으로 전환함 → **처음부터 `.env`를 사용하는 것이 실수를 줄이고 보안에도 안전함**

---

# 작업하면서 알게 된 점

> 작업하면서 새롭게 알게 된 내용이나 참고할 사항

- `mysql2/promise`의 `createPool`은 커넥션을 미리 여러 개 만들어 놓고 재사용하므로, 매 요청마다 `createConnection`을 하는 것보다 성능이 좋음
- `pool.query()`의 반환값은 `[rows, fields]` 형태의 배열이므로 구조 분해 할당(`const [rows] = ...`)으로 받아야 함
- MySQL에서 테이블이 없으면 `ER_NO_SUCH_TABLE` 에러가 발생하고, 접속 실패 시 `ECONNREFUSED` 또는 `ER_ACCESS_DENIED_ERROR`가 발생함 → **에러 코드만 보고도 원인을 빠르게 특정할 수 있음**
- `express.static()`으로 `public/` 폴더를 서빙하면, FE와 BE가 같은 도메인/포트에서 동작하므로 CORS 문제가 발생하지 않음

---

# 작업 팁 (Tip)

> 다음 작업자가 보면 도움이 될 만한 내용

- 💡 **`npm run dev`** (`nodemon`)로 개발하면 코드 수정 시 서버가 자동으로 재시작되어 편리함
- 💡 DB 연동 후 500 에러가 발생하면 **서버 콘솔(터미널) 로그를 가장 먼저 확인**할 것 — `console.error`로 에러 원인이 이미 출력되어 있음
- 💡 `db-test.js`를 활용하면 서버를 띄우지 않고도 **DB 접속 및 테이블 존재 여부를 빠르게 확인**할 수 있음 (`node db-test.js`)
- 💡 FE와 새로운 API를 만들 때는 **응답 규격(필드명, 구조)을 먼저 문서화하고 합의**한 뒤 코딩에 들어가는 것이 재작업을 줄이는 핵심

---

# 주의사항

> 작업 시 반드시 확인해야 하는 사항

- ⚠️ **`.env` 파일은 절대 Git에 커밋하지 않을 것** — `.gitignore`에 포함되어 있으나, 실수로 `git add .env`를 하지 않도록 주의
- ⚠️ **DB 접속 정보가 EC2 내부 MySQL을 가리키고 있음** (`DB_HOST=13.53.42.188`) — 로컬에서 개발할 때 EC2 보안 그룹에서 본인 IP의 3306 포트 접근이 허용되어 있어야 DB 연결이 가능
- ⚠️ `products` 테이블이 DB에 존재하지 않으면 API가 500 에러를 반환함 — **DB 담당자가 `schema.sql`과 `seed.sql`을 반드시 먼저 적용해야 함**

---

# 참고 자료

- Git Wiki : -
- PR : #112 (DB 연동), #118 (pm2), #122 (API 규격), #126 (필드명), #131 (API 연결)
- Issue : -
- 공식 문서 : [Express.js](https://expressjs.com/), [mysql2](https://github.com/sidorares/node-mysql2), [pm2](https://pm2.keymetrics.io/docs/usage/quick-start/)
- 기타 : -

---

# 최종 결과

> 작업 완료 후 확인한 결과

- [x] 정상 동작 확인 — `GET /api/health` 및 `GET /api/products` 정상 응답 (DB 테이블 존재 시)
- [x] 테스트 완료 — `db-test.js`로 DB 접속 테스트 통과
- [x] 코드 리뷰 완료 — 관련 PR 모두 머지 완료
- [ ] 문서화 완료

---

# 다음 작업자에게

> 다음 담당자에게 전달하고 싶은 내용

- 현재 `routes/` 폴더에 `auth.js`, `gifts.js`, `orders.js` 파일이 생성되어 있지만 **내용은 비어 있는 상태**입니다. M2에서 로그인/회원가입, 선물하기, 주문 기능을 구현할 때 이 파일들에 라우터를 작성하면 됩니다.
- `middleware/auth.js`도 비어 있으며, 로그인/세션 기반 인증 미들웨어를 여기에 구현하면 됩니다.
- API를 새로 추가할 때는 `app.js`에서 `app.use('/api/경로', 라우터)`로 등록하는 패턴을 따라주세요.
- **DB에 `products` 테이블과 시드 데이터가 반드시 적용된 상태에서 작업을 시작**해야 합니다. `schema.sql`과 `seed.sql`이 현재 비어 있으므로 DB 담당자와 협의가 필요합니다.
