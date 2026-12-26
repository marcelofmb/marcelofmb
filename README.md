### Marcelo Barbosa

BTS Cybersecurity student at Lycée Guillaume Kroll (Luxembourg).  
I like understanding how a system actually works before trying to secure it—standing it up from scratch, breaking it in a lab, and reading the logs to see what changed.

Most of my time goes into lightweight defensive tooling, self-hosted Linux infrastructure, and documenting what breaks along the way.

---

#### What I'm Building

- **[LabWatch](https://github.com/marcelofmb/LabWatch)** — Self-hosted Next.js + SQLite security monitoring dashboard paired with a zero-dependency Python collector tracking SSH/UFW logs, Docker posture, and listening port drift.
- **[Windows-Hardening-Drift-Auditor](https://github.com/marcelofmb/Windows-Hardening-Drift-Auditor)** — Read-only PowerShell collector + Python drift engine that snapshots Windows 11 security posture, catches regressions against a baseline, and builds offline HTML reports (portable `.exe` for air-gapped checks).
- **[hytale-control](https://github.com/marcelofmb/hytale-control)** — Hardened Docker web panel for self-hosting a Hytale server on CasaOS. Runs non-root with `cap_drop: ALL`, no Docker socket mount, Argon2id auth, and a Tailscale sidecar locked down to `udp:5520` for shared friends.
- **[HomeLAB](https://github.com/marcelofmb/HomeLAB)** — 3-node low-power lab (~23W idle) running Proxmox VE, Ubuntu Server, Docker, Suricata, and Grafana/Loki/Promtail for log analysis, network segmentation, and safe security testing.
- **[authentication-security-lab](https://github.com/marcelofmb/authentication-security-lab)** — Controlled Kali / Ubuntu Server SSH and password-auditing lab pairing basic offensive tests with log analysis and `sshd` hardening checks.

#### On the Side

- **AI agentic workflows** — Experimenting with coding and automation agents to prototype faster and generate test harnesses, while keeping human review strict on threat models, permissions, and security boundaries.
- **Game-dev prototypes** — Small Unity and Roblox experiments (state machines, 3D mechanics, client-server authority) when I want to build something visual and weird outside of blue-team tooling.

#### Lab Stack

`Ubuntu Server` · `Proxmox VE` · `Docker` · `Windows Server / AD` · `Python` · `PowerShell` · `Bash` · `Suricata` · `Grafana / Loki / Promtail` · `Tailscale`

---

[Portfolio & CVs (EN/FR)](https://marcelofmb.github.io) · [LinkedIn](https://www.linkedin.com/in/marcelo-barbosa-430a0b335) · Based in Luxembourg (PT · LB · FR · EN · DE)
