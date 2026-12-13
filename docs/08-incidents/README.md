# Incident write-ups

<!-- nav:start -->
[Home](../../README.md) › 08 Incidents
<!-- nav:end -->

Real bugs from production and development, each written as **symptom → root cause → fix → prevention**. Every one ended up as a regression test or a design rule.

| # | Incident | Category |
|---|---|---|
| [001](001-dotted-usernames.md) | Dotted usernames corrupted face-off documents | Data modelling |
| [002](002-stale-count-overwrite.md) | Vote counts overwritten from a stale copy | Concurrency |
| [003](003-duplicate-vote-race.md) | Duplicate votes under concurrent requests | Concurrency |
| [004](004-faceoff-viewer-freeze.md) | 750 ms UI freeze opening the face-off viewer | Mobile performance |
| [005](005-instagram-app-id-config.md) | Wrong-length Instagram app id broke OAuth | Configuration |
| [006](006-moderation-fail-open.md) | Undecodable videos passed moderation | Safety |
| [007](007-stuck-job-trackers.md) | Upload jobs stuck in "processing" forever | Async reliability |
| [008](008-dm-session-inheritance.md) | A new DM inherited a finished session's category | State machines |
| [009](009-duplicate-leaderboard-snapshots.md) | A retry created duplicate leaderboard snapshots | Idempotency |
| [010](010-lost-result-notifications.md) | Results decided but never notified | Crash consistency |
