# ADR 003 — Auth & Neighbourhood Verification: GPS over Postcard or Address Lookup

**Status:** Accepted  
**Date:** March 2026  
**Author:** Patrícia Almeida

---

## Context

Vizinho's community integrity depends on verified residents. A platform where anyone can post as a "local" without actually living there would quickly be gamed by bad actors, landlords, businesses, or trolls. The verification mechanism must:

1. Confirm the user is physically present in the neighbourhood
2. Not require collection of sensitive personal data (full address, ID documents)
3. Have low enough friction to not kill conversion
4. Be difficult but not impossible to spoof

The candidates considered:

1. **Postcard verification** (physical letter sent to address)
2. **Address lookup + manual entry** (user types their address, system validates it exists)
3. **GPS coordinate verification** (device location checked against neighbourhood polygon)
4. **No verification** (trust-based, moderation-only)

---

## Decision

**GPS coordinate verification via the browser Geolocation API, checked against a PostGIS neighbourhood polygon on the server.**

---

## Reasons

### Against postcard verification
Nextdoor uses this model. It provides strong address-level proof but:

- 5–10 day delivery time creates a long, cold onboarding gap
- Postcard APIs (e.g. Lob.com) add per-verification cost (~$1–2 USD each)
- Requires collecting and storing a physical address — significant GDPR liability
- International addresses (expats in Lisbon/Barcelona) add complexity
- Completely unusable on mobile during the initial onboarding moment

For a v1 project with an emphasis on frictionless onboarding, this is too heavy.

### Against address lookup
Asking users to type their address and validating it against a geocoding API (Google Maps, Nominatim) proves the address exists, not that the user lives there. It's trivially spoofed by anyone with basic knowledge of the neighbourhood. It also still requires address storage and GDPR handling.

### Against no verification
Without any verification, the platform has no integrity guarantee. Moderation after the fact is expensive and slow. Bad-faith actors (landlords posting propaganda, businesses self-promoting as "residents") would erode trust quickly and make the product unusable.

### For GPS verification
The browser Geolocation API provides coordinates with ~10–50m accuracy on a mobile device with GPS enabled, and ~100–300m on desktop via IP/WiFi triangulation. This is sufficient to determine neighbourhood-level presence.

The verification flow:
1. User signs up and is prompted to share location
2. Frontend sends coordinates to `POST /auth/verify`
3. Server runs `ST_Within(ST_MakePoint(lng, lat)::geography, neighbourhood.boundary)` via PostGIS
4. If within boundary, user is marked verified for that neighbourhood
5. Coordinates are **never stored** — only the resulting `verified_at` timestamp and `neighbourhood_id`
6. Silent re-verification runs once per week (user prompted only if they fail)

**Privacy by design:** no address is ever collected. The system proves neighbourhood presence without knowing where in the neighbourhood the user lives.

**Spoofing:** GPS spoofing is possible but requires deliberate technical effort. It raises the bar significantly above address entry, which is trivially faked. Combined with post-hoc moderation and community flagging, this is an acceptable v1 trade-off.

---

## Consequences

- **Positive:** Zero sensitive data collected — GDPR surface area is minimal.
- **Positive:** Verification completes in under 3 seconds — no onboarding drop-off.
- **Positive:** Works on any device with a browser.
- **Negative:** GPS spoofing is technically possible for motivated bad actors.
- **Negative:** Desktop accuracy (~100–300m) may place users just outside a narrow neighbourhood boundary — requires a small tolerance buffer in the PostGIS query.
- **Mitigation for desktop accuracy:** Add a 100m tolerance buffer to `ST_DWithin` boundary check for non-mobile user agents, or prompt desktop users to enable high-accuracy location.
- **Future consideration:** For users who persistently fail GPS verification but claim to be residents (e.g. basement apartments with poor GPS signal), a manual review flow backed by a simple admin interface can be added in v2.

---

## Auth Implementation Note

Account authentication uses **Supabase Auth** for email/password and OAuth (Google). This provides:

- Secure session management with httpOnly refresh token cookies
- JWT access tokens (15-minute expiry) for API authentication
- Built-in email verification flow
- Row Level Security integration at the database layer

The neighbourhood verification (`/auth/verify`) is a separate step after account creation, gated by a `verified` flag on the user record. Unverified users can browse the public neighbourhood list but cannot post or see the real-time feed.
