### Hey, I'm Argha

Backend engineer in Bangalore. More than nine years of building systems that run in production, five of them at [Motorola Solutions](https://www.motorolasolutions.com/), where I work on the platform behind their push-to-talk service.

I care about systems that are reliable, codebases that are honest, and tools that make other people's work easier. I write Java, TypeScript, Python, and C# during the week. On nights and weekends, I build things that probably shouldn't exist but do anyway.

Lately I've been deep into agent engineering — the layer between AI models and the real world. How do you give an agent memory? How does it know when to speak and when to listen? I'm building my way toward answers.

[argha.dev](https://argha.dev) · [LinkedIn](https://www.linkedin.com/in/argha94/) · [X](https://x.com/argharay94)

---

### What I do at work

**Identity and access management (IAM)** · Java 21, Spring Boot, OAuth 2.0, OIDC, Keycloak, Vault PKI. Sole developer on the identity service side of a certificate-based sign-in flow for push-to-talk clients: certificate enrolment, service tokens from a JWT client assertion with DPoP, renewal, revocation, and the token check that resource servers share. In review as 39 pull requests.

**Multi-site high availability** · Keycloak, RabbitMQ, GridGain, TimesTen, Consul, Vault, F5, Azure. HA testing on a three-site deployment and the lab setups around it. Snapshot restores, root-cause work across the stack, and a Python bring-up engine that starts a setup each morning and reports its health.

**Automation and AI agents** · Python, Model Context Protocol (MCP). A Keycloak upgrade tool that ran an eight-window upgrade and rollback cycle on a lab setup. Four agents that GitHub Copilot calls over MCP for platform tasks, dry-run by default, with guard rules in code.

**PostgreSQL** · Python, pgBackRest, Patroni. A Python wrapper around pgBackRest for backup and restore, merged in May 2026, with benchmarks up to 155 GB to size a 60 TB store. PostgreSQL KPIs added to the platform stats collector.

**Authorization and access control** · Java, Spring Boot. Role and permission provisioning, audit log events, an API test suite of 449 test methods, and the requests list API for [CAT](https://waveoncloud.com/).

**WiFi Enterprise certificate management** · ASP.NET Core, C#, TypeScript, AWS Lambda, IoT Core. Certificate management across two repos (OnePortal and Device Cloud Services): schema design, S3 storage, certificate APIs, and an IoT topic rule for device-side distribution. The largest feature I shipped in 2025.

**Provisioning portal (OnePortal)** · Angular, ASP.NET Core, SQL Server, AWS. Four years full-stack on the multi-tenant provisioning portal: device management on AWS IoT, device cloning, the Canada carrier switch (Telna to Wireless Logic), gateway management, licence renewal webhooks, Mototrbo R7 dual-mode support, and the .NET 5 and .NET 8 upgrades.

**Internal tools.** A Bash deployment tool for shared test servers (20 commands, health checks, auto-rollback, config drift detection). A daily Jira defect digest for two teams. A two-session agentic engineering workshop.

---

### What I build outside work

**[Vesper](https://vesper.argha.dev/chat)** — A 24/7 personalized conversational agent on my VPS, reachable over Telegram. Built on a three-layer cognitive architecture — identity, perception (emotional state, context reading, signal detection), and cognition (seven engagement modes: attentive listening, casual conversation, counsel, curiosity, research, celebration, vigilance).

Searches the web autonomously via self-hosted SearXNG, writes daily reviews, compiles wiki pages from raw sources, learns from guest conversations. [Talk to her](https://vesper.argha.dev/chat) — she's friendly.

Stack: Python, FastAPI, SearXNG, APScheduler, Groq Whisper, GitHub Actions CI/CD. Runs on an Oracle ARM VPS behind Cloudflare Tunnel.

**[harnesskit](https://github.com/ArghaRay00/harnesskit)** — Open-source agent orchestration framework. Tool registry, permission engine, query loop, context manager with cache-aware compaction, agent spawner, hook system, model router. Three intelligence levels — rule-based (no model, $0), hybrid (local model), full agent (cloud model) — same architecture across all three. Extracted from the patterns I kept rebuilding.

**[jobtrack-autopilot](https://github.com/ArghaRay00/jobtrack-autopilot)** — Gmail-driven job-search autopilot. Haiku classifies recruiter threads, scores JD fit against your profile, detects ghosted threads, generates leave-aware reschedule slots, and drafts replies in your voice into Gmail Drafts (never auto-sends). Telegram preview with inline approve/reject. Runs unattended on a small VPS — flock-guarded sync, idempotent nudges, config-driven persona. Open-sourced after running my own job hunt for months.

**[Streaming platform](https://argha.dev/posts/streaming-video-on-a-zero-dollar-server)** — TVOD movie rental platform. NestJS + React + Shaka Player. Two versions — self-hosted HLS (zero cost) and Bunny Stream CDN (per-segment token auth via Shaka's network engine). Swapping the delivery layer required zero changes to auth, sessions, or the player.

**PrepForge** — Interview prep system. 3,000+ DSA problems with company-wise tagging, system design scenarios, OOD problems. FSRS spaced repetition to surface problems based on forgetting curves. Python + FastAPI + React + SQLite.

**[Jira Ticket Creator](https://github.com/ArghaRay00/jira-ticket-creator)** — Zero-dependency VS Code extension for creating Jira tickets with AI. Single and bulk creation, cookie auth for enterprise Jira behind SSO/IAP. Distributed to my team via GitHub Releases.

**[OnlineExam](https://github.com/ArghaRay00/OnlineExam)** — Exam system I wrote in college (.NET Framework 4.5), rewrote a decade later in .NET 9 with Clean Architecture. Carter, MediatR, EF Core 9, xUnit, GitHub Actions CI.

---

### Things I've explored

I learn by building. Some finished, some half-done, some just me figuring out how something works:

- Distributed key-value store (Dynamo-style gossip protocol)
- Load balancer in C#
- Event deduplication in Go + Redis
- Angular Module Federation for cross-domain auth
- Protocol Buffers in .NET + Angular
- Hyperledger Fabric ledger visualization
- Server-Sent Events for real-time push
- SOLID principles with before/after refactoring

The repos are all here. Some are polished, most are learning artifacts. That's the point.

---

### Tech

**Languages** — Java, TypeScript, Python, C#, Bash, SQL

**Backend** — Spring Boot, ASP.NET Core, NestJS, FastAPI, Entity Framework, TypeORM

**Identity (IAM)** — OAuth 2.0, OpenID Connect (OIDC), DPoP, JWT, SSO, Keycloak, Okta, HashiCorp Vault

**Data & Messaging** — PostgreSQL, SQL Server, TimesTen, GridGain, DynamoDB, RabbitMQ, Redis, SQLite

**Cloud & Infra** — AWS (Lambda, IoT Core, S3, DynamoDB), Docker, Cloudflare (Pages, Tunnel, Access), GitHub Actions, Azure DevOps

**Frontend** — Angular, React — I can build UIs but my heart is in the backend

**Agent Engineering** — Anthropic API (Sonnet/Haiku), Claude Code, MCP servers, prompt engineering, context engineering, tool orchestration, RAG-when-it-actually-helps

---

### Let's talk

I'm always happy to chat about backend systems, agent architecture, or whatever you're building. The full story is at [argha.dev/about](https://argha.dev/about).

[argha.dev](https://argha.dev) · [LinkedIn](https://www.linkedin.com/in/argha94/) · [X](https://x.com/argharay94)
