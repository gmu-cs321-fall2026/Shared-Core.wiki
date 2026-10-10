  > **Status: PLANNED (Sprint 2).** Not available yet; the shape may still change.

# Users API — contract v1 (draft)

All errors use the standard format in `docs/conventions.md`. All endpoints require `Authorization: Bearer <token>`.

## GET /users/{id}
Get one user's profile.

Response `200`:
```json
{
  "id": "7f3a...",
  "email": "jdoe@gmu.edu",
  "roles": ["student"],
  "fullName": "Jane Doe",
  "gradYear": 2027,
  "major": "Computer Science",
  "employer": null,
  "jobTitle": null,
  "extensions": { "tracker": { "target_roles": ["software intern"] } }
}
```
Errors: `400 VALIDATION_ERROR` (id is not a UUID), `401 UNAUTHORIZED`, `404 NOT_FOUND`

## PUT /users/{id}
Update your own profile. Send only the fields you want to change.

Request:
```json
{ "major": "Information Technology", "gradYear": 2028 }
```
Editable: `fullName`, `gradYear`, `major`, `employer`, `jobTitle`, and your team's own section of `extensions`.
**Not editable here:** `roles`, `status`, `email`, password (admin endpoints handle roles and status).

Response `200`: the updated profile (same shape as GET).
Errors: `400 VALIDATION_ERROR`, `401 UNAUTHORIZED`, `403 FORBIDDEN` (editing someone else's profile), `404 NOT_FOUND`

## GET /users/search
Find users by filters. Paginated.

| Parameter | Example | Notes |
|---|---|---|
| `role` | `mentor` | One of the four roles |
| `major` | `Computer Science` | Exact match |
| `gradYear` | `2027` | |
| `industry` | `finance` | Matches `extensions.mentor_matching.industries` |
| `q` | `sam` | Name contains (case-insensitive) |
| `page`, `pageSize` | `1`, `20` | See pagination convention |

Only `active` users are returned.

Response `200`:
```json
{
  "data": [ { "id": "...", "fullName": "Sam Lee", "roles": ["mentor"], "employer": "Capital One", "jobTitle": "Senior Analyst" } ],
  "page": 1,
  "pageSize": 20,
  "total": 1
}
```
Errors: `400 VALIDATION_ERROR`, `401 UNAUTHORIZED`
