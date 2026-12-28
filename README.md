### Hey, I'm Argha

Senior Software Engineer at [Motorola Solutions](https://www.motorolasolutions.com/) in Bangalore, with more than nine years of experience. The current work is sign-in, PostgreSQL backups and high availability for a push-to-talk service. AI agents are the other part of the work, at Motorola Solutions and in open source.

[argha.dev](https://argha.dev) · [LinkedIn](https://www.linkedin.com/in/argha94/) · [X](https://x.com/argharay94)

---

### Work

**Sign-in for push-to-talk clients.** After one normal login, a client signs in with a short-lived certificate, without a call to the central login server each time. Sole developer on the identity service side. In review. (Java 21, Spring Boot, OAuth 2.0, OIDC, Keycloak, Vault)

**PostgreSQL backup and restore.** Built the backup tool for a database service planned to hold about 60 TB, and ran the benchmarks used for sizing. Merged. (Python, pgBackRest, Patroni)

**Multi-site test environments.** Ran the high-availability tests on a three-site deployment and traced failures across the login, messaging and database services. Built a tool that starts the lab setups each morning, checks them and posts the result to the team. (Python, Keycloak, RabbitMQ, Azure, Linux)

**AI agents for platform tasks.** The agents run from GitHub Copilot. One upgraded a service to a new Spring Boot version and raised a draft pull request. (Python, MCP)

**Authorization Service.** Each new agency gets its default roles and permissions when it is created, and changes are written to the audit log. (Java, Spring Boot, RBAC)

**Portal and device cloud, 2021 to 2025.** WiFi certificates that administrators manage in the portal and devices download from the cloud. The page operators used to move devices to a new carrier in Canada. Self-service SIM swap, licence renewal, and the .NET 5 and .NET 8 upgrades. (C#, ASP.NET Core, Angular, SQL Server, AWS IoT, Lambda)

---

### Projects

**[Vesper](https://vesper.argha.dev/chat)** is a personal AI agent that runs all day on a small server. It answers on Telegram, searches my notes and the web, and has a public chat where visitors can ask about my work. (Python, FastAPI, Docker)

**[harnesskit](https://github.com/ArghaRay00/harnesskit)** is an open-source framework for building AI agents. It handles tool calls, permissions, memory limits and the choice of model. An agent can use a cloud model, a local model, or rules with no model. (TypeScript)

**[jobtrack-autopilot](https://github.com/ArghaRay00/jobtrack-autopilot)** reads recruiter emails, sorts them by company and stage, and drafts replies. Every draft waits for approval on Telegram, and nothing is sent automatically. (Python, Gmail API, SQLite)

**[Streaming platform](https://argha.dev/posts/streaming-video-on-a-zero-dollar-server)** lets people rent a film and watch it online. The first version served video from a free server. The second uses a video delivery network, with the same login and player. (NestJS, React, Shaka Player)

**PrepForge** is an interview practice tool. It schedules each problem for review based on how well it was answered last time. (Python, FastAPI, React, SQLite)

**[Jira Ticket Creator](https://github.com/ArghaRay00/jira-ticket-creator)** is a VS Code extension that creates Jira tickets, one at a time or in bulk. It works with company Jira servers behind single sign-on. (JavaScript)

**[OnlineExam](https://github.com/ArghaRay00/OnlineExam)** is a college project for online exams, rewritten ten years later. (.NET 9, EF Core, PostgreSQL)

---

### Things I've explored

Smaller repositories, written to learn how something works:

- Distributed key-value store (Dynamo-style gossip protocol)
- Load balancer in C#
- Event deduplication in Go + Redis
- Angular Module Federation for cross-domain auth
- Protocol Buffers in .NET + Angular
- Hyperledger Fabric ledger visualization
- Server-Sent Events for real-time push
- SOLID principles with before/after refactoring

---

### Tech

**Languages:** Java, TypeScript, Python, C#, Bash, SQL

**Backend:** Spring Boot, ASP.NET Core, NestJS, FastAPI, Entity Framework

**Identity (IAM):** OAuth 2.0, OpenID Connect (OIDC), DPoP, JWT, SSO, Keycloak, Okta, HashiCorp Vault

**Data and messaging:** PostgreSQL, SQL Server, TimesTen, GridGain, DynamoDB, RabbitMQ, Redis

**Cloud and infrastructure:** AWS (Lambda, IoT Core, S3), Azure, Docker, Cloudflare, GitHub Actions, Azure DevOps

**Frontend:** Angular, React

**AI agents:** MCP servers, tool orchestration, context engineering, Anthropic API, GitHub Copilot

---

More about the work is at [argha.dev/about](https://argha.dev/about).
