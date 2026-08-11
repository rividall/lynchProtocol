# Implementation Progress

Multi-phase build plan for {{PROJECT_NAME}}. Each phase produces a runnable increment. ALL DEVELOPMENT MUST CONFORM WITH THE RELATED LIBRARIES AND DATABASE SCHEMES. ALWAYS SEARCH FOR THE PROPER DOCUMENTATION OF LIBRARIES AND READ THEM TO MAKE SURE THE CODE CONFORMS TO WHAT THE LIBRARIES EXPECT.

---

## Phase 1: {{PHASE_1_NAME}} **{{STATUS}}**

<!--
  STATUS options: NOT STARTED / IN PROGRESS / COMPLETE
-->

### Backend
- [ ] {{Task description}}
- [ ] {{Task description}}

### Frontend
- [ ] {{Task description}}
- [ ] {{Task description}}

---

## Phase 2: {{PHASE_2_NAME}} **{{STATUS}}**

### Backend
- [ ] {{Task description}}

### Frontend
- [ ] {{Task description}}

---

<!--
  Add more phases as needed. Keep the pattern:

  ## Phase N: Name **STATUS**
  ### Backend
  - [ ] / [x] Task description
  ### Frontend
  - [ ] / [x] Task description

  When a phase is done, mark it **COMPLETE** and check off all items.
  When infrastructure work doesn't fit a phase, add a standalone section:

  ## Infrastructure: {{Feature Name}} **COMPLETE**
  - [x] Task description
  **Documentation:** [deployment-doc.md](research/deployment-doc.md)

  Tips:
  - Break phases into backend/frontend sections
  - Each checkbox should be a concrete, verifiable deliverable
  - Link to deployment docs when a feature ships
  - Don't delete completed phases -- they're the project history
-->

---

## Deployment Phase: Server Setup **NOT STARTED**

This phase takes the project from "works on localhost" to "running on the server behind a subdomain." Read [SERVER-INFRASTRUCTURE.md](SERVER-INFRASTRUCTURE.md) before starting.

### Pre-flight Checks
- [ ] Read SERVER-INFRASTRUCTURE.md to understand the current server topology
- [ ] Choose a port that doesn't conflict with existing services (check the port map in SERVER-INFRASTRUCTURE.md)
- [ ] Decide on subdomain: `{{SUBDOMAIN}}.buenalynch.com`

### Docker
- [ ] docker-compose.yml: all services (backend, frontend, database if needed)
- [ ] .env.example with all required environment variables
- [ ] Docker volumes for persistent data (database, uploads, etc.)
- [ ] Test full stack locally with `sudo docker compose up`

### Cloudflare Tunnel & DNS
- [ ] Add CNAME record in Cloudflare DNS: `{{SUBDOMAIN}}.buenalynch.com` → tunnel UUID
- [ ] Add ingress rule in `/etc/cloudflared/config.yml` on target machine:
  ```yaml
  - hostname: {{SUBDOMAIN}}.buenalynch.com
    service: http://localhost:{{PORT}}
  ```
- [ ] Restart cloudflared: `sudo systemctl restart cloudflared`
- [ ] Verify subdomain resolves and reaches the service

### Monitoring
- [ ] Add HTTP monitor in Uptime Kuma (uptime.buenalynch.com) for the new subdomain

### Documentation
- [ ] Update SERVER-INFRASTRUCTURE.md: add container entry, port, subdomain, tunnel ingress
- [ ] Update README.md: fill in the Server & Deployment table
- [ ] Create docs/research/{{project}}-deployment.md with setup steps, troubleshooting, and rollback instructions

<!--
  This deployment phase template covers the standard path for all home projects:
  Docker Compose → Cloudflare Tunnel → monitoring → docs.

  If the project has special networking needs (e.g., WebSocket, UDP, port forwarding
  like Minecraft), document those exceptions here and in SERVER-INFRASTRUCTURE.md.
-->
