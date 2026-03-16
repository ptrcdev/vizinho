# Technical Design Document — Vizinho

**Version:** 1.0  
**Author:** Patrícia Almeida  
**Status:** Draft  
**Last Updated:** March 2026

---

## 1. Overview

This document describes the technical architecture, data model, API design, and infrastructure decisions for Vizinho — a real-time hyperlocal neighbourhood platform. It is intended as a living reference for implementation decisions and future contributors.

---

## 2. System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                        CLIENT                           │
│           React PWA (Next.js) + Web Push SDK            │
└──────────────┬──────────────────────────┬───────────────┘
               │ HTTPS / REST             │ WSS
               ▼                          ▼
┌─────────────────────────┐   ┌─────────────────────────┐
│     NestJS REST API      │   │   NestJS WebSocket GW   │
│  /auth /posts /users     │   │   @WebSocketGateway     │
│  /neighbourhoods         │   │   namespace: /realtime  │
└──────────┬──────────────┘   └──────────┬──────────────┘
           │                             │
           ▼                             ▼
┌─────────────────────────────────────────────────────────┐
│                     Service Layer                        │
│   AuthService │ PostService │ GeoService │ PushService  │
└──────┬────────────────┬────────────────┬────────────────┘
       │                │                │
       ▼                ▼                ▼
┌──────────────┐ ┌────────────┐ ┌──────────────────────┐
│  PostgreSQL  │ │  RabbitMQ  │ │   Web Push Service   │
│  + PostGIS   │ │  (queues)  │ │  (VAPID / FCM relay) │
└──────────────┘ └────────────┘ └──────────────────────┘
```

### Key architectural decisions

- **Monorepo, modular NestJS** — single deployable unit for v1, modular enough to extract services later
- **PostGIS** for all geospatial queries — radius filtering, neighbourhood boundary checks
- **RabbitMQ** for async notification dispatch — decouples post creation from push delivery
- **WebSocket Gateway** co-located with REST API — shares auth context and service layer
- **Next.js frontend** — SSR for initial load performance, React for interactivity

---

## 3. Tech Stack

| Layer | Technology | Reason |
|---|---|---|
| Runtime | Node.js 20 (LTS) | Team familiarity, async I/O performance |
| Language | TypeScript 5 | Type safety, NestJS native |
| Framework | NestJS | Modular architecture, decorators, DI, WebSocket support |
| Database | PostgreSQL 16 + PostGIS | Relational integrity + native geospatial queries |
| ORM | TypeORM | NestJS-native, PostGIS geometry type support |
| Message Queue | RabbitMQ | Reliable async delivery, familiar from previous projects |
| Cache | Redis | WebSocket session state, rate limiting, push subscription cache |
| Frontend | Next.js 14 + React | SSR, PWA support, same TypeScript codebase |
| Push Notifications | Web Push Protocol (VAPID) | No app required, works on mobile browsers |
| Auth | JWT + Supabase Auth | Proven, handles OAuth, refresh token rotation |
| Infrastructure | AWS (EC2, S3, RDS) + Docker | Production-grade, cost-controllable at small scale |
| IaC | Terraform | Reproducible environments, good CV signal |
| CI/CD | GitHub Actions | Free tier sufficient, tight repo integration |

---

## 4. Data Model

### 4.1 Entity Relationship Overview

```
User ──< UserNeighbourhood >── Neighbourhood
User ──< Post
Post ──> Neighbourhood
User ──< PushSubscription
Post ──< PostView (for analytics)
```

### 4.2 Core Tables

#### `users`
```sql
id              UUID PRIMARY KEY DEFAULT gen_random_uuid()
email           TEXT UNIQUE NOT NULL
display_role    TEXT NOT NULL  -- e.g. "Resident of Graça"
verified_at     TIMESTAMPTZ
created_at      TIMESTAMPTZ DEFAULT now()
```

#### `neighbourhoods`
```sql
id              UUID PRIMARY KEY DEFAULT gen_random_uuid()
name            TEXT NOT NULL         -- e.g. "Graça", "El Born"
city            TEXT NOT NULL         -- "Lisbon" | "Barcelona"
boundary        GEOMETRY(POLYGON, 4326) NOT NULL  -- PostGIS polygon
created_at      TIMESTAMPTZ DEFAULT now()
```

#### `user_neighbourhoods`
```sql
id                  UUID PRIMARY KEY
user_id             UUID REFERENCES users(id)
neighbourhood_id    UUID REFERENCES neighbourhoods(id)
verified_at         TIMESTAMPTZ NOT NULL
notification_radius INT DEFAULT 500   -- metres
last_verified_at    TIMESTAMPTZ       -- re-checked weekly
UNIQUE(user_id)     -- one neighbourhood per user
```

#### `posts`
```sql
id                  UUID PRIMARY KEY DEFAULT gen_random_uuid()
author_id           UUID REFERENCES users(id)
neighbourhood_id    UUID REFERENCES neighbourhoods(id)
category            TEXT CHECK (category IN ('alert','resource','event','general'))
content             TEXT NOT NULL
location            GEOMETRY(POINT, 4326) NOT NULL  -- fuzzy-rounded origin
expires_at          TIMESTAMPTZ NOT NULL
created_at          TIMESTAMPTZ DEFAULT now()
```

#### `push_subscriptions`
```sql
id              UUID PRIMARY KEY
user_id         UUID REFERENCES users(id)
endpoint        TEXT NOT NULL
p256dh          TEXT NOT NULL   -- public key
auth            TEXT NOT NULL   -- auth secret
created_at      TIMESTAMPTZ DEFAULT now()
```

### 4.3 Key Indexes

```sql
-- Geospatial index on post locations
CREATE INDEX idx_posts_location ON posts USING GIST(location);

-- Geospatial index on neighbourhood boundaries
CREATE INDEX idx_neighbourhoods_boundary ON neighbourhoods USING GIST(boundary);

-- Expiry index for cleanup job
CREATE INDEX idx_posts_expires_at ON posts(expires_at);
```

---

## 5. API Design

### 5.1 Authentication

```
POST /auth/register        -- email + password
POST /auth/login           -- returns JWT access + refresh token
POST /auth/refresh         -- rotate refresh token
POST /auth/verify          -- submit GPS coords for neighbourhood verification
```

### 5.2 Posts

```
GET    /posts              -- feed for user's neighbourhood (paginated, radius-filtered)
POST   /posts              -- create post (verified users only)
GET    /posts/:id          -- single post
DELETE /posts/:id          -- author or moderator only
```

Query params for `GET /posts`:
- `radius` — override user's default radius (metres)
- `category` — filter by category
- `cursor` — pagination cursor (keyset pagination on `created_at`)

### 5.3 Notifications

```
POST   /push/subscribe     -- register Web Push subscription
DELETE /push/subscribe     -- unsubscribe
PATCH  /users/me/radius    -- update notification radius preference
```

### 5.4 WebSocket Events

Namespace: `/realtime`  
Authentication: JWT passed as handshake query param

```
// Server → Client
post:created    { post: Post }           -- new post within user's radius
post:expired    { postId: string }       -- post removed from feed

// Client → Server
join            { neighbourhoodId }      -- join neighbourhood room on connect
```

---

## 6. Geo Query Pattern

The core radius query used for both feed filtering and notification targeting:

```sql
SELECT p.*
FROM posts p
JOIN user_neighbourhoods un ON un.neighbourhood_id = p.neighbourhood_id
WHERE un.user_id = $1
  AND ST_DWithin(
    p.location::geography,
    ST_MakePoint($2, $3)::geography,  -- user's last known location
    un.notification_radius            -- user's preferred radius in metres
  )
  AND p.expires_at > NOW()
ORDER BY p.created_at DESC;
```

`::geography` cast ensures distance is calculated in metres on a spherical earth, not degrees.

---

## 7. Notification Flow

```
POST /posts
    │
    ▼
PostService.create()
    │
    ├── Save to PostgreSQL
    ├── Emit WebSocket event to neighbourhood room (real-time feed update)
    │
    └── Publish to RabbitMQ: queue = 'post.created'
            │
            ▼
    NotificationConsumer (RabbitMQ worker)
            │
            ├── Query push_subscriptions for users within radius
            │   (ST_DWithin against post location)
            │
            └── For each subscription:
                    WebPushService.send(subscription, payload)
                    -- Uses web-push library with VAPID keys
                    -- Failed deliveries logged, subscription cleaned if 410 Gone
```

This decouples post creation latency from push delivery latency. The REST response returns immediately after DB write; notifications are fire-and-forget via the queue.

---

## 8. Privacy & Security

- **Location fuzzing:** User GPS coordinates are rounded to the nearest 100m grid before any persistence. Raw coordinates are never stored.
- **Neighbourhood boundary check only:** Verification stores a boolean + neighbourhood ID, never the original coordinate.
- **Anonymous display names:** Posts show neighbourhood role, never email or real name.
- **JWT rotation:** Short-lived access tokens (15min) with rotating refresh tokens stored httpOnly.
- **Rate limiting:** Redis-backed rate limiting on `POST /posts` — 10 posts per user per hour.
- **Row Level Security:** Supabase RLS policies ensure users can only read posts from their own neighbourhood.

---

## 9. Infrastructure (Terraform)

```
AWS
├── EC2 (t3.small)          -- NestJS API + WebSocket Gateway
├── RDS (db.t3.micro)       -- PostgreSQL + PostGIS
├── ElastiCache (t3.micro)  -- Redis
├── S3                      -- Static assets
└── ACM + ALB               -- SSL termination + load balancer

Docker Compose (local dev)
├── app                     -- NestJS
├── postgres                -- PostgreSQL + PostGIS
├── redis                   -- Redis
└── rabbitmq                -- RabbitMQ + management UI
```

---

## 10. Testing Strategy

| Layer | Approach |
|---|---|
| Unit | Service layer logic, geo utility functions |
| Integration | API endpoints with test DB (PostGIS enabled) |
| E2E | Critical paths: register → verify → post → receive notification |
| Load | k6 scripts for WebSocket connection handling under concurrent users |

---

## 11. Open Questions

- [ ] Should posts support images? (Adds S3 upload complexity, deferred to v2)
- [ ] How to handle users who move neighbourhood? (Manual re-verification flow, v2)
- [ ] Moderation tooling — who reviews flagged posts in v1? (Async email to admin, v1 acceptable)
- [ ] PWA service worker scope — needed for push on iOS Safari (investigate Web Push support per browser)
