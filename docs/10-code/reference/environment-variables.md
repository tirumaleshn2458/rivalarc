# Environment variables: names and who reads them

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Environment variables: names and who reads them
← [Dependency inventory](dependencies.md)  ·  [Route index: all 305 HTTP routes](route-index.md) →
<!-- nav:end -->

Names only, never values. 146 variable names are read by the in-scope backend, the Lambdas, the deploy files and the configuration guide.

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Purpose and place

Use this page to see what a deployment must define, and which part reads each name. Real values live in a secrets store; see the [configuration files](../backend/config-files.md) and [deployment](../deploy/docker-and-deploy.md) pages.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/reference/environment-variables/purposea-1-dark.svg">
  <img alt="Diagram: Secrets store / .env → Backend → Lambda functions → Deploy script" src="../../../assets/pages/10-code/reference/environment-variables/purposea-1-light.svg" width="100%">
</picture>

## Summary

| Group | Names |
|---|---|
| AWS and storage | 28 |
| Authentication and sessions | 11 |
| Database and cache | 14 |
| Instagram and Meta | 40 |
| Limits and tuning | 3 |
| Other | 13 |
| Push and mail | 11 |
| Server and deployment | 26 |

## AWS and storage

| Name | Read by |
|---|---|
| `ACCOUNT_OPERATIONS_LAMBDA_NAME` | CONFIG.md, backend |
| `AWS_ACCESS_KEY_ID` | CONFIG.md, backend, deploy |
| `AWS_AUTH_MODE` | backend, deploy |
| `AWS_REGION` | CONFIG.md, backend, lambda:account_operations, lambda:faceoff_win_check, lambda:generate_content, lambda:tournament_handle |
| `AWS_SECRET_ACCESS_KEY` | CONFIG.md, backend, deploy |
| `COVER_PICTURES_BUCKET` | CONFIG.md, backend, lambda:account_operations |
| `FACEBOOK_PUBLISH_APP_SECRET` | backend |
| `FACEOFF_WINNER_LAMBDA_NAME` | CONFIG.md, backend |
| `IG_LEADERBOARD_LAMBDA_ARN` | lambda:tournament_handle |
| `IG_OVERALL_LEADERBOARD_LAMBDA_ARN` | lambda:tournament_handle |
| `IG_REPLAY_WEBHOOK_SECRET` | backend |
| `IG_WEBHOOK_ADDITIONAL_APP_SECRETS` | backend |
| `IMAGE_STORAGE_BUCKET` | CONFIG.md, backend, lambda:account_operations |
| `INSTAGRAM_APP_SECRET` | CONFIG.md, backend |
| `INSTAGRAM_DEV_APP_SECRET` | backend |
| `LEADERBOARD_GITHUB_PAT_SECRET_NAME` | lambda:tournament_handle |
| `MEDIA_COMPRESSOR_LAMBDA_ARN` | lambda:tournament_handle |
| `MEDIA_COMPRESSOR_LAMBDA_NAME` | CONFIG.md, backend, lambda:tournament_handle |
| `PROFILE_PICTURES_BUCKET` | CONFIG.md, backend, lambda:account_operations |
| `S3_BUCKET` | CONFIG.md, backend |
| `S3_LOG_PREFIX` | CONFIG.md, backend |
| `SCHEDULER_INVOKE_ROLE_ARN` | lambda:compress-validation, lambda:faceoff_win_check, lambda:tournament_handle |
| `SCHEDULER_ROLE_ARN` | CONFIG.md, backend |
| `TOURNAMENT_HANDLER_LAMBDA_NAME` | CONFIG.md, backend |
| `TOURNAMENT_ROUND_LAMBDA_ARN` | lambda:tournament_handle |
| `VIDEO_STORAGE_BUCKET` | CONFIG.md, backend, lambda:account_operations |
| `WINNER_DECIDER_LAMBDA` | lambda:faceoff_win_check |
| `WINNER_DECIDER_LAMBDA_ARN` | lambda:compress-validation, lambda:faceoff_win_check, lambda:tournament_handle |

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Authentication and sessions

| Name | Read by |
|---|---|
| `APPLE_EXTRA_AUDIENCES` | CONFIG.md, backend |
| `GOOGLE_CLIENT_ID` | CONFIG.md, backend |
| `GOOGLE_EXTRA_CLIENT_IDS` | CONFIG.md, backend |
| `JWT_REFRESH_SECRET_KEY` | CONFIG.md, backend |
| `JWT_SECRET_KEY` | CONFIG.md, backend |
| `LEADERBOARD_REFRESH_DAY_OF_WEEK` | backend |
| `LEADERBOARD_REFRESH_HOUR` | backend |
| `LEADERBOARD_REFRESH_MINUTE` | backend |
| `LEADERBOARD_REFRESH_TIMEZONE` | backend |
| `SESSION_HTTPS_ONLY` | CONFIG.md, backend |
| `SESSION_SECRET_KEY` | CONFIG.md, backend |

## Database and cache

| Name | Read by |
|---|---|
| `MONGODB_DATABASE` | CONFIG.md, lambda:account_operations, lambda:compress-validation, lambda:faceoff_attempt_cleanup, lambda:faceoff_win_check, lambda:notification_outbox_replay, lambda:tournament_handle |
| `MONGODB_PRODUCTION_TESTING_DATABASE` | lambda:account_operations, lambda:compress-validation, lambda:faceoff_win_check, lambda:tournament_handle |
| `MONGODB_TEST_DATABASE` | CONFIG.md, backend, lambda:account_operations, lambda:compress-validation, lambda:faceoff_attempt_cleanup, lambda:faceoff_win_check, lambda:notification_outbox_replay, lambda:tournament_handle |
| `MONGODB_TEST_URI` | CONFIG.md, backend, deploy, lambda:account_operations, lambda:compress-validation, lambda:faceoff_attempt_cleanup, lambda:faceoff_win_check, lambda:notification_outbox_replay, lambda:tournament_handle |
| `MONGODB_URI` | CONFIG.md, deploy, lambda:account_operations, lambda:compress-validation, lambda:faceoff_attempt_cleanup, lambda:faceoff_win_check, lambda:notification_outbox_replay, lambda:tournament_handle |
| `MONGO_TEST_DATABASE` | backend |
| `MONGO_TEST_URI` | backend, deploy |
| `MONGO_URI` | deploy |
| `REDIS_DB_NUMBER` | CONFIG.md, backend |
| `REDIS_ENDPOINT` | CONFIG.md, backend, deploy |
| `REDIS_ENDPOINT_TEST` | CONFIG.md |
| `REDIS_KEY_PREFIX` | backend, deploy |
| `REDIS_PORT` | CONFIG.md, backend |
| `REDIS_URL` | backend, deploy |

## Instagram and Meta

| Name | Read by |
|---|---|
| `FACEBOOK_PUBLISH_APP_ID` | backend |
| `IG_CHROMIUM_ARGS` | lambda:compress-validation |
| `IG_CHROMIUM_PATH` | lambda:compress-validation |
| `IG_DM_CLOUDWATCH_ALARM_SNS_ARN` | backend |
| `IG_DM_CLOUDWATCH_METRICS_ENABLED` | backend |
| `IG_DM_INTAKE_ENABLED` | backend |
| `IG_DM_INTAKE_SHADOW` | backend |
| `IG_FACEOFF_FONT_DIR` | lambda:compress-validation |
| `IG_FACEOFF_FONT_PATH` | lambda:compress-validation |
| `IG_GRAPH_VERSION` | backend |
| `IG_INTERNAL_API_BASE_URL` | lambda:compress-validation |
| `IG_OVERALL_LEADERBOARD_CAPTION` | lambda:compress-validation |
| `IG_OVERALL_LEADERBOARD_ENABLED` | lambda:compress-validation |
| `IG_OVERALL_LEADERBOARD_PUBLISH_ENABLED` | lambda:tournament_handle |
| `IG_OVERALL_LEADERBOARD_TOP_N` | lambda:compress-validation |
| `IG_POLL_ATTACHMENT_ENABLED` | lambda:compress-validation |
| `IG_PUBLISH_HOST` | backend |
| `IG_PUBLISH_REQUEST_TIMEOUT_SECONDS` | backend |
| `IG_TEMPLATE_RENDERER` | lambda:compress-validation |
| `IG_VIDEO_SLIDES_ENABLED` | lambda:compress-validation |
| `IG_WEBHOOK_ADDITIONAL_VERIFY_TOKENS` | backend |
| `IG_WEBHOOK_SWEEP_SECONDS` | backend |
| `IG_WEEKLY_LEADERBOARD_CAPTION` | lambda:compress-validation |
| `IG_WEEKLY_LEADERBOARD_ENABLED` | lambda:compress-validation |
| `IG_WEEKLY_LEADERBOARD_PUBLISH_ENABLED` | lambda:tournament_handle |
| `IG_WEEKLY_LEADERBOARD_TOP_N` | lambda:compress-validation |
| `INSTAGRAM_APP_CALLBACK_URI` | CONFIG.md, backend |
| `INSTAGRAM_APP_ID` | CONFIG.md, backend |
| `INSTAGRAM_‹CYCLE›_CYCLE_DAYS` | lambda:tournament_handle |
| `INSTAGRAM_‹CYCLE›_MODE_ENABLED` | backend |
| `INSTAGRAM_DEV_APP_ID` | backend |
| `INSTAGRAM_DEV_REDIRECT_URI` | backend |
| `INSTAGRAM_DEV_WEBHOOK_VERIFY_TOKEN` | backend |
| `INSTAGRAM_LOGIN_ENABLED` | CONFIG.md, backend |
| `INSTAGRAM_REDIRECT_URI` | CONFIG.md, backend |
| `INSTAGRAM_WEBHOOK_VERIFY_TOKEN` | CONFIG.md, backend |
| `INSTAGRAM_WEB_ALLOWED_ORIGINS` | CONFIG.md, backend |
| `INSTAGRAM_WEB_EXTRA_RETURN_URLS` | CONFIG.md, backend |
| `INSTAGRAM_WEB_SUBMISSION_URL` | CONFIG.md, backend |
| `META_GRAPH_VERSION` | lambda:compress-validation, lambda:faceoff_win_check |

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and tuning

| Name | Read by |
|---|---|
| `ROUND_LOCK_STALE_MINUTES` | lambda:tournament_handle |
| `TOURNAMENT_RECONCILE_INTERVAL_MINUTES` | lambda:tournament_handle |
| `WEEKLY_LEADERBOARD_WINDOW_DAYS` | lambda:tournament_handle |

## Other

| Name | Read by |
|---|---|
| `CHECK_ONLY` | deploy |
| `ENV_FILE` | deploy |
| `LEADERBOARD_GITHUB_PAT` | lambda:tournament_handle |
| `LEADERBOARD_SAMPLE_DATA` | backend |
| `NATIVE_‹CYCLE›_MODE_ENABLED` | backend |
| `NATIVE_MODE_ENABLED` | backend |
| `PULL_ON_UP` | deploy |
| `RIVALARC_RUNTIME` | backend |
| `ROOT_DIR` | deploy |
| `STATE_DIR` | deploy |
| `TEMPLATE_DIR` | CONFIG.md, backend |
| `TOURNAMENT_DEBUG` | lambda:tournament_handle |
| `UPSTREAM_HOST` | deploy |

## Push and mail

| Name | Read by |
|---|---|
| `ACCOUNT_EMAIL_ADDRESS` | CONFIG.md, backend |
| `MAIL_LOGIN` | CONFIG.md, backend |
| `MAIL_PASSWORD` | CONFIG.md, backend |
| `MAIL_PROVIDER` | CONFIG.md |
| `ONESIGNAL_API_KEY` | CONFIG.md, backend, lambda:compress-validation, lambda:faceoff_win_check, lambda:notification_outbox_replay, lambda:tournament_handle |
| `ONESIGNAL_APP_ID` | CONFIG.md, backend, lambda:compress-validation, lambda:faceoff_win_check, lambda:notification_outbox_replay, lambda:tournament_handle |
| `SMTP_PORT` | CONFIG.md, backend |
| `SMTP_SERVER` | CONFIG.md, backend |
| `SUPPORT_EMAIL_ADDRESS` | CONFIG.md, backend |
| `VALIDATION_EMAIL_ADDRESS` | CONFIG.md, backend |
| `VERIFY_EMAIL_ADDRESS` | CONFIG.md, backend |

## Server and deployment

| Name | Read by |
|---|---|
| `ACTIVE_SERVER_MODE` | deploy |
| `APP_PORT` | deploy |
| `BIND_ADDRESS` | deploy |
| `CLIENT_MAX_BODY_SIZE` | deploy |
| `COMPOSE_PROFILES` | deploy |
| `CORS_ALLOW_ORIGINS` | CONFIG.md, backend |
| `COVER_PICTURES_CDN_DOMAIN` | CONFIG.md, backend, lambda:tournament_handle |
| `DOMAIN` | deploy |
| `IMAGE_CDN_DOMAIN` | CONFIG.md, backend, lambda:compress-validation, lambda:tournament_handle |
| `INSTANCE_NAME` | backend, deploy |
| `LEADERBOARD_GITHUB_BRANCH` | lambda:tournament_handle |
| `LEADERBOARD_GITHUB_REPO` | lambda:tournament_handle |
| `LOG_DIR` | CONFIG.md, backend |
| `LOG_DIR_TEST` | CONFIG.md |
| `LOG_MODE` | backend, deploy |
| `NGINX_HTTPS_PORT` | deploy |
| `NGINX_HTTP_PORT` | deploy |
| `PROFILE_PICTURES_CDN_DOMAIN` | CONFIG.md, backend |
| `PROXY_MODE` | deploy |
| `RIVALARC_SERVER_MODE_OVERRIDE` | deploy |
| `SERVER_MODE` | CONFIG.md, backend, deploy, lambda:account_operations, lambda:compress-validation, lambda:faceoff_attempt_cleanup, lambda:faceoff_win_check, lambda:notification_outbox_replay, lambda:tournament_handle |
| `TLS_CERT_PATH` | deploy |
| `TLS_KEY_PATH` | deploy |
| `TLS_MODE` | deploy |
| `UPSTREAM_PORT` | deploy |
| `VIDEO_CDN_DOMAIN` | CONFIG.md, backend, lambda:compress-validation |

## How this page was produced

A scan of the source for environment reads (`environ`, `getenv` and the project's own env helpers), shell variable expansions in the deploy files, and the names listed in the configuration guide. No values or defaults are read into this page.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits of this page

A name read through an unusual helper may be missed; a name listed in the configuration guide may no longer be read by code. "Read by" names a component, not a file. Whether a variable is required or optional is documented on the package pages.

<!-- related:start -->
---
## Related documents

**Integrations and security**
- [Auth and security model](../../06-integrations-security/auth-security.md)

**Infrastructure and operations**
- [Deployment and rollback](../../07-infra-ops/deployment.md)
- [Infrastructure](../../07-infra-ops/infrastructure.md)

**Code reference**
- [Backend: configuration files and settings loader](../backend/config-files.md)
- [Connection map](../connection-map.md)
- [Deploy: Dockerfile, Compose, nginx templates and deploy script](../deploy/docker-and-deploy.md)
- [Map 3: Lambdas and cloud services](../maps/3-lambdas-and-cloud-services.md)
- [Dependency inventory](dependencies.md)
- [Route index: all 305 HTTP routes](route-index.md)

<!-- related:end -->
