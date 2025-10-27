- [API 인증 방법 가이드](https://ffaarlnc.gensparkspace.com/)

## 목차
1. [API 키 인증](#api-키-인증)
2. [OAuth 2.0](#oauth-20)
3. [JWT (JSON Web Token)](#jwt-json-web-token)
4. [Basic Authentication](#basic-authentication)
5. [Bearer Token](#bearer-token)
6. [API 서명 (HMAC)](#api-서명-hmac)

---

## API 키 인증

가장 간단한 인증 방법으로, 고유한 API 키를 요청에 포함시킵니다.

### 사용 방법

**헤더에 포함:**
```http
GET /api/data HTTP/1.1
Host: api.example.com
X-API-Key: your_api_key_here
```

**쿼리 파라미터로 전달:**
```http
GET /api/data?api_key=your_api_key_here HTTP/1.1
Host: api.example.com
```

### 장점
- 구현이 간단함
- 서버 측 상태 관리 불필요

### 단점
- 키가 노출되면 보안 위험
- 세밀한 권한 제어 어려움

---

## OAuth 2.0

제3자 애플리케이션이 사용자 대신 리소스에 접근할 수 있도록 권한을 부여하는 표준 프로토콜입니다.

### 주요 플로우

**1. Authorization Code Flow (가장 안전)**
```
1. 클라이언트 → 인증 서버: 인증 요청
2. 사용자 로그인 및 권한 승인
3. 인증 서버 → 클라이언트: Authorization Code
4. 클라이언트 → 인증 서버: Code + Client Secret
5. 인증 서버 → 클라이언트: Access Token
```

**2. Client Credentials Flow (서버 간 통신)**
```http
POST /oauth/token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&client_id=your_client_id
&client_secret=your_client_secret
```

### Access Token 사용
```http
GET /api/resource HTTP/1.1
Host: api.example.com
Authorization: Bearer access_token_here
```

### 장점
- 안전한 권한 위임
- 토큰 만료 및 갱신 지원
- 세밀한 스코프 제어

### 단점
- 구현 복잡도 높음
- 여러 단계 필요

---

## JWT (JSON Web Token)

사용자 정보를 JSON 형태로 안전하게 전송하는 토큰 기반 인증 방식입니다.

### JWT 구조
```
header.payload.signature
```

**예시:**
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

### 사용 방법

**로그인 요청:**
```http
POST /api/login HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
  "username": "user@example.com",
  "password": "password123"
}
```

**응답 (JWT 발급):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 3600
}
```

**인증된 요청:**
```http
GET /api/protected HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### 장점
- 상태 비저장 (Stateless)
- 토큰 자체에 정보 포함
- 서버 확장성 우수

### 단점
- 토큰 크기가 큼
- 토큰 무효화가 어려움

---

## Basic Authentication

사용자명과 비밀번호를 Base64로 인코딩하여 전송하는 방식입니다.

### 사용 방법

**인코딩:**
```
username:password → Base64 → dXNlcm5hbWU6cGFzc3dvcmQ=
```

**요청:**
```http
GET /api/data HTTP/1.1
Host: api.example.com
Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=
```

### 장점
- 구현 매우 간단
- HTTP 표준 지원

### 단점
- HTTPS 필수 (평문 노출 위험)
- 매 요청마다 인증 정보 전송
- 보안성 낮음

---

## Bearer Token

토큰을 전달자(Bearer)가 소유한 것으로 간주하는 인증 방식입니다.

### 사용 방법

```http
GET /api/resource HTTP/1.1
Host: api.example.com
Authorization: Bearer your_token_here
```

### 특징
- OAuth 2.0과 JWT에서 주로 사용
- 토큰 자체가 인증 수단
- 간단하고 표준화된 방식

---

## API 서명 (HMAC)

요청 데이터를 비밀 키로 서명하여 무결성과 인증을 보장하는 방식입니다.

### 서명 생성 과정

1. **요청 데이터 정규화**
```
METHOD + "\n" +
PATH + "\n" +
TIMESTAMP + "\n" +
BODY
```

2. **HMAC-SHA256 서명 생성**
```python
import hmac
import hashlib

message = "POST\n/api/data\n1635724800\n{\"key\":\"value\"}"
secret = "your_secret_key"
signature = hmac.new(
    secret.encode(),
    message.encode(),
    hashlib.sha256
).hexdigest()
```

3. **요청에 포함**
```http
POST /api/data HTTP/1.1
Host: api.example.com
X-API-Key: your_api_key
X-Timestamp: 1635724800
X-Signature: computed_signature_here
Content-Type: application/json

{"key":"value"}
```

### 장점
- 높은 보안성
- 재전송 공격 방지 (Timestamp 사용)
- 데이터 무결성 보장

### 단점
- 구현 복잡도 높음
- 서버와 클라이언트 시간 동기화 필요

---

## 인증 방법 비교

| 방법 | 보안성 | 구현 난이도 | 사용 사례 |
|------|--------|------------|----------|
| API 키 | 중 | 낮음 | 내부 API, 간단한 통합 |
| OAuth 2.0 | 높음 | 높음 | 제3자 앱 권한 위임 |
| JWT | 높음 | 중 | 모바일/웹 앱 인증 |
| Basic Auth | 낮음 | 매우 낮음 | 개발/테스트 환경 |
| Bearer Token | 중-높음 | 낮음 | 토큰 기반 인증 |
| HMAC 서명 | 매우 높음 | 높음 | 금융, 결제 API |

---

## 보안 권장사항

1. **HTTPS 사용 필수**: 모든 API 통신은 HTTPS로 암호화
2. **토큰 만료 설정**: Access Token에 적절한 만료 시간 설정
3. **Rate Limiting**: API 요청 횟수 제한으로 남용 방지
4. **키 로테이션**: 정기적으로 API 키 및 시크릿 변경
5. **최소 권한 원칙**: 필요한 최소한의 권한만 부여
6. **로깅 및 모니터링**: 비정상적인 API 사용 패턴 감지

---