# Ian Silva dos Santos

**Software Engineer — TypeScript · Node.js · Go · PostgreSQL · Real-Time Systems**  
Brazil (UTC-3) · Remote Worldwide & Open to EU Relocation · MSc in AI Engineering @ Technical University of Porto (ISEP)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-iansilva03-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/iansilva03)
[![Email](https://img.shields.io/badge/Email-ian.sdsn%40gmail.com-334155?style=flat-square&logo=gmail&logoColor=white)](mailto:ian.sdsn@gmail.com)

---

### What I Build

- **Multi-Tenant SaaS & Security:** Production NestJS / Fastify / Next.js platforms with database-enforced isolation (**PostgreSQL Row-Level Security + schema-per-tenant + `AsyncLocalStorage`**), Redis-backed `httpOnly` sessions, RBAC, and AWS ECS Fargate / RDS / BullMQ delivery.
- **Real-Time & Distributed Systems:** Custom real-time clients (Ably migration at SuperViz), **Yjs (CRDT)** sync providers, **WebRTC / LiveKit** low-latency media pipelines, and concurrent **Go** WebSocket services with custom binary protocols.
- **AI & Developer Tooling:** Voice-to-structured-data pipelines (Whisper + LLMs), **Model Context Protocol (MCP)** servers, and automated CI quality gates (`testcontainers-go`, Vitest, Playwright).

### Selected Public Work

| Repository | Stack | Highlights |
| :--- | :--- | :--- |
| [**SuperViz/sdk**](https://github.com/SuperViz/sdk) | TypeScript · WebRTC · Yjs · Three.js | Core contributor to real-time collaboration SDK: proprietary messaging client migration, Yjs CRDT sync provider, and 3D spatial WebRTC presence. |
| [**rfems-backend**](https://github.com/Raspincel/rfems-backend) | Go · Chi · WebSockets · PostgreSQL | Concurrent large-file transfer relay using a custom binary protocol, dual WebSocket channels (read/write goroutines), multi-tenant clusters, JWT/signed tickets, and `testcontainers-go`. |
| [**rfems-frontend**](https://github.com/Raspincel/rfems-frontend) | Go · Wails v2 · React 19 · TypeScript | Cross-platform desktop client bridging event-driven WebSocket telemetry into real-time transfer progress UI with OS keyring auth. |

*(Most recent SaaS & telemedicine engineering work lives in private company repositories.)*

### Core Stack

- **Languages:** TypeScript, Go, SQL
- **Backend & Real-Time:** Node.js, NestJS, Fastify, PostgreSQL (RLS), Redis, Prisma, TypeORM, BullMQ, WebRTC, LiveKit, WebSockets, Yjs (CRDT)
- **Frontend:** Next.js (App Router), React (Server Components), Redux Toolkit, TanStack Query, Zod, Tailwind CSS
- **Cloud & Testing:** AWS (ECS Fargate, RDS, S3, SES, ALB), Cloudflare R2, Docker, GitHub Actions, Jest, Vitest, Playwright, `testcontainers-go`
