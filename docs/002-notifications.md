# ADR 002 — Notifications: Web Push over Email or Native App

**Status:** Accepted  
**Date:** March 2026  
**Author:** Patrícia Almeida

---

## Context

Vizinho's value proposition depends on timely delivery of hyperlocal alerts. A noise complaint or safety alert posted at 11pm needs to reach nearby residents within seconds, not hours. The notification mechanism is therefore a core product decision, not just an implementation detail.

The candidates considered:

1. **Email notifications**
2. **Native mobile app (iOS/Android push)**
3. **Web Push Notifications (browser-based)**
4. **SMS**

---

## Decision

**Web Push Notifications using the Web Push Protocol with VAPID keys.**

---

## Reasons

### Against email
Email is reliable but fundamentally asynchronous and low-urgency in user perception. Users check email on their own schedule. For time-sensitive neighbourhood alerts — a break-in, a noise complaint, a flash community event — email introduces too much latency in the feedback loop. It also requires no opt-in friction but delivers correspondingly low engagement.

### Against native mobile app
A native app would provide the best notification experience, but:

- iOS and Android app development is outside the current scope and would double the project surface area
- App Store / Play Store review cycles add weeks to any iteration
- Requiring an app install creates a significant drop-off in the onboarding funnel
- The project goal is to demonstrate backend engineering depth, not mobile development

This remains the right long-term path but is explicitly deferred to v2.

### Against SMS
SMS provides high open rates and works on any phone, but:

- Per-message cost (Twilio et al.) makes it economically unviable for frequent neighbourhood updates
- Phone number collection raises significant privacy concerns, particularly for anonymous posting
- Cannot be easily batched or rate-limited without user frustration

### For Web Push
Web Push Notifications are supported natively in Chrome, Firefox, Edge, and (since iOS 16.4) Safari on mobile. This means:

- Users receive native-style notifications on their phone's lock screen without installing an app
- The subscription model (user grants permission once) mirrors app notification opt-in
- Delivery is near-instant via the browser vendor's push service (FCM for Chrome, APNs relay for Safari)
- VAPID authentication ensures only the Vizinho server can send to subscribed clients
- The `web-push` npm library handles the cryptographic complexity

The one meaningful limitation is that iOS Safari Web Push requires the site to be added to the home screen as a PWA for notifications to work in the background. This is an accepted v1 constraint — desktop and Android cover the majority of use cases, and PWA support is a near-term addition.

---

## Consequences

- **Positive:** No app required. Users subscribe in one browser permission dialog.
- **Positive:** Works on desktop and Android out of the box, iOS with minor PWA addition.
- **Positive:** Backend sends via standard Web Push Protocol — not vendor-locked.
- **Negative:** iOS background notifications require PWA home screen installation — adds friction for iPhone users.
- **Negative:** Browser permission prompts have declining accept rates — requires thoughtful UX around when and how to ask.
- **Mitigation:** Permission prompt is shown only after a user has seen their first post in the feed — at the moment of highest motivation to opt in.
