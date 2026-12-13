# Lambda: account operations

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Lambda: account operations
← [Lambdas: overview](README.md)  ·  [Lambda: compress, validate and render (media and Instagram posts)](compress-validation.md) →
<!-- nav:end -->

Cleans up and permanently deletes accounts. It runs the heavy, many-collection work of deactivation cleanup and of permanent deletion after the grace period, outside the API request.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/lambda-mongo-python-eventbridge-s3-dark.svg">
  <img alt="Built with AWS Lambda, MongoDB, Python, EventBridge, Amazon S3" src="../../../assets/stacks/lambda-mongo-python-eventbridge-s3-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

The API starts account deactivation and deletion ([services](../backend/services.md)) and schedules the permanent deletion through EventBridge Scheduler ([scheduling helpers](../backend/scheduled-tasks.md)). This Lambda does the cleanup so a request never waits on dozens of collections and S3 deletes.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/lambdas/account-operations/fit-1-dark.svg">
  <img alt="Diagram: API: accountHandle → account_operations Lambda → EventBridge Scheduler: one-shot after grace period → MongoDB:" src="../../../assets/pages/10-code/lambdas/account-operations/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/lambdas/account-operations/flow-dark.svg">
  <img alt="Step by step flow of Lambda: account operations" src="../../../assets/pages/10-code/lambdas/account-operations/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | `parse_event` reads the payload: `operation`, `user_id`, `username`. |
| 2 | Dispatch (below). Unknown operations return a failure payload with `unsupported_operation`. |
| 3 | **Deactivation cleanup** (`run_deactivation_cleanup`): looks the user up, and refuses with `active_tournament_entry` when the user is in an ongoing tournament. Otherwise it marks the deactivation state, then cleans tournament entries, face-off requests, face-offs, user activity, relations and profile media, and finalises the state. For a creator account whose deletion is only a deactivation (restorable for 30 days) it changes nothing and just finalises the state. |
| 4 | **Permanent delete** (`permanently_delete_user`): deletes face-offs and their media (`delete_full_faceoff`, `safe_delete_s3_object`, with the bucket guessed from the file name), deletes the user's documents across collections, anonymises finalized Instagram creator face-offs (`anonymize_finalized_instagram_creator_faceoffs`) and records the deleted creator identity (`record_deleted_creator_identity`). |
| 5 | **Due accounts**: `permanent_delete_due_accounts` finds accounts past the grace period and deletes them. |
| 6 | Each step logs a structured line (`log_struct`) and the result is a summary payload. |

</details>

## <img src="../../../assets/icons/arrow-left-right.svg" width="22" height="22" align="top"> Input and output

**Input**

| Trigger value | Meaning | Handler |
|---|---|---|
| `operation = deactivate_account` | Clean up after a deactivation | `run_deactivation_cleanup` |
| `operation = delete_account_deactivation_cleanup` | Same cleanup, called from the deletion flow | `run_deactivation_cleanup` |
| `operation = permanent_delete_account` | Delete one user permanently | `permanently_delete_user` |
| `operation = permanent_delete_due_accounts` | Delete every account past the grace period | `permanent_delete_due_accounts` |

Image: built from `public.ecr.aws/lambda/python:3.12` with `boto3`, `certifi` and `pymongo`; handler `lambda_function.lambda_handler`.

**Output**

Returns a failure payload with `unsupported_operation`.

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- The API's account handling code (direct invoke) and a one-shot EventBridge schedule created when an account is deleted.

**Talks to**

- MongoDB, S3 (four storage buckets, named by environment variables), no other cloud service.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/aws.svg" width="18" height="18"> | **boto3** | AWS SDK for Python | [Docs](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **bson** | BSON types such as ObjectId | [Docs](https://pymongo.readthedocs.io/en/stable/api/bson/index.html) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **certifi** | Trusted TLS certificates | [Docs](https://pypi.org/project/certifi/) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **PyMongo** | MongoDB driver for Python | [Docs](https://pymongo.readthedocs.io/) |

**Data it touches**

<img src="../../../assets/icons/mongodb-icon.svg" width="16" height="16"> `accepted_faceoff_requests_collection`, `active_tournament_users_collection`, `arccoins_redeem_collection`, `cycle_entries_collection`, `block_collection`, `comments_collection`, `connection_collection`, `declined_faceoff_requests_collection`, `deleted_creator_identities_collection`, `eligible_faceoffs_ref_collection`, `events_collection`, `events_consent_collection`, `faceoff_collection`, `faceoff_requests_collection`, `messages_collection`, `notification_ledger_collection`, `notifications_collection`, `outbox_collection`, `report_faceoff_collection`, `report_user_collection`, `reward_collection`, `saved_faceoffs_collection`, `searches_collection`, `stories_collection`, `tournament_ref_collection`, `tournament_ref_temp_collection`, `tournaments_collection`, `user_faceoff_ref_collection`, `users_collection`, `votes_collection`, `won_faceoff_ref_collection`

<details>
<summary><b>Environment variables</b> (names only)</summary>

`AWS_REGION`, `COVER_PICTURES_BUCKET`, `IMAGE_STORAGE_BUCKET`, `MONGODB_DATABASE`, `MONGODB_PRODUCTION_TESTING_DATABASE`, `MONGODB_TEST_DATABASE`, `MONGODB_TEST_URI`, `MONGODB_URI`, `PROFILE_PICTURES_BUCKET`, `SERVER_MODE`, `VIDEO_STORAGE_BUCKET`

</details>

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Safe helpers everywhere.** `safe_delete_many`, `safe_update_one`, `safe_update_many` and `safe_delete_s3_object` swallow and log individual failures so one bad document does not stop the rest, which makes a re-run finish the job.
- **Permanent delete of a missing user is a success** (it returns an empty summary), so the scheduled call is idempotent.
- **Anonymise instead of delete where history matters.** Finished Instagram creator face-offs are anonymised so other participants' history stays intact.
- **Identity record.** For a creator with an Instagram identity, the provider account id, the former username and the deleted user id are written to a deleted-identities collection.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

The grace period is 30 days ([configuration files](../backend/config-files.md)). Function timeout and memory are set on the deployed function and are not recorded in the repository.

| Constant | Value | Defined in |
|---|---|---|
| `ACCOUNT_STATUS_ACTIVE` | `active` | lambda function |
| `ACCOUNT_STATUS_DEACTIVATION_PENDING` | `deactivation_pending` | lambda function |
| `ACCOUNT_STATUS_DEACTIVATED` | `deactivated` | lambda function |
| `ACCOUNT_STATUS_SCHEDULED_DELETE` | `scheduled_delete` | lambda function |
| `ACCOUNT_STATUS_DELETE_PROCESSING` | `delete_processing` | lambda function |
| `ACCOUNT_STATUS_DELETED` | `deleted` | lambda function |
| `DEACTIVATION_STAGE_PENDING` | `pending` | lambda function |
| `DEACTIVATION_STAGE_STARTED` | `started` | lambda function |
| `DEACTIVATION_STAGE_COMPLETED` | `completed` | lambda function |

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Partial failure: individual deletes are logged and skipped, the summary reports what happened, and the next run repeats the remaining work.
- Missing user: deactivation returns `user_not_found`; permanent delete of a missing user returns success with an empty summary.
- User in an ongoing tournament: refused with `active_tournament_entry`.
- Unsupported operation: failure payload.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Handles personal data deletion; the deletion rules are described in [privacy](../../06-integrations-security/privacy-data-handling.md).
- Connection string, region and bucket names come from environment variables listed above; none is recorded here.

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** one place owns deletion; idempotent; per-step logging.

**Weaknesses:** one 805-line file with 35 functions; the list of collections to clean must be kept in step with the schema by hand, so a new collection can be missed; test and production database modes are chosen by environment variables, which is easy to misconfigure.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-003: AWS Lambda for heavy and time-based work](../../04-decisions/003-lambda-for-async-work.md)

**Core systems**
- [Scheduling and the win check](../../05-systems/scheduling-and-win-check.md)

**Integrations and security**
- [Auth and security model](../../06-integrations-security/auth-security.md)
- [Privacy and data handling](../../06-integrations-security/privacy-data-handling.md)

**Code reference**
- [Backend: configuration files and settings loader](../backend/config-files.md)
- [Backend: scheduling helpers (EventBridge Scheduler clients)](../backend/scheduled-tasks.md)
- [Backend: shared services (notifications, mail, cache, leaderboard, account lifecycle)](../backend/services.md)
- [Lambdas: overview](README.md)
- [Lambda: compress, validate and render (media and Instagram posts)](compress-validation.md)
- [Map 4: integrations](../maps/4-integrations.md)
- [Route logic: deactivate, delete and restore an account](../routes/account-lifecycle.md)

<!-- related:end -->
