# Vizinho 🏘️

> A real-time, privacy-first community platform for urban neighbourhoods.

Vizinho (Portuguese for *neighbour*) lets verified residents of the same neighbourhood share time-sensitive local information — noise complaints, safety alerts, shared resources, local events — with people within their immediate vicinity. No full address required. No app to install.

**Built for Lisbon and Barcelona. Designed to scale anywhere.**

---

## Why Vizinho?

Moving to a new city is isolating. Existing solutions are too broad (city-wide social media), too noisy (WhatsApp groups), or privacy-invasive (Nextdoor). Vizinho is a focused, privacy-by-design alternative: you verify your presence in a neighbourhood via GPS, post anonymously, and receive real-time push notifications about things happening within your chosen radius.

---

## Features

- 📍 **GPS-based neighbourhood verification** — prove you're local without sharing your address
- ⚡ **Real-time feed** — new posts appear instantly via WebSocket, no refresh needed
- 🔔 **Web Push Notifications** — native-style alerts on desktop and mobile, no app required
- 📏 **Radius filtering** — set your own notification radius (200m, 500m, 1km)
- 🎭 **Anonymous posting** — posts show neighbourhood role, never your real name
- 🗂️ **Post categories** — Alerts, Resources, Events, General

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Node.js 20, TypeScript, NestJS |
| Database | PostgreSQL 16 + PostGIS |
| Real-time | WebSockets (Socket.IO via NestJS Gateway) |
| Queue | RabbitMQ |
| Cache | Redis |
| Notifications | Web Push Protocol (VAPID) |
| Frontend | Next.js 14, React |
| Auth | Supabase Auth (JWT) |
| Infrastructure | AWS (EC2, RDS, ElastiCache, S3), Docker, Terraform |
| CI/CD | GitHub Actions |

---

## Project Structure

```
vizinho/
├── apps/
│   ├── api/              # NestJS backend
│   │   ├── src/
│   │   │   ├── auth/
│   │   │   ├── posts/
│   │   │   ├── neighbourhoods/
│   │   │   ├── notifications/
│   │   │   └── realtime/
│   └── web/              # Next.js frontend
├── docs/
│   ├── PRD.md            # Product Requirements Document
│   ├── TDD.md            # Technical Design Document
│   └── ADR/
│       ├── 001-database.md
│       ├── 002-notifications.md
│       ├── 003-auth-verification.md
│       └── 004-realtime.md
├── infra/                # Terraform
├── docker-compose.yml
└── README.md
```

---

## Getting Started

### Prerequisites

- Node.js 20+
- Docker + Docker Compose
- A Supabase project (for Auth)

### Local Development

```bash
# Clone the repo
git clone https://github.com/ptrcdev/vizinho.git
cd vizinho

# Start infrastructure (PostgreSQL + PostGIS, Redis, RabbitMQ)
docker-compose up -d

# Install dependencies
npm install

# Set up environment variables
cp apps/api/.env.example apps/api/.env
# Fill in SUPABASE_URL, SUPABASE_ANON_KEY, VAPID keys, etc.

# Run database migrations
npm run migration:run --workspace=apps/api

# Start the API
npm run dev --workspace=apps/api

# Start the frontend
npm run dev --workspace=apps/web
```

### Generate VAPID Keys

```bash
npx web-push generate-vapid-keys
```

Add the output to your `.env` file.

---

## Documentation

All architectural decisions are documented in `/docs`:

- **[PRD](./docs/PRD.md)** — Problem statement, user stories, success metrics
- **[TDD](./docs/TDD.md)** — System architecture, data model, API design, geo query patterns
- **[ADR 001](./docs/ADR/001-database.md)** — Why PostgreSQL + PostGIS over MongoDB
- **[ADR 002](./docs/ADR/002-notifications.md)** — Why Web Push over email or native app
- **[ADR 003](./docs/ADR/003-auth-verification.md)** — Why GPS verification over postcard or address lookup
- **[ADR 004](./docs/ADR/004-realtime.md)** — Why WebSockets over polling or SSE

---

## Roadmap

- [ ] Core backend API (auth, posts, geo queries)
- [ ] WebSocket real-time layer
- [ ] Web Push notification system
- [ ] React frontend (MVP)
- [ ] Terraform infrastructure
- [ ] Seed data — Lisbon (Graça, Alfama, Mouraria) + Barcelona (El Born, Gràcia, Poblenou)
- [ ] PWA support (service worker, home screen install)
- [ ] Image attachments on posts (v2)
- [ ] Moderation tooling (v2)
- [ ] Native mobile app (v3)

---

## Privacy

Vizinho is built with privacy as a constraint, not an afterthought:

- GPS coordinates are never stored — only the resulting neighbourhood assignment
- Coordinates are fuzzy-rounded to 100m grid before any server-side processing
- Posts are attributed to a neighbourhood role, never a real name or email
- All data is scoped by neighbourhood via Row Level Security at the database layer

---

## Author

**Patrícia Almeida** — Backend Software Engineer  
[github.com/ptrcdev](https://github.com/ptrcdev) · [patricia.almeida.dev@gmail.com](mailto:patricia.almeida.dev@gmail.com)
