# Lambda: generate content (replay face-offs)

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Lambda: generate content (replay face-offs)
← [Lambda: face-off win check](faceoff-win-check.md)  ·  [Lambda: notification outbox replay](notification-outbox-replay.md) →
<!-- nav:end -->

Creates new face-offs from existing winners or losing entries so the feed has content to show. It supports two replay types.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/lambda-eventbridge-python-mongo-dark.svg">
  <img alt="Built with AWS Lambda, EventBridge, Python, MongoDB" src="../../../assets/stacks/lambda-eventbridge-python-mongo-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

A content generator for the feed. It reads completed face-offs, picks sources by featured hashtag and creates replay face-offs with their own win-check schedule.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/lambdas/generate-content/fit-1-dark.svg">
  <img alt="Diagram: Trigger event: type, replay_type → generate_content → Faceoff, content, sources, hashtags, tournaments → Event" src="../../../assets/pages/10-code/lambdas/generate-content/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/lambdas/generate-content/flow-dark.svg">
  <img alt="Step by step flow of Lambda: generate content (replay face-offs)" src="../../../assets/pages/10-code/lambdas/generate-content/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | The event carries `type` (default `video`) and `replay_type` (default `clash_of_crowns`). |
| 2 | `clash_of_crowns` takes winners of earlier face-offs; `redemption` takes the entries that lost. |
| 3 | For each selected source `create_faceoff_with_source` builds a face-off, `insert_faceoffs_content` stores it, and `schedule_win_check` arms the result check. |

</details>

## <img src="../../../assets/icons/arrow-left-right.svg" width="22" height="22" align="top"> Input and output

**Input**

`{ "type": "video" | "image", "replay_type": "clash_of_crowns" | "redemption" }`.

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- Invoked by hand or by a schedule configured outside the repository.

**Talks to**

- MongoDB (11 collections), EventBridge Scheduler, the winner-decider Lambda lookup, and `requests`.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/aws.svg" width="18" height="18"> | **boto3** | AWS SDK for Python | [Docs](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **certifi** | Trusted TLS certificates | [Docs](https://pypi.org/project/certifi/) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **PyMongo** | MongoDB driver for Python | [Docs](https://pymongo.readthedocs.io/) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **Requests** | HTTP client | [Docs](https://requests.readthedocs.io/) |

**Data it touches**

<img src="../../../assets/icons/mongodb-icon.svg" width="16" height="16"> `content_collection`, `faceoff_collection`, `faceoff_requests_collection`, `hashtags_collection`, `source_collection`, `tournament_collection`, `tournament_hashtag_collection`, `tournament_ref_collection`, `tournament_ref_temp_collection`, `user_faceoff_ref_collection`, `users_collection`

<details>
<summary><b>Environment variables</b> (names only)</summary>

`AWS_REGION`

</details>

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Reuse the normal pipeline.** Replay face-offs are ordinary face-offs, so voting, results and notifications work unchanged.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Voting durations follow the face-off lifecycle limits ([configuration files](../backend/config-files.md)).

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Behaviour on a missing source or a scheduler error is not handled specially in the code; the exception ends the invocation.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Connection and region from environment variables (names above only).

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** small (lines, 9 functions) and reuses the main pipeline.

**Weaknesses:** duplicates id and schedule helpers from other Lambdas; trigger and schedule are not recorded in the repository; the handler has a mutable default argument (`event = {}`).

<!-- related:start -->
---
## Related documents

**Core systems**
- [Media pipeline: upload → compress → moderate → serve](../../05-systems/media-pipeline.md)
- [Scheduling and the win check](../../05-systems/scheduling-and-win-check.md)
- [Real-time voting](../../05-systems/voting.md)

**Code reference**
- [Backend: configuration files and settings loader](../backend/config-files.md)
- [Lambdas: overview](README.md)
- [Lambda: face-off win check](faceoff-win-check.md)
- [Lambda: notification outbox replay](notification-outbox-replay.md)

<!-- related:end -->
