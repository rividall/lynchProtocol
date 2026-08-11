# API Reference

**Base URL (local):** `http://localhost:{{BACKEND_PORT}}/api/v1`
**Base URL (production):** `https://{{SUBDOMAIN}}.buenalynch.com/api/v1`

**Interactive Documentation:** When running the backend, visit [http://localhost:{{BACKEND_PORT}}/docs](http://localhost:{{BACKEND_PORT}}/docs) for Swagger UI with live API testing.

---

## Overview

{{PROJECT_NAME}} API has two surfaces:

- **User API** — all routes under `/api/v1/`. Requires JWT Bearer token. Used by the frontend.
- **Admin API** — all routes under `/admin/`. Requires `X-Admin-Key` header. Used by `_adminPanel`.

**Current Status:** {{ENDPOINT_COUNT}} endpoints across {{DOMAIN_COUNT}} domains

**Authentication:** Most endpoints require authentication via `Authorization: Bearer <token>` header. Public endpoints are marked with a globe icon.

**Deployment:** This API runs as a Docker container on `{{MACHINE_NAME}}`, exposed via Cloudflare Tunnel at `{{SUBDOMAIN}}.buenalynch.com`. See [SERVER-INFRASTRUCTURE.md](SERVER-INFRASTRUCTURE.md) for the full traffic flow.

---

## Table of Contents

<!--
  List your API domains here. Examples:
  1. [Health](#health) - Health check
  2. [Auth](#auth-apiv1auth) - Authentication & account management
  3. [Users](#users-apiv1users) - User profiles & management
  4. [Admin — Users](#admin--users) - Admin user management
  5. [Admin — Workspaces](#admin--workspaces) - Admin workspace management
-->

---

<!--
  For each domain, use this format:

  ## Domain Name (`/api/v1/domain`)

  Brief description.

  | Method | Endpoint | Description | Auth |
  |--------|----------|-------------|------|
  | `GET`  | `/endpoint` | What it does | Public / Required / Admin |
  | `POST` | `/endpoint` | What it does | Required |

  **Example:**
  ```bash
  POST /api/v1/auth/login
  Content-Type: application/json

  {
    "email": "user@example.com",
    "password": "password"
  }

  # Response:
  {
    "access_token": "eyJ...",
    "token_type": "bearer"
  }
  ```
-->

## Health

System health check.

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| `GET`  | `/health` | Health check endpoint | Public |

**Response:**
```json
{
  "status": "healthy",
  "version": "0.1.0"
}
```

---

## Authentication

<!--
  Document your auth flow here. Example:

  ### JWT Tokens
  - **Access Token:** Short-lived (30 minutes), used for API requests
  - **Refresh Token:** Long-lived (7 days), used to obtain new access tokens

  **Headers:**
  ```
  Authorization: Bearer <access_token>
  ```
-->

---

## Error Responses

All error responses follow this format:

```json
{
  "detail": "Error message here"
}
```

**Common Status Codes:**
- `200 OK` - Success
- `201 Created` - Resource created
- `400 Bad Request` - Invalid input
- `401 Unauthorized` - Missing or invalid token
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Resource not found
- `422 Unprocessable Entity` - Validation error
- `500 Internal Server Error` - Server error

---

## Pagination

<!--
  Document your pagination pattern. Example:

  List endpoints support pagination:

  **Query Parameters:**
  - `?skip=0` - Number of records to skip (default: 0)
  - `?limit=100` - Number of records to return (default: 100, max: 1000)

  **Response:**
  ```json
  {
    "items": [...],
    "total": 150,
    "skip": 0,
    "limit": 100
  }
  ```
-->

---

## Future Endpoints (Planned)

See [PROGRESS.md](PROGRESS.md) for upcoming API features by phase.

---

## Database Schema

<!--
  Document all tables here. Keep this in sync with the SQLAlchemy models.
  This is the primary reference for _adminPanel when building connectors — do not skip it.

  Standard tables every app must have (required for admin panel integration):

  ### `workspaces`
  | Column | Type | Notes |
  |--------|------|-------|
  | `id` | integer PK | auto-increment |
  | `name` | varchar(100) | display name |
  | `created_at` | timestamptz | auto-set |

  ### `users`
  | Column | Type | Notes |
  |--------|------|-------|
  | `id` | integer PK | auto-increment |
  | `email` | varchar(255) unique | login credential |
  | `username` | varchar(100) | display name |
  | `hashed_password` | varchar(255) | bcrypt — never exposed by API |
  | `workspace_id` | integer FK → workspaces.id | active workspace, nullable |
  | `created_at` | timestamptz | auto-set |

  ### `user_workspaces` (junction)
  | Column | Type | Notes |
  |--------|------|-------|
  | `user_id` | integer FK → users.id | composite PK, CASCADE on delete |
  | `workspace_id` | integer FK → workspaces.id | composite PK, CASCADE on delete |

  Then document all app-specific tables below in the same format.
-->

---

## Admin — Users

All admin endpoints are under `/admin/` (no `/api/v1/` prefix) and require:
```
X-Admin-Key: <ADMIN_API_KEY from .env>
```

Generate a key: `openssl rand -hex 32`. Add to `.env` as `ADMIN_API_KEY=...`, then rebuild. Set the same value in `_adminPanel`'s `.env`.

| Method   | Endpoint | Description |
|----------|----------|-------------|
| `GET`    | `/admin/users` | List all users with workspace memberships |
| `POST`   | `/admin/users` | Create user |
| `DELETE` | `/admin/users/:id` | Delete user and their content |

**Create user body:**
```json
{
  "email": "user@example.com",
  "username": "Alice",
  "password": "plaintext_password",
  "workspace_id": 1
}
```
`workspace_id` is optional — omit to auto-create a personal workspace. Password is bcrypt-hashed server-side.

**List users response:**
```json
[
  {
    "id": 1,
    "email": "user@example.com",
    "username": "Alice",
    "workspace_id": 1,
    "workspaces": [
      { "id": 1, "name": "Alice's workspace" }
    ]
  }
]
```

---

## Admin — Workspaces

| Method   | Endpoint | Description |
|----------|----------|-------------|
| `GET`    | `/admin/workspaces` | List all workspaces with members |
| `POST`   | `/admin/workspaces` | Create empty workspace |
| `DELETE` | `/admin/workspaces/:id` | Delete workspace |
| `POST`   | `/admin/workspaces/:id/members` | Add member by email |
| `DELETE` | `/admin/workspaces/:id/members/:user_id` | Remove member |

**Create workspace body:**
```json
{ "name": "Shared workspace" }
```

**Delete workspace:** removes all memberships (cascade), sets `workspace_id = NULL` for any user whose active workspace was this one.

**List workspaces response:**
```json
[
  {
    "id": 1,
    "name": "Alice's workspace",
    "members": [
      { "id": 1, "email": "user@example.com", "username": "Alice" }
    ]
  }
]
```

**Typical workflow — add a new user:**
```bash
# 1. Create user (personal workspace auto-created)
curl -X POST https://{{SUBDOMAIN}}.buenalynch.com/admin/users \
  -H "X-Admin-Key: your_key" \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","username":"Alice","password":"temp_pass"}'

# 2. Add to shared workspace if needed
curl -X POST https://{{SUBDOMAIN}}.buenalynch.com/admin/workspaces/1/members \
  -H "X-Admin-Key: your_key" \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com"}'
```

---

**Last Updated:** {{DATE}}
**API Version:** v1
