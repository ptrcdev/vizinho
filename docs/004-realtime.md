# ADR 004 — Real-Time Layer: WebSockets over Polling or SSE

**Status:** Accepted  
**Date:** March 2026  
**Author:** Patrícia Almeida

---

## Context

Vizinho's feed needs to update in real time when new posts are created nearby. A resident who has the app open should see a noise alert appear instantly, not on the next page refresh. Three approaches were evaluated:

1. **HTTP polling** (client requests `/posts` on a timer)
2. **Server-Sent Events (SSE)** (server pushes events over a persistent HTTP connection)
3. **WebSockets** (full-duplex persistent connection)

---

## Decision

**WebSockets via NestJS `@WebSocketGateway` (Socket.IO transport).**

---

## Reasons

### Against polling
Polling is simple to implement but:
- Creates unnecessary load — most poll requests return no new data
- Minimum latency is bounded by the poll interval (e.g. 5s polling = up to 5s delay)
- Does not scale well — N connected users = N requests per interval regardless of activity

### Against SSE
SSE is a good fit for one-directional server-to-client streams and has simpler infrastructure requirements than WebSockets (works over HTTP/1.1, no upgrade handshake). However:

- Vizinho's WebSocket connection also needs to carry client-to-server events (joining a neighbourhood room on connect)
- SSE connections are limited to 6 per domain in HTTP/1.1 (resolved in HTTP/2, but adds infrastructure dependency)
- NestJS has first-class WebSocket support; adding SSE would require a custom implementation

### For WebSockets
- Full-duplex connection handles both the `join` event (client → server) and `post:created` broadcast (server → client) on a single connection
- NestJS `@WebSocketGateway` with Socket.IO provides room-based broadcasting out of the box — each neighbourhood is a room, posts are broadcast to `neighbourhood:{id}` room with no per-user fan-out logic required
- Socket.IO handles reconnection, fallback transports, and connection state automatically
- Scales horizontally via Redis adapter (`@socket.io/redis-adapter`) — multiple API instances share room state through Redis pub/sub

---

## Room Architecture

```
Neighbourhood room: `neighbourhood:{neighbourhoodId}`
  └── All verified members of that neighbourhood are subscribed on connect

On post creation:
  server.to(`neighbourhood:{id}`).emit('post:created', post)
  -- Delivered to all connected members of that neighbourhood
  -- Client-side filters by user's radius preference
```

Radius filtering happens on the client after receiving the broadcast. This is a deliberate trade-off: broadcasting to the neighbourhood room is simpler than maintaining per-user filtered subscriptions server-side. The post payload is small (~500 bytes), so the over-delivery cost is negligible at v1 scale.

---

## Consequences

- **Positive:** Real-time feed updates with sub-100ms latency.
- **Positive:** Room-based broadcasting is simple and scales horizontally with Redis adapter.
- **Positive:** Single connection handles all real-time interactions.
- **Negative:** WebSocket connections consume a file descriptor on the server — connection limits must be monitored under load.
- **Negative:** Socket.IO adds ~40KB to the client bundle — acceptable for a PWA but worth noting.
- **Future:** At higher scale, consider moving the WebSocket gateway to a dedicated service and using Redis pub/sub as the inter-service event bus.
