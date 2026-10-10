# Auth API — contract v1 (draft)

All errors use the standard format in `docs/conventions.md`.

## POST /auth/register
Create an account. **Auth required:** no.

Request:
```json
{ "email": "jdoe@gmu.edu", "password": "at-least-10-chars", "fullName": "Jane Doe", "gradYear": 2027, "major": "Computer Science" }
```
- New accounts always get the `student` role. **The request cannot set roles.** Staff and admin roles are granted only by an admin.

Response `201`:
```json
{ "id": "7f3a...", "email": "jdoe@gmu.edu", "roles": ["student"] }
```
Errors: `400 VALIDATION_ERROR`, `409 CONFLICT` (email already registered)

## POST /auth/login
**Auth required:** no.

Request: `{ "email": "jdoe@gmu.edu", "password": "..." }`

Response `200`:
```json
{ "token": "eyJhbGciOi...", "expiresIn": 3600 }
```
Errors: `400 VALIDATION_ERROR`, `401 UNAUTHORIZED` (same message whether the email or the password is wrong), `403 ACCOUNT_SUSPENDED`. *Planned:* `429 RATE_LIMITED`, once the API gateway is built.

## POST /auth/logout — NOT AVAILABLE YET
**Auth required:** yes. Will invalidate the current token. *Planned for Sprint 2.*

Response `204` (no body). Errors: `401 UNAUTHORIZED`

## GET /auth/validate
Check a token. Called by the gateway (or by subsystems) on every protected request.
**Auth required:** yes — send `Authorization: Bearer <token>`.

Response `200`:
```json
{ "userId": "7f3a...", "roles": ["student"], "status": "active" }
```
Errors: `401 UNAUTHORIZED` (missing, expired, malformed, or logged-out token), `403 ACCOUNT_SUSPENDED`

> Once published, this response shape is **frozen**. New fields may be added; existing fields will not be renamed or removed.
