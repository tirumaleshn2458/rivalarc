# Lambda: face-off attempt cleanup

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Lambda: face-off attempt cleanup
← [Lambda: compress, validate and render (media and Instagram posts)](compress-validation.md)  ·  [Lambda: face-off win check](faceoff-win-check.md) →
<!-- nav:end -->

An AWS Lambda that deletes abandoned face-off creation attempts, so unfinished uploads never pile up.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/lambdas/faceoff-attempt-cleanup/stack-dark.svg">
  <img alt="Built with Python, AWS Lambda, Amazon S3 and MongoDB." src="../../../assets/pages/lambdas/faceoff-attempt-cleanup/stack-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/lambdas/faceoff-attempt-cleanup/facts-dark.svg">
  <img alt="At a glance: runs on a schedule or by hand, 12 hour retry window, default limit of 100 trackers per run, deletes from 5 collections and S3, returns a three-counter summary." src="../../../assets/pages/lambdas/faceoff-attempt-cleanup/facts-light.svg" width="100%">
</picture>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> The problem

When someone starts creating a face-off, the app opens a **creation attempt** and uploads media to S3. If the person never finishes, the upload and the half-made face-off stay behind. Left alone, these pile up. This Lambda finds the expired attempts and deletes what they left.

> [!NOTE]
> The trigger is configured outside this repository, so how often it runs is not recorded here.

## <img src="../../../assets/icons/book-open.svg" width="22" height="22" align="top"> Key terms

| Term | Meaning |
|---|---|
| **Creation attempt** | One try at creating a face-off. It has an attempt id and an expiry. The retry window is `12 hours`. |
| **Job tracker** | The record of an upload job. It lists the S3 objects that were uploaded and carries the cleanup flags. |
| `cleanup_required` | Flag on a tracker meaning its leftovers must be removed. |
| `cleanup_after` | Time after which the tracker is due. A time in the past means due. |
| **Unfinished status** | `initiated`, `processing`, `failed` or `rejected`. Only face-offs in these statuses are deleted. |

## <img src="../../../assets/icons/map.svg" width="22" height="22" align="top"> Where it fits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/lambdas/faceoff-attempt-cleanup/arch-dark.svg">
  <img alt="A scheduled or manual trigger invokes the Lambda. It reads and updates job trackers and deletes face-offs and related documents in MongoDB, deletes uploaded objects in S3, and returns a summary." src="../../../assets/pages/lambdas/faceoff-attempt-cleanup/arch-light.svg" width="100%">
</picture>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/lambdas/faceoff-attempt-cleanup/flow-dark.svg">
  <img alt="Invoked, read limit, select due trackers, check any are due. For each tracker: delete S3 uploads, find unfinished face-offs, delete them with related documents, mark tracker cleaned. Repeat while trackers remain, then return the summary." src="../../../assets/pages/lambdas/faceoff-attempt-cleanup/flow-light.svg" width="100%">
</picture>

| # | Step | What happens |
|:---:|---|---|
| 1 | **Invoked** | A schedule or a person starts the Lambda. The event may carry a `limit`. |
| 2 | **Read the limit** | The handler reads the optional `limit` from the event. Default `100`. |
| 3 | **Select due trackers** | `cleanup_expired_attempts` picks trackers flagged `cleanup_required` whose `cleanup_after` is in the past, up to the limit. |
| 4 | **Any trackers due?** | If none are due, it skips to the summary. |
| 5 | **Delete the uploads** | For each tracker, deletes the uploaded S3 objects it recorded. |
| 6 | **Find unfinished face-offs** | Finds face-offs of that attempt still `initiated`, `processing`, `failed` or `rejected`. |
| 7 | **Delete face-offs and related docs** | Deletes those face-offs with their request, user-reference and temporary tournament-reference documents. |
| 8 | **Mark tracker cleaned** | Marks the tracker as cleaned, then moves to the next one. When none are left, it goes to step 9. |
| 9 | **Return the summary** | Returns `cleaned_jobs`, `deleted_objects` and `deleted_faceoffs`. |

## <img src="../../../assets/icons/arrow-left-right.svg" width="22" height="22" align="top"> Input and output

**Input**

```json
{ "limit": 50 }
```

`limit` is optional. It is the most trackers one run will handle.

**Output.** A summary with three fields:

| Field | Meaning |
|---|---|
| `cleaned_jobs` | Trackers cleaned in this run |
| `deleted_objects` | S3 objects deleted |
| `deleted_faceoffs` | Face-offs deleted |

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it touches

| Data store | Holds | What this Lambda does |
|---|---|---|
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18" align="top"> `job_tracker_collection` | Upload job trackers | Read, then update |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18" align="top"> `faceoff_collection` | Face-offs | Delete unfinished ones |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18" align="top"> `faceoff_requests_collection` | Face-off requests | Delete |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18" align="top"> `user_faceoff_ref_collection` | User-to-face-off references | Delete |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18" align="top"> `tournament_ref_temp_collection` | Temporary tournament references | Delete |
| <img src="../../../assets/icons/aws-s3.svg" width="18" height="18" align="top"> Amazon S3 | Uploaded media objects | Delete |

| Library or service | Used for | Official documentation |
|---|---|---|
| <img src="../../../assets/icons/python.svg" width="18" height="18" align="top"> boto3 | AWS SDK for Python, used for S3 | [boto3 documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18" align="top"> PyMongo | MongoDB driver | [PyMongo documentation](https://pymongo.readthedocs.io/) |
| <img src="../../../assets/icons/shield-check.svg" width="18" height="18" align="top"> certifi | Trusted CA certificate bundle | [certifi on PyPI](https://pypi.org/project/certifi/) |
| <img src="../../../assets/icons/aws-lambda.svg" width="18" height="18" align="top"> AWS Lambda | Runs the handler | [Python handler](https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html) · [Environment variables](https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html) |
| <img src="../../../assets/icons/aws-s3.svg" width="18" height="18" align="top"> Amazon S3 | Stores the uploaded media | [Deleting objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-objects.html) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18" align="top"> MongoDB | Stores trackers, face-offs and references | [MongoDB documentation](https://www.mongodb.com/docs/) |

<details>
<summary>Configuration: environment variable names</summary>

| Name | Role |
|---|---|
| `MONGODB_URI` | Database connection |
| `MONGODB_DATABASE` | Database name |
| `MONGODB_TEST_URI` | Test-mode database connection |
| `MONGODB_TEST_DATABASE` | Test-mode database name |
| `SERVER_MODE` | Selects the server mode |

</details>

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

| Situation | Outcome |
|---|---|
| Face-off already went live | Not touched. Only unfinished statuses are removed. |
| Tracker's cleanup time has not come | Skipped until `cleanup_after` is in the past. |
| Large backlog | Bounded. `limit` caps the work per run so it cannot outlast the Lambda time. |

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

1. **Bound the work.** A `limit` per run means a big backlog cannot use up the Lambda's time. The next run continues where this one stopped.
2. **Delete only what is provably unfinished.** The status check is the safety net: a face-off that went live is never removed.
3. **Keep it small.** One file, two functions, one purpose. That makes it easy to reason about.
4. **Know the trade-offs.** The same cleanup logic also exists inside the media Lambda, and no deployment file is in the repository, so packaging and triggering are not recorded.

## <img src="../../../assets/icons/link.svg" width="22" height="22" align="top"> References

[AWS Lambda developer guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) · [Amazon S3 user guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) · [PyMongo](https://pymongo.readthedocs.io/) · [boto3](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)

Related: [ADR-003: AWS Lambda for heavy and time-based work](../../04-decisions/003-lambda-for-async-work.md) · [Media pipeline: upload → compress → moderate → serve](../../05-systems/media-pipeline.md) · [Incident 007: upload jobs stuck in "processing"](../../08-incidents/007-stuck-job-trackers.md) · [Lambda: compress, validate and render](#)

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-003: AWS Lambda for heavy and time-based work](../../04-decisions/003-lambda-for-async-work.md)

**Core systems**
- [Media pipeline: upload → compress → moderate → serve](../../05-systems/media-pipeline.md)

**Incidents**
- [007: Upload jobs stuck in "processing" forever](../../08-incidents/007-stuck-job-trackers.md)

**Code reference**
- [Backend: configuration files and settings loader](../backend/config-files.md)
- [Backend: face-offs, votes, comments, messages, stories and content retrieval](../backend/core-faceoffs-interactions-stories.md)
- [Lambdas: overview](README.md)
- [Lambda: compress, validate and render (media and Instagram posts)](compress-validation.md)
- [Lambda: face-off win check](faceoff-win-check.md)

<!-- related:end -->
