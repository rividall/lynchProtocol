# {{PROJECT_NAME}} -- Server Infrastructure

Last updated: {{DATE}}

## Machine

- **Server**: {{MACHINE_NAME}}
- **Tunnel**: {{TUNNEL_NAME}}

## This App

| Service | Port | Container |
|---------|------|-----------|
| Frontend | {{FRONTEND_PORT}} | {{PROJECT_NAME}}-frontend-1 |
| Backend | {{BACKEND_PORT}} | {{PROJECT_NAME}}-backend-1 |
| Database | 5432 (internal only, no host port) | {{PROJECT_NAME}}-db-1 |

<!-- Add rows as your stack grows (Redis, worker, etc.) -->

- **Subdomain**: {{SUBDOMAIN}}
- **Compose file**: `~/repositories/{{PROJECT_NAME}}/docker-compose.yml`
- **Volumes**: {{VOLUMES}}

## Notes

Port assignments are managed centrally by the lynch-project-scaffolder skill. If you need to check what other ports are in use across all projects, refer to `_lynchProtocol/SERVER-INFRASTRUCTURE.md` in the parent workspace (not accessible from within this repo).
