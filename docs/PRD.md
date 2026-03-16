# Product Requirements Document — Vizinho

**Version:** 1.0  
**Author:** Patrícia Almeida  
**Status:** Draft  
**Last Updated:** March 2026

---

## 1. Problem Statement

Moving to a new city — or even a new neighbourhood — is isolating. People don't know their neighbours, miss local events, and have no reliable way to share real-time information about their immediate surroundings. Existing solutions are either too broad (city-wide social media), too noisy (WhatsApp groups), or privacy-invasive and commercially motivated (Nextdoor).

In cities like Lisbon and Barcelona — where communities are dense, housing turnover is high due to tourism and rental pressure, and a growing number of digital nomads and expats are settling — this problem is acute. There is no trusted, privacy-respecting, hyperlocal layer for urban neighbourhoods.

**Vizinho** (Portuguese for *neighbour*) is a real-time, location-verified community platform for urban neighbourhoods. It lets verified residents share time-sensitive local information — noise complaints, safety alerts, shared resources, local tips — with people within their immediate vicinity.

---

## 2. Goals

- Give residents a trusted, low-noise channel for hyperlocal communication
- Enable real-time awareness of neighbourhood events without requiring a mobile app
- Protect user privacy while ensuring community integrity through location verification
- Build a backend architecture that demonstrates real-world geo-spatial, real-time, and notification engineering

---

## 3. Non-Goals

This version explicitly does **not** include:

- A native mobile app (iOS/Android)
- Monetisation or premium tiers
- AI-powered moderation
- Direct messaging between users
- Integration with city council or government APIs
- Coverage outside Lisbon and Barcelona (initial launch)

---

## 4. Users

### Primary User: The Urban Resident
- Lives in a dense urban neighbourhood
- May be a local, expat, or recent arrival
- Wants to feel connected to their immediate surroundings
- Values privacy — unwilling to share their full address publicly

### Secondary User: The Community Organiser
- Runs a local group, market, or community event
- Wants a lightweight way to reach nearby residents
- Does not want to manage a WhatsApp group or Facebook page

---

## 5. Core Features

### 5.1 Neighbourhood Verification
Users verify their presence in a neighbourhood via GPS on first login. The system checks whether the device's coordinates fall within a defined neighbourhood polygon. Verification is re-checked silently once per week. Users are assigned to one neighbourhood only.

### 5.2 Post Feed
A real-time feed of posts from verified residents within the user's neighbourhood. Posts are categorised:
- 🔴 **Alert** — noise, safety, urgent issue
- 📦 **Resource** — giving away items, sharing tools
- 📅 **Event** — local gatherings, markets
- 💬 **General** — tips, recommendations, conversation

Posts expire automatically after 24 hours (Alerts) or 7 days (other categories).

### 5.3 Radius Filtering
Users set a personal radius (e.g. 200m, 500m, 1km) to filter posts. Only posts originating within that radius are shown and trigger notifications. Implemented via PostGIS `ST_DWithin` queries.

### 5.4 Real-Time Updates
New posts appear in the feed instantly via WebSocket connection. Users do not need to refresh. Connection is managed server-side with per-neighbourhood broadcast rooms.

### 5.5 Web Push Notifications
Users opt in to browser-based push notifications. When a post within their radius is published, they receive a native-style notification on desktop or mobile browser — no app install required. Notifications are sent via the Web Push Protocol using VAPID keys.

### 5.6 Anonymous Posting
Posts are attributed to a neighbourhood role (e.g. "Resident of Graça") rather than a real name. User identity is known to the system for moderation but never exposed publicly.

---

## 6. User Stories

| As a... | I want to... | So that... |
|---|---|---|
| New resident | Verify my address without sharing personal details | I can join my neighbourhood safely |
| Resident | See real-time posts from people near me | I'm aware of what's happening on my street |
| Resident | Set a notification radius | I only hear about things close enough to matter |
| Resident | Post an alert anonymously | I can flag issues without fear of retaliation |
| Resident | Receive a push notification on my phone | I don't miss urgent alerts even when the app is closed |
| Community organiser | Post a local event | Nearby residents discover it without needing to follow me |

---

## 7. Success Metrics

- **Verification rate:** >70% of signups complete GPS verification within 5 minutes
- **Daily active posts per neighbourhood:** >3 posts/day after 30 days in seeded neighbourhoods
- **Push notification opt-in rate:** >40% of verified users
- **Retention:** >50% of verified users return within 7 days of first post seen

---

## 8. Constraints & Assumptions

- Users are on modern browsers supporting Web Push and the Geolocation API
- Neighbourhood polygons are pre-defined (GeoJSON) for Lisbon and Barcelona at launch
- The platform is web-first; PWA support is a stretch goal for v1
- All location data is processed server-side and never stored at full precision — coordinates are fuzzy-rounded to 100m grid before persistence

---

## 9. Timeline

| Milestone | Target |
|---|---|
| PRD + TDD finalised | Week 1 |
| Data model + API schema | Week 2 |
| Core backend (auth, posts, geo queries) | Weeks 3–4 |
| WebSocket real-time layer | Week 5 |
| Web Push notification system | Week 6 |
| React frontend (MVP) | Weeks 7–8 |
| Seed data + soft launch (Lisbon/Barcelona) | Week 9 |
