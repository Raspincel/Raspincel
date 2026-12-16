# Ian Silva dos Santos

**Software Engineer — TypeScript · Node.js · Go · PostgreSQL · Real-Time Systems**  
Brazil (UTC-3) · Remote Worldwide & Open to EU Relocation · MSc in AI Engineering @ Technical University of Porto (ISEP)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-iansilva03-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/iansilva03)
[![Email](https://img.shields.io/badge/Email-ian.sdsn%40gmail.com-334155?style=flat-square&logo=gmail&logoColor=white)](mailto:ian.sdsn@gmail.com)

---

### What I Build

- **Multi-Tenant SaaS & Security:** Production NestJS / Fastify / Next.js platforms and shared BFF templates with database-enforced isolation (**PostgreSQL `ENABLE+FORCE` Row-Level Security + `AsyncLocalStorage` / `RlsPool`** and schema-per-tenant), OAuth 2.1/OIDC + PKCE refresh-token rotation, Redis `httpOnly` sessions, RBAC, HMAC webhook pipelines, and real-PostgreSQL E2E suites.
- **Real-Time & Concurrent Systems:** Migrated open-source SDK components off Ably to an in-house Socket.IO client (**149 merged PRs** at SuperViz), authored a custom **Yjs (CRDT)** sync provider, benchmarked **LiveKit WebRTC + HL7/TCP** telemedicine pipelines, and built a stateful concurrent **Go** dual-WebSocket binary file-transfer relay.
- **AI & Production MCP Engineering:** Built a production **OAuth 2.1 + PKCE MCP server/connector** (Tanajuras) alongside Whisper + LLM clinical voice pipelines, YuNet ONNX on-device detection, and MCP developer tooling.

### Selected Public Work

| Repository | Stack | Highlights |
| :--- | :--- | :--- |
| [**SuperViz/superviz**](https://github.com/SuperViz/superviz) *(381★)* | TypeScript · Socket.IO · Yjs · React · Three.js | **149 merged PRs** across SuperViz repos: Ably → in-house real-time client migration, custom Yjs CRDT sync provider + React/CDN packages, and multi-surface collaborative UIs. |
| [**rfems-backend**](https://github.com/Raspincel/rfems-backend) | Go · Chi · `pgx` · WebSockets · PostgreSQL | Stateful concurrent peer-to-peer file-transfer relay with custom binary protocol, dual WebSocket channels (`sync.RWMutex`), multi-tenant clusters, 3-key JWT/signed tickets, and `testcontainers-go`. |
| [**rfems-frontend**](https://github.com/Raspincel/rfems-frontend) | Go · Wails v2 · React 19 · TypeScript | Cross-platform desktop client bridging event-driven WebSocket telemetry into real-time transfer progress UI with OS keyring auth (`go-keyring`). |

*(Recent multi-tenant SaaS, healthtech/FHIR, production MCP, and telemedicine engineering work lives in private company repositories.)*

### Core Stack

- **Languages:** TypeScript, Go, SQL
- **Backend & Real-Time:** Node.js, NestJS, Fastify, Chi, PostgreSQL (RLS), Redis / Valkey, Prisma, TypeORM, `pgx`, BullMQ, WebRTC, LiveKit, WebSockets, Yjs (CRDT), OAuth 2.1 / MCP
- **Frontend:** Next.js (App Router / `iron-session` BFF), React 19, Vite, Redux Toolkit, TanStack Query, Zod, Tailwind CSS v4, Radix UI
- **Containers, Testing & Cloud Integrations:** Docker, Docker Compose, GitHub Actions, Caddy, AWS SDK (S3, SES), Cloudflare R2, Prometheus, Sentry, Jest, Vitest, Playwright, `testcontainers-go`
