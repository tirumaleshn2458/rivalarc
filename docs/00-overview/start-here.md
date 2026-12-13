# Start here

<!-- nav:start -->
[Home](../../README.md) › [00 Overview](README.md) › Start here
<!-- nav:end -->

A guided way into the documentation, for people who want to learn how a platform like this is built.

## <img src="../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> The product in one minute

Creators enter weekly contests in a category. The platform matches each entry blind against another creator in the same category. Fans vote, a scheduled job decides the winner, and the result is posted to Instagram and the app.

Four things make it hard to build, and the docs are organised around them:

| Hard part | Why it is hard | Where it is explained |
|---|---|---|
| **Trustworthy votes** | Concurrent requests, changing votes, and totals that must never drift | [Voting](../05-systems/voting.md) |
| **Fair matching** | Blind pairing, no self-matches, no double claims | [Submission cycles](../05-systems/submission-cycles.md) |
| **Time-based work** | Contests must close and decide on time, once | [Scheduling and the win check](../05-systems/scheduling-and-win-check.md) |
| **Safe media** | Uploads must be transcoded and moderated before anyone sees them | [Media pipeline](../05-systems/media-pipeline.md) · [Moderation](../05-systems/moderation.md) |

## <img src="../../assets/icons/workflow.svg" width="22" height="22" align="top"> A reading order that builds up

| Step | Read | You will learn |
|---|---|---|
| 1 | [Architecture](../01-architecture/system-architecture.md) | The parts and how they talk |
| 2 | [Sequence diagrams](../01-architecture/sequence-diagrams.md) | The main journeys from tap to result |
| 3 | [Data model](../02-data/database-schema.md) | What is stored, and why it is shaped that way |
| 4 | [Core systems](../05-systems/README.md) | One system at a time, each with its flow |
| 5 | [Decisions](../04-decisions/README.md) | The alternatives that were weighed and rejected |
| 6 | [Incidents](../08-incidents/README.md) | What broke, why, and what changed |
| 7 | [Code reference](../10-code/README.md) | Every part in detail: purpose, flow, connections, libraries |

## <img src="../../assets/icons/book-open.svg" width="22" height="22" align="top"> How every code page is laid out

Each page in the [code reference](../10-code/README.md) answers the same questions in the same order, so you can scan any of them quickly.

| Section | Answers |
|---|---|
| **Why it exists and where it fits** | What problem it solves and what it touches |
| **How it works** | The steps from trigger to result, as a diagram and a table |
| **Input and output** | What goes in and what comes out |
| **What it connects to** | Who calls it, what it calls, and the libraries it relies on, with links to their official documentation |
| **Design choices** | Why it was built this way |
| **What can go wrong** | The failure cases and how they are handled |
| **What to learn from it** | The strengths, the weaknesses and the takeaway |

In diagrams, the logo on a step shows the technology involved. Dashed boxes are decisions. Terms are explained in the [glossary](../../GLOSSARY.md).
