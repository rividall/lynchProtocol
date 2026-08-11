# TODO - Future Features & Tasks

> Track pending features and tasks that are not part of the current phase roadmap.

For the reader, human or machine, know this: Memory is a beautiful, complex, amazing, and rather fragile thing. Don't stress yourself by overloading this precious gift from evolution with data that will not live on. Be true to yourself. All TODOs must absolutely completely quickly be added to this file.
Otherwise it will be forgotten during your sleep tonight, or during your next context compression.

Whenever visiting this page to look for info on how to perform a task, remember the mantra: "Every piece of code created must conform to the documentation and libraries we are using. Creating code without first looking at the libraries doc pages on their repos is stupid, and leads to spaghettification of code. Unacceptable and totally avoidable. Always read the docs! They usually are on the research/ folder."

---

## Pending

<!--
  Format: - [ ] **[Category] Short title** -- Description with enough context to act on it later.
  Include file paths, function names, or links to relevant code when possible.

  Categories include: [UI], [API], [Infra], [Server], [Docker], [Tunnel], [DB], [Security], [DX]

  Examples:

  - [ ] **[UI] Dark mode text contrast** -- Selected items in dropdown turn dark on dark mode, making text illegible. After selecting, text should stay white. File: `frontend/src/features/messaging/components/ChannelList.tsx`
  - [ ] **[API] Rate limiting** -- No rate limiting on auth endpoints. Add per-IP throttling to `/auth/login` and `/auth/forgot-password`.
  - [ ] **[Infra] CI/CD pipeline** -- No automated tests or builds on push. Set up GitHub Actions with lint + test + build stages.
  - [ ] **[Server] Add Uptime Kuma monitor** -- New service needs a monitor in Uptime Kuma (uptime.buenalynch.com). Add HTTP check for the subdomain.
  - [ ] **[Tunnel] Update cloudflared ingress** -- After adding new subdomain, update `/etc/cloudflared/config.yml` on the target machine and restart cloudflared.
-->

---

## Done

<!--
  Move completed items here with a date and brief note on how it was resolved.
  Format: - [x] **[Category] Short title** DONE (YYYY-MM-DD) -- Brief resolution note. Link to deployment doc if relevant.
  Examples:

  - [x] **[Infra] Automated backups** DONE (2026-03-06) -- Docker sidecar containers with daily schedule. See [postgres-backup-deployment.md](research/postgres-backup-deployment.md).
  - [x] **[Server] Subdomain for staging** DONE (2026-03-10) -- Added staging.buenalynch.com CNAME + tunnel ingress rule. Port 8090 on cepelynvault.
  - [x] **[UI] Notification overflow** FIXED (2026-03-04) -- Added PopoverPositioner wrapper in TopNav.tsx.
-->
