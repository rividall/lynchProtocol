# {{PROJECT_NAME}}

{{ONE_LINE_DESCRIPTION}}

## Tech Stack

| Layer       | Technology                                              |
| ----------- | ------------------------------------------------------- |
| Backend     | {{BACKEND_STACK}}                                       |
| Frontend    | {{FRONTEND_STACK}}                                      |
| State       | {{STATE_MANAGEMENT}}                                    |
| Auth        | {{AUTH_APPROACH}}                                       |
| Deploy      | {{DEPLOYMENT_APPROACH}}                                 |

<!--
  Add rows as your stack grows. Examples:
  | i18n        | react-i18next (10 EU languages)                         |
  | Messaging   | Matrix/Synapse (self-hosted homeserver)                  |
  | Backups     | prodrigestivill/postgres-backup-local (Docker sidecar)   |
-->

## Server & Deployment

This project runs on the home server infrastructure documented in [docs/SERVER-INFRASTRUCTURE.md](docs/SERVER-INFRASTRUCTURE.md). Key deployment facts:

| Setting               | Value                                          |
| --------------------- | ---------------------------------------------- |
| Host machine          | {{MACHINE_NAME}} (e.g. `cepelynvault`)         |
| Subdomain             | {{SUBDOMAIN}}.buenalynch.com                   |
| Container port        | {{PORT}}                                       |
| Tunnel                | {{TUNNEL_NAME}} (mini PC / Pi)                 |
| Compose file          | `./docker-compose.yml`                         |
| Data volumes          | {{VOLUMES}}                                    |

<!--
  Fill this in when you decide where the project lives.
  Check SERVER-INFRASTRUCTURE.md for port conflicts before picking a port.
  The deployment checklist in PROGRESS.md walks through the full setup.
-->

**How traffic reaches this service:**
```
User browser
  → {{SUBDOMAIN}}.buenalynch.com (Cloudflare DNS, CNAME → tunnel UUID)
  → Cloudflare edge (TLS termination)
  → Tunnel to {{MACHINE_NAME}}
  → cloudflared forwards to localhost:{{PORT}}
  → Docker container serves the response
```

## Project Structure

```
{{PROJECT_ROOT}}/
├── backend/
│   ├── ...
├── frontend/
│   ├── ...
├── docker-compose.yml
├── .env.example
├── docs/
│   ├── SERVER-INFRASTRUCTURE.md  # Server topology, tunnels, domains, ports
│   ├── API.md                    # Complete API endpoint reference
│   ├── TODO.md                   # Future features & pending tasks
│   ├── PROGRESS.md               # Implementation progress checklist
│   ├── STYLEGUIDE.md             # Visual design cheatsheet
│   └── research/                 # Package research, analysis & deployment guides
└── ...
```

<!--
  Keep this tree updated as the project grows. This is the map.
  Anyone reading the project for the first time will use this to orient themselves.
-->

## Architecture Notes

<!--
  Document the patterns and decisions that matter. Examples:

  - **Backend pattern**: Routers -> Services -> Models. Routers handle HTTP, services contain business logic, models define the schema.
  - **Frontend pattern**: Feature modules under `src/features/`. Each has `api.ts` (API calls), `pages/` (route components), and `components/` (feature-specific UI).
  - **Auth flow**: Login returns access token (30min) + refresh token (7 days). Axios interceptor auto-refreshes on 401.
  - **Database**: Production uses local `postgres:17-alpine` Docker container.
  - **API**: All routes under `/api/v1/`.
  - **Deployment**: Docker Compose on cepelynvault, exposed via Cloudflare Tunnel. No reverse proxy, no local SSL.
-->

## API Documentation

**Current Status:** {{ENDPOINT_COUNT}} endpoints across {{DOMAIN_COUNT}} domains

**Resources:**
- [API Reference](docs/API.md) - Complete endpoint list with examples
- [Swagger UI](http://localhost:{{BACKEND_PORT}}/docs) - Interactive docs (when backend is running)

<!--
  Update the endpoint/domain count as the API grows.
-->

## Development Progress

See [docs/PROGRESS.md](docs/PROGRESS.md) for the full implementation checklist.

**Current status**:
- {{PHASE_STATUS_SUMMARY}}

<!--
  Keep this section as a quick snapshot. The full details live in PROGRESS.md.
  Example:
  - ✅ **Phase 1 complete** -- Auth, navigation, directories
  - 🚧 **Phase 2 in progress** -- File sharing, messaging
  - ⬜ **Deployment phase** -- Docker + tunnel + subdomain setup
-->

## Documentation

All documentation starts on this README and lives in .md files for robustness. Your memory WILL fail, and AI WILL compress and forget certain stuff. That is why every step from research, architecture, structure, installation, development and deployment must absolutely live in the DOCS.

Before coding, read this and all documents. New library/package? Check docs/research/. New feature? Update PROGRESS.md and flag any open items to the user. Setup or deployment changes? Create or update a -deployment.md file in docs/research/. API change? Update API.md. UI changes? Follow STYLEGUIDE.md patterns. **Deploying to the server?** Read SERVER-INFRASTRUCTURE.md first.

- [SERVER-INFRASTRUCTURE.md](docs/SERVER-INFRASTRUCTURE.md) -- Server topology, tunnels, domains, containers, port map. **Read before any deployment decision.**
- [API.md](docs/API.md) -- Complete API endpoint reference
- [STYLEGUIDE.md](docs/STYLEGUIDE.md) -- Colors, typography, component patterns
- [PROGRESS.md](docs/PROGRESS.md) -- What's built, what's next. Go-to place to track all features developed and in development.
- [TODO.md](docs/TODO.md) -- Future features and pending tasks. All TODOs must be added here always, no questions asked, no "I will add it in a minute" excuses. We do not trust AI context. It gets shrunk at weird intervals, and we don't trust it retains all TODOs. So just document it there.
- [Package Research Guide](docs/research/RESEARCH.md) -- Index of all research, analysis & deployment docs. Explains the 3-stage pipeline (research -> analysis -> deployment) and how to evaluate packages for consistency and interoperability.
  - [Analysis docs](docs/research/) -- Package/Library specific docs generated using the above guide, rationale behind choosing the pack/lib.
  - [Deployment docs](docs/research/) -- Deployment instructions and bug/troubleshooting docs for any feature that has passed the Analysis stage.

### After deploying a feature, update docs in this order:

1. **README.md** -- Tech Stack table, Project Structure tree, Architecture Notes, Development Progress, Server & Deployment table
2. **[PROGRESS.md](docs/PROGRESS.md)** -- Check off completed items, add new sub-items if needed
3. **[TODO.md](docs/TODO.md)** -- when finding TODOs already completed.
4. **[API.md](docs/API.md)** -- If endpoints were added, changed, or removed
5. **[SERVER-INFRASTRUCTURE.md](docs/SERVER-INFRASTRUCTURE.md)** -- If ports, subdomains, containers, tunnel ingress rules, or cron jobs changed
6. **[docs/research/RESEARCH.md](docs/research/RESEARCH.md)** -- If new analysis or deployment docs were created, update the tables
7. **Relevant deployment doc** in docs/research/ -- Update status, add known issues, troubleshooting

This is not optional. Context gets compressed, memory gets lost, sessions end. The docs are the only thing that survives. Update them before you consider a feature "done".

PS: Remember the mantra: "Every piece of code created must conform to the documentation and libraries we are using. Creating code without first looking at the libraries doc pages on their repos is super risky, and leads to spaghettification of code. Unacceptable and totally avoidable. Always read the docs!"
