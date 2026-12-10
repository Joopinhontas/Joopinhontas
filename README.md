# Joo · Marc Bourrel

**Freelance Cloud, SRE & AI architect.** Founder of [Joopin's Lab](https://joopinslab.com/en/). Toulouse, on site or remote, in French and English.

Ten years on critical systems in defence, healthcare, finance and real estate. I keep production up, make it observable, and put AI into it without leaking your data.

**Open to missions** · [Resume (PDF)](https://joopinslab.com/en/marc-bourrel-resume.pdf) · [joopinslab.com](https://joopinslab.com/en/) · [LinkedIn](https://linkedin.com/in/mbour1) · [Malt](https://www.malt.fr/profile/marcbourrel1)

---

## What I do for clients

| | |
|---|---|
| **Cloud & Kubernetes** | AKS, OpenStack, VMware Tanzu, Docker Swarm. GitOps with ArgoCD, Terraform, Ansible, GitLab CI. |
| **SRE & observability** | Level-3 run, incident correlation, Grafana, Prometheus, Loki. Problems caught before users notice. |
| **Identity & security** | Keycloak federated with Entra ID, RBAC, network policies, hardened pipelines and secrets. |
| **AI in production** | LLMs without data leaks, local models, agents that do real work, ML models retrained and evaluated every week. |

## Recent missions

- **Crédit Agricole Immobilier** · Tech Lead DevOps & Cloud (2026, ongoing). AKS, ArgoCD, Keycloak with Entra ID, vendor SaaS integration, level-3 production run.
- **VIASANTÉ Mutuelle** · DevOps engineer (2026). Critical health platform on Docker Swarm, full observability, automated backups of critical data.
- **Airbus Defence and Space** · Cloud & DevOps engineer (2025). OpenStack tenants, production Kubernetes, Terraform, Cloud-Init, GitLab CI.
- **Finzzle** · Network & systems administrator (2023 to 2025). Tanzu Kubernetes, Azure in Terraform, DevOps roadmap and availability KPIs.

---

## Proof: products I build and run myself

### Setlist · an AI trained on real players

[setlist.gg](https://setlist.gg) is a free music card game where every card is a real song. Game design, backend and live ops, solo.

- **Selecta**, the in-house AI, is retrained every week on every game played. A new model only goes live after beating the one in service in a duel.
- 24,700 answers learned by Selecta, 31,000+ tracks in production, load-tested at 100,000.
- SvelteKit and PocketBase. Every release goes through one script: backup, build, healthcheck, patch notes.

Private repo, happy to walk you through it.

### TokenVeil · LLMs without data leaks

[tokenveil.eu](https://tokenveil.eu) · [tokenveil-oss](https://github.com/Joopinhontas/tokenveil-oss)

A self-hosted proxy that replaces names, IPs, secrets and identifiers with reversible tokens before anything reaches Claude, Gemini or OpenAI, then restores them in the answer. **0% leakage measured on 3,340+ test values**, 8 AI providers. Custom NER pipeline (Presidio, spaCy), OCR for documents, multi-tenant LDAP.

### homelab-platform · a server run like production

[homelab-platform](https://github.com/Joopinhontas/homelab-platform) · 45 containers, **365 days without unplanned downtime**. Single reverse proxy, automatic TLS, WireGuard. Public packaged version: Terraform, Ansible, Prometheus, Loki, Grafana, CI on every push.

---

## Open source

| | |
|---|---|
| [lire](https://github.com/Joopinhontas/lire) | Self-hosted manga and comics library manager for Kavita. Multi-arch image on GHCR, CI that boots the container before every release, hardened runtime. |
| [claude-repo-audit](https://github.com/Joopinhontas/claude-repo-audit) | Grade any Git repo: secret leaks, hygiene, and a Vibe Score. Claude skill and zero-dependency scanner. |
| [claude-code-hooks](https://github.com/Joopinhontas/claude-code-hooks) | Ready-to-use hooks for Claude Code: backup before edits, dangerous-command guard, notifications. |
| [linkedin-agent](https://github.com/Joopinhontas/linkedin-agent) | Autonomous LinkedIn posting with the Claude API. Costs $2 a year. |
| [factures-agent](https://github.com/Joopinhontas/factures-agent) | Gmail to accounting pipeline with a local LLM. Zero cloud cost. |

---

## Stack

**Orchestration** `Kubernetes` `AKS` `OpenStack` `VMware Tanzu` `Docker Swarm` `Helm`

**IaC & CI/CD** `Terraform` `Ansible` `ArgoCD` `Argo Workflows` `GitLab CI` `Azure DevOps` `Artifactory` `Cloud-Init`

**Observability** `Grafana` `Prometheus` `Loki` `Graylog` `Aria for Logs`

**Identity & security** `Keycloak` `Entra ID` `Azure Key Vault` `RBAC` `Network Policies` `WireGuard`

**AI** `Claude API` `Gemini` `Ollama` `MCP` `Presidio` `spaCy` `Machine learning` `Python` `FastAPI`

---

**Need someone who keeps production up and ships AI safely?** Get in touch through [joopinslab.com](https://joopinslab.com/en/#contact) or [LinkedIn](https://linkedin.com/in/mbour1).
