# JWT System Design - Discussion Notes

This project is a concept-focused discussion on designing authentication and authorization using JWT in distributed systems.

## 1) Authentication vs Authorization

- **Authentication**: "Who are you?" (identity verification, login)
- **Authorization**: "What are you allowed to do?" (roles, permissions)

## 2) Session-Based (Stateful) vs JWT (Stateless)

### Session-Based Authentication

- User logs in.
- Server validates credentials and creates a `session_id`.
- Session data is stored in backend storage (DB/Redis): user, roles, expiry.
- Client sends `session_id` in subsequent requests.

### JWT-Based Authentication

- Token is self-contained and signed.
- Backend can validate token without storing access-token state.
- Better horizontal scalability for microservices.

## 3) JWT Structure

A JWT has 3 Base64URL-encoded parts:

`HEADER.PAYLOAD.SIGNATURE`

- **Header**: algorithm (`alg`), token type (`typ`)
- **Payload**: claims like `sub` (user id), `roles`, `exp`, `iss`, `aud`
- **Signature**: cryptographic signature over `base64url(header) + "." + base64url(payload)`

Important:

- Header and payload are **encoded**, not encrypted.
- Do not put sensitive secrets in payload.
- JWT provides integrity/tamper detection, not confidentiality.

## 4) HS256 vs RS256

### HS256 (symmetric)

- Same secret key is used to sign and verify.
- All services verifying tokens must share the secret.
- Operationally simpler, but key sharing across services increases exposure risk.

### RS256 (asymmetric)

- Auth service signs with private key.
- Other services verify using public key.
- Better key isolation for microservice architecture.
- Common with JWKS-based key distribution.

## 5) Access Token and Refresh Token

### Access Token

- Short-lived (for example: 15-30 minutes).
- Sent with API requests: `Authorization: Bearer <token>`.
- Usually not stored server-side (stateless validation).

### Refresh Token

- Long-lived (days to months).
- Used to obtain new access tokens.
- Should be stored securely (web: HttpOnly Secure cookie).
- Refresh token rotation is recommended:
  - Issue new refresh token on refresh.
  - Invalidate previous refresh token.

## 6) Typical Auth Flow

1. User logs in with credentials.
2. Auth service returns:
   - Access token
   - Refresh token (usually cookie)
3. Client calls protected APIs using access token.
4. On access token expiry, client calls refresh endpoint.
5. Server validates refresh token and issues new token pair.
6. On logout, refresh token is invalidated server-side.

## 7) Microservice Verification Model

- **Auth Service**:
  - Owns private key.
  - Issues access and refresh tokens.
- **API Gateway / Microservices**:
  - Verify access token signature.
  - Validate claims: `exp`, `iss`, `aud`, roles/scopes.
  - Fetch public keys via JWKS periodically (for RS256 setup).

## 8) Client Storage Recommendations

### Web

- Prefer HttpOnly + Secure + SameSite cookies.
- Protect against CSRF (SameSite, CSRF tokens as needed).
- Avoid storing tokens in localStorage if possible.

### Mobile

- Store tokens in OS-secure storage:
  - iOS Keychain
  - Android Keystore

## 9) API Contract Examples

### 1. Login

`POST /auth/login`

Request body:

```json
{
  "email": "user@example.com",
  "password": "password"
}
```

Response:

- `Set-Cookie: refresh_token=...; HttpOnly; Secure; SameSite=Strict`
- Body:

```json
{
  "access_token": "<jwt>",
  "expires_at": "2026-04-17T12:00:00Z"
}
```

### 2. Protected API

`GET /api/profile`

Header:

`Authorization: Bearer <access_token>`

Server verifies signature + claims (`exp`, `iss`, `aud`, roles/scopes).

### 3. Refresh

`POST /auth/refresh`

- Reads refresh token from cookie.
- Returns new access token.
- Optionally rotates refresh token.

### 4. Logout

`POST /auth/logout`

- Invalidates refresh token in DB/cache.
- Clears auth cookies.

## 10) Storage Strategy on Backend

### Access Token Storage

- Common practice: do **not** store access tokens server-side.
- Server validates signature and claims on each request.

### Refresh Token Storage

Recommended approach: store refresh token state (or hash) in DB/cache for revocation and rotation.

Example fields:

- `user_id`
- `refresh_token_hash`
- `device_id`
- `user_agent`
- `ip_address`
- `expires_at`
- `revoked_at`

## 11) Security Notes

- Enforce HTTPS everywhere (protect in transit).
- Validate token expiry and issuer/audience on every request.
- Keep access tokens short-lived.
- Rotate signing keys and support key rollover.
- Bind refresh tokens to device/session metadata where practical.
- Consider role/permission revalidation from DB/cache for sensitive operations.

## 12) Important Clarifications

- JWT payload can be decoded by anyone holding the token.
- Signature proves token integrity, not secrecy.
- If immediate revocation is required, rely on refresh-token invalidation and short access-token TTL (or maintain token denylist strategy).

---

This repository currently contains conceptual guidance only (no runnable implementation yet).
