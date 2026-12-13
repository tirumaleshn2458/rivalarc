# Backend: test suite (pytest)

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Backend: test suite (pytest)
← [Backend: shared services (notifications, mail, cache, leaderboard, account lifecycle)](services.md)  ·  [Backend: request logging, error logs and client IP handling](tracker-and-logs.md) →
<!-- nav:end -->

What the backend tests lock in, file by file. The tests are regression tests for specific bugs and contracts, not a coverage-driven suite.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/instagram-python-mongo-redis-lambda-dark.svg">
  <img alt="Built with Instagram, Python, MongoDB, Redis, AWS Lambda" src="../../../assets/stacks/instagram-python-mongo-redis-lambda-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

Tests live in `tests/` (package-level) and next to the code in the Instagram face-off sub-package. They run with pytest and need no network or database: handlers and helpers are tested through pure functions and fakes ([testing strategy](../../07-infra-ops/testing-strategy.md)). There is no hosted pipeline; tests are run by hand before a deploy ([CI/CD](../../07-infra-ops/ci-cd.md)).

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/tests/fit-1-dark.svg">
  <img alt="Diagram: Tests → Auth and Instagram OAuth regressions → Cycle submission: window, access, lifecycle, sessions, format →" src="../../../assets/pages/10-code/backend/tests/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/tests/flow-dark.svg">
  <img alt="Step by step flow of Backend: test suite (pytest)" src="../../../assets/pages/10-code/backend/tests/flow-light.svg" width="100%">
</picture>

<details open>
<summary><b>Step details</b></summary>

| # | What happens |
|---|---|
| 1 | Pure helpers (session boundaries, window checks, lifecycle rules, captions) are called directly. |
| 2 | Route tests build a request with fakes for the collections and assert on status codes, reasons and payload shapes. |
| 3 | Contract tests read repository files (compose file, scripts, config layout) and assert their structure, so a refactor that breaks deployment fails a test instead of a deploy. |

</details>

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Talks to**

- Internal packages imported: `authentication`, `connections`, `cycle`, `instagram_publish`, `main`, `models`, `services`

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **APScheduler** | In-process job scheduler | [Docs](https://apscheduler.readthedocs.io/) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **PyMongo** | MongoDB driver for Python | [Docs](https://pymongo.readthedocs.io/) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **pytest** | Test runner | [Docs](https://docs.pytest.org/) |

**Data it touches**

<img src="../../../assets/icons/mongodb-icon.svg" width="16" height="16"> `application_config_collection`, `cycle_entries_collection`, `faceoff_requests_collection`, `users_collection`

<details>
<summary><b>Environment variables</b> (names only)</summary>

`ENV_TEST_ROOT`, `INSTAGRAM_LOGIN_ENABLED`, `INSTAGRAM_WEBHOOK_VERIFY_TOKEN`

</details>

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Tests encode incidents.** Several files exist because a specific bug happened (vote race, Instagram OAuth cancellation, creator credentials); each test name states the behaviour.
- **Deployment is tested as a contract.** test deployment contract checks the supported modes, that the health route is a process-only probe, that stdout logging never opens an empty path, that production logging is file-backed and that the container health probe runs every ten minutes.
- **Config layout is tested** so a missing JSON file or key fails fast ([configuration files](config-files.md)).

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

Not applicable; the suite has no timing or size limits. The counts below are measured from the test files.

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

A failing test means a contract or regression broke. There is no automated gate, so a skipped run can ship a break.

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Tests use fake values only; no real credentials, tokens or user data are in the test files.
- The secret scan described in [CI/CD](../../07-infra-ops/ci-cd.md) is a separate step.

## <img src="../../../assets/icons/circle-check.svg" width="22" height="22" align="top"> Test inventory by file

| Area | Tests | First test names |
|---|---|---|
| test api contract and routes regressions | 8 | `events_v2_routes_exist`, `events_v2_contract_uses_new_tournament_and_stats_shape`, `events_dual_write_v2_shape_on_create_and_sync`, `completed_tournament_faceoff_query_is_not_current_user_only` … |
| test cycle admin sessions | 6 | `session_range_derives_from_shared_session_start`, `current_session_appears_even_with_zero_entries`, `entries_are_bucketed_by_status_and_dismissal`, `entries_missing_session_key_are_ignored` … |
| test cycle category access | 3 | `refreshes_documented_category_map_into_the_global_snapshot`, `fails_closed_for_omitted_categories`, `ignores_other_generic_configuration_documents` |
| test cycle entry lifecycle | 7 | `list_returns_all_lifecycle_states_and_safe_entry_fields`, `list_marks_only_admin_dismissed_entries_as_rejected`, `list_is_empty_when_user_has_no_entries`, `unprocessed_entry_deletes_successfully` … |
| test cycle entry window | 4 | `exposes_a_utc_deadline_and_open_state`, `rejects_entries_after_the_configured_deadline`, `missing_runtime_window_fails_closed`, `missing_document_clears_an_old_cached_window` |
| test cycle format regressions | 18 | `category_configuration_is_explicit_and_excludes_carousels`, `cycle_routes_independently_gate_access_and_consent`, `admin_routes_require_admin_and_preserve_unresolvable_mismatches`, `retired_link_and_unlink_routes_cannot_mutate_creator_identity` … |
| test cycle session mode | 9 | `automatic_review_mode_approves_new_entries`, `manual_review_mode_keeps_new_entries_pending`, `session_key_uses_utc_sunday_boundary`, `per_category_mode_does_not_run_strict_lookup` … |
| test cycle web submission static | 2 | `page_is_same_origin_and_hardened`, `versioned_assets_are_served` |
| test configuration layout | 7 | `backend_loads_only_repository_env_from_any_working_directory`, `update_preserves_runtime_env_when_git_removes_old_tracked_file`, `all_owned_configuration_files_are_valid_objects` … |
| test creator credentials regressions | 3 | `synthetic_instagram_email_is_not_a_linked_email`, `linked_email_without_a_password_does_not_require_current_password`, `creator_password_state_uses_explicit_flag_and_safely_handles_legacy_placeholder` |
| test deployment contract | 5 | `deployment_assets_define_the_supported_modes`, `health_route_is_a_process_only_probe`, `stdout_request_logging_never_opens_an_empty_file_path`, `production_logging_is_file_backed_and_uploads_without_a_delay` … |
| test faceoff flow regressions | 12 | `join_init_checks_duplicate_then_invite_availability`, `create_faceoff_access_restrictions_exclude_join_and_event_tournament`, `frontend_create_post_lock_excludes_join`, `decline_faceoff_request_no_longer_deletes_full_faceoff` … |
| test ig faceoffs pure | 6 | `webhook_signature_and_key_are_deterministic`, `delete_keyword_wins_and_first_matching_hashtag_is_used`, `config_rejects_lane_sum_above_budget`, `fair_turns_marks_an_extra_creator_entry_waiting` … |
| test instagram accounts | 4 | `simultaneous_new_instagram_logins_share_one_account`, `only_non_synthetic_email_counts_as_unlink_backup`, `legacy_regular_instagram_link_becomes_a_separate_creator_account`, `provider_only_legacy_regular_link_becomes_a_separate_creator_account` |
| test instagram auth regressions | 7 | `feature_flag_is_enabled_for_current_testing_and_secret_is_environment_only`, `callback_and_appauth_token_routes_are_registered`, `mobile_handoff_logs_safe_failure_reasons_without_handoff_contents`, `refresh_job_is_feature_gated_and_marks_reauth` … |
| test instagram publish | 6 | `image_caption_and_poll_are_validated_before_provider_call`, `routes_are_isolated_and_authenticated`, `facebook_publisher_login_is_separate_from_instagram_login`, `instagram_login_requests_content_publishing_scope` … |
| test instagram web oauth regressions | 3 | `web_oauth_uses_server_owned_state_and_one_time_handoff`, `web_return_url_is_pinned_to_an_official_publishing_page`, `mobile_handoff_route_remains_separate` |
| test leaderboard | 26 | `single_winner_item`, `missing_category_becomes_empty_string`, `tie_with_more_than_two_users`, `missing_cover_becomes_empty_string` … |
| test mail providers | 11 | `unset_provider_keeps_the_legacy_smtp_settings`, `legacy_default_port_is_587_and_465_means_ssl`, `zoho_and_privatemail_profiles_are_separate`, `provider_values_can_be_overridden_for_other_data_centres` … |
| test notification system regressions | 6 | `notification_center_registry_contains_required_keys`, `notification_center_contains_required_dedupe_prefixes`, `notifications_api_supports_unread_and_read_mutations`, `notification_index_includes_username_dedupe_key` … |
| test web signin options | 4 | `google_extra_client_ids_are_appended_and_blanks_dropped`, `apple_extra_audiences_are_appended`, `only_https_urls_and_their_origin_is_allowed`, `empty_by_default` |

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** fast, no infrastructure; names describe behaviour; contract tests protect deployment files.

**Gaps:** there is no test for most of the 300+ routes beyond the contract and regression files, no integration test against a real MongoDB or Redis, and the Lambdas have only a few helper tests. Coverage is regression-shaped, so unprotected areas include search, stories, comments and messages.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-018: Publish documentation, not source code](../../04-decisions/018-docs-not-code.md)

**Infrastructure and operations**
- [CI/CD](../../07-infra-ops/ci-cd.md)
- [Deployment and rollback](../../07-infra-ops/deployment.md)
- [Testing strategy](../../07-infra-ops/testing-strategy.md)

**Code reference**
- [Backend: configuration files and settings loader](config-files.md)
- [Backend: cycle submission package (weekly entries)](cycle-submission-package.md)
- [Backend: shared services (notifications, mail, cache, leaderboard, account lifecycle)](services.md)
- [Backend: request logging, error logs and client IP handling](tracker-and-logs.md)

<!-- related:end -->
