# API Reference

**Base URL:** `http://localhost:{{BACKEND_PORT}}/api/v1`

**Interactive Documentation:** When running the backend, visit [http://localhost:{{BACKEND_PORT}}/docs](http://localhost:{{BACKEND_PORT}}/docs) for Swagger UI with live API testing.

---

## Overview

{{PROJECT_NAME}} API is a RESTful API built with {{BACKEND_FRAMEWORK}}. All routes are prefixed with `/api/v1/`.

**Current Status:** {{ENDPOINT_COUNT}} endpoints across {{DOMAIN_COUNT}} domains

**Authentication:** Most endpoints require authentication via `Authorization: Bearer <token>` header. Public endpoints are marked with a globe icon.

---

## Table of Contents

<!--
  List your API domains here. Examples:
  1. [Auth](#auth-apiv1auth) - Authentication & account management
  2. [Users](#users-apiv1users) - User profiles & management
  3. [Health](#health) - Health check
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

**Last Updated:** {{DATE}}
**API Version:** v1
