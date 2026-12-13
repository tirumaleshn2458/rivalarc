# Backend: face-offs, votes, comments, messages, stories and content retrieval

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Backend: face-offs, votes, comments, messages, stories and content retrieval
← [Backend: configuration files and settings loader](config-files.md)  ·  [Backend: cycle submission package (weekly entries)](cycle-submission-package.md) →
<!-- nav:end -->

The core product routes: creating and joining face-offs, retrieving feeds and single face-offs, voting, comments, follows, direct messages and stories.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/jwt-fastapi-lambda-s3-eventbridge-dark.svg">
  <img alt="Built with JWT, FastAPI, AWS Lambda, Amazon S3, EventBridge" src="../../../assets/stacks/jwt-fastapi-lambda-s3-eventbridge-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

Four sub-packages under `core`: `faceoffs` (creation), `services` (join, update, delete, retrieve, upload), `interactions` (users, votes, comments, messages, reports), `content` (feed retrieval and item shaping) and `stories`. The vote and win-check logic sits at the centre of the product ([voting](../../05-systems/voting.md)).

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/core-faceoffs-interactions-stories/fit-1-dark.svg">
  <img alt="Diagram: Mobile app → Create → Services: join, update, delete, retrieve → Interactions: votes, comments, follows, messa" src="../../../assets/pages/10-code/backend/core-faceoffs-interactions-stories/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

### Create

`create_new_faceoff` checks the creator's access (`enforce_create_faceoff_access`, cached for 300 seconds), validates declared media metadata, returns a signed upload target and an attempt id. After the client uploads, `finalize_new_faceoff` invokes the validation Lambda and records the face-off ([media pipeline](../../05-systems/media-pipeline.md)).

### Join and start voting

`createJoin`, `upload` and `deleteExit` in `services` handle joining, starting voting manually or automatically when a group is full (`checkAndStartGroupVoting`), and exiting or deleting a face-off. Starting voting arms the win-check schedule ([scheduling](../../05-systems/scheduling-and-win-check.md)).

### Vote

`post_vote` records a vote through the vote collection's unique `(faceoff_id, voted_by)` key, so a repeated tap is an upsert rather than a second vote ([incident 3](../../08-incidents/003-duplicate-vote-race.md)); `user_voted` and `vote_share` read back state.

### Comments and messages

Post, list, delete and report comments; send, receive and list direct messages with URL normalisation and a bounded page size.

### Retrieve

`contentRetrieval` serves feeds (home, hashtag, showcase, profile posts, saved, won) and tracks seen face-off ids per session (up to 2,000 tracked) so a feed does not repeat items; `contentForm` shapes each item for the client.

### Stories

Create a story URL, finalise, list the overview and a user's stack, mark seen, delete. Stories expire after 24 hours.

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- The mobile feed, create, vote, comment, profile and story screens; share links open faceoff and profile preview routes.

**Talks to**

- Internal packages imported: `authentication`, `config`, `connections`, `content`, `interactions`, `database`, `main`, `models`, `scheduled_tasks`, `services`, `status`, `verifications`
- MongoDB collections for faceoffs, votes, comments, messages, stories and users; S3 signed URLs; the media-validation Lambda; EventBridge Scheduler for the win check; the notification service for pushes.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **bson** | BSON types such as ObjectId | [Docs](https://pymongo.readthedocs.io/en/stable/api/bson/index.html) |
| <img src="../../../assets/icons/fastapi-icon.svg" width="18" height="18"> | **Starlette** | ASGI toolkit under FastAPI | [Docs](https://www.starlette.io/) |

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Derived counts, one source of truth.** Vote totals are derived from the vote documents ([ADR-006](../../04-decisions/006-derived-vote-totals.md)) after the [stale count incident](../../08-incidents/002-stale-count-overwrite.md).
- **Upload directly to storage.** The API never receives media bytes; it signs targets and later validates the stored object ([ADR-003](../../04-decisions/003-lambda-for-async-work.md)).
- **Access cache for creation.** The creation access check is cached for 300 seconds to keep the create screen fast.
- **Share links.** `open_faceoff_via_link` and `open_profile_via_link` build a public preview and a mobile redirect so a link works with or without the app.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Face-off limits are in [configuration files](config-files.md): image 25 MiB, video 250 MiB and 60 seconds, groups of up to 5, voting 1 to 7 days, entry 1 to 7 days, default duration 7 days. Stories expire after 24 hours and messages are retained 24 hours. Content retrieval is limited to 200/minute, follower lists to 60/minute.

| Constant | Value | Defined in |
|---|---|---|
| `FACE_OFF_CREATION_LOCKED_CODE` | `FACE_OFF_CREATION_LOCKED` | create |

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Upload never finishes: the attempt is cleaned up after the retry window by the cleanup Lambda ([faceoff attempt cleanup](../lambdas/faceoff-attempt-cleanup.md)).
- Validation rejects the media: the face-off is not created and the client is told why.
- Duplicate vote tap: no second vote is stored.
- Win check Lambda unreachable: the schedule retries ([scheduling](../../05-systems/scheduling-and-win-check.md)).

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- All write routes require a token; blocked and reported users are filtered in reads.
- Reports (user, face-off, comment) are stored for review ([moderation](../../05-systems/moderation.md)).
- Signed upload and view URLs are short-lived and never persisted.

## <img src="../../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Routes

86 route registrations. Auth `jwt` means the handler is wrapped in `jwt_required`; the rate-limit column is the limiter name or expression used on the handler. Collections are the collection variables the handler body touches directly.

| Method | Path | Auth | Rate limit | Collections | Defined in |
|---|---|---|---|---|---|
| POST | `/api/events/retrieve-faceoffs/v1` | jwt | `retrieve_all_profile_posts_rate_limit` | – | contentRetrieval |
| POST | `/api/retrieve-active-profile-faceoffs/v1` | jwt | `retrieve_all_profile_posts_rate_limit` | – | contentRetrieval |
| GET | `/api/retrieve-all-faceoffs` | jwt | `content_retrieval_rate_limit` | – | contentRetrieval |
| POST | `/api/retrieve-all-profile-faceoffs/v1` | jwt | `retrieve_all_profile_posts_rate_limit` | – | contentRetrieval |
| POST | `/api/retrieve-all-profile-posts` | jwt | `retrieve_all_profile_posts_rate_limit` | – | contentRetrieval |
| POST | `/api/retrieve-all-saved-faceoffs` | jwt | `retrieve_all_profile_posts_rate_limit` | – | contentRetrieval |
| POST | `/api/retrieve-all-selected-user-profile-posts` | jwt | `retrieve_all_profile_posts_rate_limit` | – | contentRetrieval |
| POST | `/api/retrieve-all-tournament-faceoffs` | jwt | `content_retrieval_rate_limit` | – | contentRetrieval |
| GET | `/api/retrieve-all-won-faceoffs` | jwt | `content_retrieval_rate_limit` | – | contentRetrieval |
| POST | `/api/retrieve-all-won-tournament-faceoffs` | jwt | `content_retrieval_rate_limit` | – | contentRetrieval |
| GET | `/api/retrieve-group-showcase-all-faceoffs` | jwt | `content_retrieval_rate_limit` | – | contentRetrieval |
| POST | `/api/retrieve-hashtag-all` | jwt | `content_retrieval_rate_limit` | – | contentRetrieval |
| GET | `/api/retrieve-image-faceoffs` | jwt | `content_retrieval_rate_limit` | – | contentRetrieval |
| POST | `/api/retrieve-live-hashtag-faceoffs/v1` | jwt | `content_retrieval_rate_limit` | – | contentRetrieval |
| GET | `/api/retrieve-showcase-all-faceoffs` | jwt | `content_retrieval_rate_limit` | – | contentRetrieval |
| GET | `/api/retrieve-showcase-image-faceoffs` | jwt | `content_retrieval_rate_limit` | – | contentRetrieval |
| GET | `/api/retrieve-showcase-video-faceoffs` | jwt | `content_retrieval_rate_limit` | – | contentRetrieval |
| GET | `/api/retrieve-video-faceoffs` | jwt | `content_retrieval_rate_limit` | – | contentRetrieval |
| POST | `/api/retrieve-won-hashtag-faceoffs/v1` | jwt | `content_retrieval_rate_limit` | – | contentRetrieval |
| GET | `/api/users/common-usernames` | jwt | `retrieve_all_profile_posts_rate_limit` | – | contentRetrieval |
| POST | `/api/faceoff/clan/entry/finish/v1` | jwt | `get_hashtags_rate_limit` | – | create |
| POST | `/api/faceoff/create/new/v1` | jwt | `get_hashtags_rate_limit` | – | create |
| POST | `/api/faceoff/entry/finalize` | jwt | `get_hashtags_rate_limit` | – | create |
| POST | `/api/faceoff/entry/url/init` | jwt | `get_hashtags_rate_limit` | – | create |
| POST | `/api/faceoff/event/entry/finish/v1` | jwt | `get_hashtags_rate_limit` | – | create |
| POST | `/api/faceoff/upload/track` | jwt | `'12/minute'` | – | create |
| POST | `/api/delete-comment` | jwt | `get_comments_rate_limit` | – | comments |
| POST | `/api/get-comments` | jwt | `get_comments_rate_limit` | – | comments |
| POST | `/api/post-comment` | jwt | `post_comments_rate_limit` | – | comments |
| POST | `/api/report-comment` | jwt | `get_comments_rate_limit` | – | comments |
| POST | `/api/fetch-received-messages/v1` | jwt | – | – | messages |
| POST | `/api/fetch-sent-messages/v1` | jwt | – | – | messages |
| POST | `/api/send-message/v1` | jwt | – | – | messages |
| POST,GET | `/api/report-faceoff` | jwt | `report_faceoff_rate_limit` | – | report |
| POST | `/api/block-user` | jwt | `report_user_rate_limit` | – | users |
| POST | `/api/fetch-followers/v1` | jwt | `get_followers_rate_limit` | – | users |
| POST | `/api/fetch-following/v1` | jwt | `get_followers_rate_limit` | – | users |
| POST | `/api/follow-user` | jwt | `follow_user_rate_limit` | – | users |
| GET | `/api/get-common-usernames` | jwt | – | – | users |
| POST | `/api/get-selected-user-followers` | jwt | `get_followers_rate_limit` | – | users |
| POST | `/api/get-selected-user-following` | jwt | `user_follow_check_rate_limit` | – | users |
| POST | `/api/get_followers_info` | jwt | `get_followers_rate_limit` | – | users |
| POST | `/api/get_following_info` | jwt | `get_following_rate_limit` | – | users |
| POST | `/api/remove-follower` | jwt | `follow_user_rate_limit` | – | users |
| POST | `/api/report-user` | jwt | `report_user_rate_limit` | – | users |
| POST,GET | `/api/retrieve-blocked-users` | jwt | `report_user_rate_limit` | – | users |
| POST | `/api/unblock-user` | jwt | `report_user_rate_limit` | – | users |
| POST | `/api/post_vote` | jwt | `post_vote_rate_limit` | – | votes |
| POST | `/api/post_vote/v2` | jwt | `post_vote_rate_limit` | – | votes |
| GET | `/api/get-profile-settings-info` | jwt | `saved_faceoffs_rate_limit` | – | check |
| POST | `/api/decline-faceoff-request` | jwt | `join_faceoff_page_rate_limit` | – | createJoin |
| POST | `/api/delete-faceoff` | jwt | `delete_faceoff_rate_limit` | – | deleteExit |
| POST | `/api/exit-faceoff` | jwt | `delete_faceoff_rate_limit` | – | deleteExit |
| POST | `/api/exit-image-faceoff` | jwt | `delete_faceoff_rate_limit` | – | deleteExit |
| POST | `/api/exit-video-faceoff` | jwt | `delete_faceoff_rate_limit` | – | deleteExit |
| POST | `/api/faceoff/join/get-details` | jwt | `get_faceoffs_rate_limit` | – | retrieve |
| POST | `/api/get-edit-faceoff-details` | jwt | `get_faceoffs_rate_limit` | – | retrieve |
| POST | `/api/get-faceoff-details` | jwt | `get_faceoffs_rate_limit` | – | retrieve |
| POST | `/api/get-join-faceoff-details` | jwt | `get_faceoffs_rate_limit` | – | retrieve |
| POST,GET | `/api/retrieve-faceoff-requests` | jwt | `get_faceoffs_rate_limit` | – | retrieve |
| POST,GET | `/api/retrieve-faceoff-requests-count` | jwt | `get_faceoffs_rate_limit` | – | retrieve |
| GET | `/app/update` | none | – | – | retrieve |
| GET | `/clan/{clan_name}` | none | – | – | retrieve |
| GET | `/event/{event_id}` | none | – | – | retrieve |
| GET | `/faceoff/{faceoff_id}` | none | – | – | retrieve |
| GET | `/get-highlights` | jwt | `get_faceoffs_rate_limit` | – | retrieve |
| GET | `/join/{faceoff_id}` | none | – | – | retrieve |
| GET | `/on-click/{redirect_link}` | none | – | – | retrieve |
| POST | `/public/faceoff-preview` | none | `get_faceoffs_rate_limit` | – | retrieve |
| GET | `/tournament/{featured_hashtag}` | none | – | – | retrieve |
| GET | `/user/{username}` | none | – | – | retrieve |
| POST | `/api/faceoff/update-view-count` | jwt | `update_faceoff_join_access_rate_limit` | – | update |
| POST | `/api/save-faceoffs` | jwt | `save_faceoffs_rate_limit` | – | update |
| POST | `/api/v1/edit-faceoff-details` | jwt | `update_faceoff_join_access_rate_limit` | – | update |
| POST | `/api/v1/fetch-lwl` | jwt | `update_faceoff_join_access_rate_limit` | – | update |
| POST | `/api/s3/generate_signed_url` | jwt | `upload_media_rate_limit` | – | upload |
| POST | `/api/source/start-voting-faceoff` | jwt | `upload_media_rate_limit` | – | upload |
| POST | `/api/source/upload-clan-banner` | jwt | `upload_media_rate_limit` | – | upload |
| POST | `/api/upload-profile-picture` | jwt | `upload_media_rate_limit` | – | upload |
| GET | `/api/stories/create/url/init` | jwt | `get_hashtags_rate_limit` | – | upload |
| POST | `/api/stories/delete` | jwt | `get_hashtags_rate_limit` | – | upload |
| POST | `/api/stories/finalize` | jwt | `get_hashtags_rate_limit` | – | upload |
| GET | `/api/stories/overview` | jwt | `get_hashtags_rate_limit` | – | upload |
| POST | `/api/stories/seen` | jwt | `get_hashtags_rate_limit` | – | upload |
| GET | `/api/stories/stack` | jwt | `get_hashtags_rate_limit` | – | upload |
| GET | `/api/stories/user/{posted_by}` | jwt | `get_hashtags_rate_limit` | – | upload |

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** the vote path is idempotent by construction; feeds de-duplicate per session; creation validates metadata before issuing an upload target.

**Weaknesses:** several handler names are defined more than once in create, users and update, and contentRetrieval and retrieve mix query building with response shaping. Empty placeholder files remain in `stories/` and `services/`.

<!-- related:start -->
---
## Related documents

**Architecture and data**
- [Database schema (MongoDB)](../../02-data/database-schema.md)
- [API reference](../../03-api/api-reference.md)

**Decisions**
- [ADR-003: AWS Lambda for heavy and time-based work](../../04-decisions/003-lambda-for-async-work.md)
- [ADR-006: Vote totals are derived, never incremented](../../04-decisions/006-derived-vote-totals.md)

**Core systems**
- [Media pipeline: upload → compress → moderate → serve](../../05-systems/media-pipeline.md)
- [Content moderation](../../05-systems/moderation.md)
- [Notifications](../../05-systems/notifications.md)
- [Scheduling and the win check](../../05-systems/scheduling-and-win-check.md)
- [Real-time voting](../../05-systems/voting.md)

**Incidents**
- [002: Vote counts overwritten from a stale copy](../../08-incidents/002-stale-count-overwrite.md)
- [003: Duplicate votes under concurrent requests](../../08-incidents/003-duplicate-vote-race.md)
- [004: ~750 ms UI freeze opening the face-off viewer](../../08-incidents/004-faceoff-viewer-freeze.md)

**Code reference**
- [Backend: configuration files and settings loader](config-files.md)
- [Backend: cycle submission package (weekly entries)](cycle-submission-package.md)
- [Lambda: face-off attempt cleanup](../lambdas/faceoff-attempt-cleanup.md)

<!-- related:end -->
