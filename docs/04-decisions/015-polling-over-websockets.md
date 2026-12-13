# ADR-015: Poll for live counts instead of WebSockets

<!-- nav:start -->
[Home](../../README.md) › [04 Decisions](README.md) › ADR-015: Poll for live counts instead of WebSockets
← [ADR-014: Weekly submission cycles with blind category matching](014-weekly-cycles-blind-matching.md)  ·  [ADR-016: Instagram publishing as a leased, resumable state machine](016-resumable-publish-state-machine.md) →
<!-- nav:end -->

**Status:** Accepted · **Area:** Real-time updates

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Polling model**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/04-decisions/015-polling-over-websockets/ataglanc-1-dark.svg">
  <img alt="Diagram: App → API → MongoDB" src="../../assets/pages/04-decisions/015-polling-over-websockets/ataglanc-1-light.svg" width="100%">
</picture>

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Context

Vote counts change over a **7-day window**. Instant updates are nice to have; they are not critical. A fan who votes sees their own change immediately (it's their own write); other people's votes can arrive on the next refresh without harming the experience.

## Options

| Option | For | Against |
|---|---|---|
| **WebSockets / Socket.IO** | Instant updates | Connection management, sticky sessions or a pub/sub backplane, fan-out cost, reconnect logic, battery cost on mobile |
| **Server-sent events** | Simpler than sockets | Still long-lived connections behind Cloudflare and nginx |
| **Polling / refetch** | Stateless; works with the existing cache and CDN | Counts are as fresh as the last fetch |

## <img src="../../assets/icons/scale.svg" width="22" height="22" align="top"> Decision

**No WebSocket layer in production.** The app refetches through **TanStack Query** when screens load, refocus or refresh. (`socket.io-client` is in the manifest but unused.)

Percentages are computed **server-side** using the **largest-remainder method**, so they always sum to exactly 100 and every client shows the same numbers.

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> Consequences

**Positive**
- No connection management, sticky sessions or fan-out infrastructure.
- Works naturally with single-host hosting ([ADR-012](012-single-docker-host.md)).
- Leaderboards are cached snapshots, which suit polling.

**Negative**
- Counts are as fresh as the last fetch.
- A socket module and a `socket.io-client` dependency exist from earlier experiments but aren't used (flagged for removal in the [roadmap](../09-product/roadmap-and-open-problems.md)).

## Revisit when

A live event format (minutes-long, high-engagement face-offs) makes second-by-second counts part of the product.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-012: A single Docker host behind nginx and Cloudflare](012-single-docker-host.md)

**Core systems**
- [Caching and Redis](../05-systems/caching.md)
- [Leaderboards](../05-systems/leaderboard.md)
- [Mobile app (iOS + Android)](../05-systems/mobile-app.md)
- [Real-time voting](../05-systems/voting.md)

**Product**
- [Roadmap and open problems](../09-product/roadmap-and-open-problems.md)

**Code reference**
- [Backend: application bootstrap and connection clients](../10-code/backend/app-bootstrap.md)
- [Mobile: native Android project](../10-code/mobile/native-android.md)
- [Mobile: native iOS project](../10-code/mobile/native-ios.md)
- [Mobile: navigation, routes and deep links](../10-code/mobile/navigation.md)
- [Mobile: screens by feature group](../10-code/mobile/screens.md)
- [Mobile: state, query cache and push setup](../10-code/mobile/state-and-cache.md)
- [Web: marketing home, rankings, showcase and legal pages](../10-code/web/static-pages.md)

<!-- related:end -->
