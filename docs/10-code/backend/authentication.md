# Backend: authentication, sessions and tokens

<!-- nav:start -->
[Home](../../../README.md) › [10 Code reference](../README.md) › Backend: authentication, sessions and tokens
← [Backend: application bootstrap and connection clients](app-bootstrap.md)  ·  [Backend: base routes (profile, search, settings, notifications, leaderboard)](base-routes.md) →
<!-- nav:end -->

Everything that proves who a caller is: email and password sign-up and login, Google and Apple sign-in, Instagram Login for creators, JWT access and refresh tokens, per-device sessions, and the validators that guard user input.

<a href="../../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/stacks/instagram-fastapi-jwt-redis-react-dark.svg">
  <img alt="Built with Instagram, FastAPI, JWT, Redis, React Native" src="../../../assets/stacks/instagram-fastapi-jwt-redis-react-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/lightbulb.svg" width="22" height="22" align="top"> Why it exists and where it fits

Two packages: `authentication` (the current routers) and `sessions_tokens` (Redis-backed sessions), plus the older `auth`, `verifications` and `security` modules for OTP verification, input validation and HTTP security headers. Tokens are created in `auth_utils`, checked by the `jwt_required` decorator, and revoked through a Redis blocklist.

<a href="../../../docs/10-code/connection-map.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/authentication/fit-1-dark.svg">
  <img alt="Diagram: Mobile app → Authentication routers → Web pages → auth_utils: hash, sign, decode" src="../../../assets/pages/10-code/backend/authentication/fit-1-light.svg" width="100%">
</picture>
</a>

## <img src="../../../assets/icons/workflow.svg" width="22" height="22" align="top"> How it works

### Password login

`login` validates the identifier and password (`verify_password`), rejects accounts in a blocked state through `_account_state_error`, then creates an access token and a refresh token bound to a device id, stores the session in Redis and returns both.

### Authenticated request

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../assets/pages/10-code/backend/authentication/flow-2-dark.svg">
  <img alt="Flow: Authenticated request" src="../../../assets/pages/10-code/backend/authentication/flow-2-light.svg" width="100%">
</picture>

| # | What happens |
|---|---|
| 1 | `jwt_required` reads the `Authorization: Bearer` header, decodes the access token, requires `type == access` and the `username`, `device_id` and `jti` claims |
| 2 | checks Redis for `blacklist:<jti>` |
| 3 | Failures return 401 with the reason `missing-token` or `token-expired` |

### Refresh

`refresh_token` and `refresh_web_token` call `_rotate_refresh_token`: the presented refresh token is validated against the stored record for that user and device, a new pair is issued and the old one is retired. Reuse of a retired token is detected: the code revokes the whole token family rather than just that token and answers with the reason `refresh-reused`, which the mobile client treats as a forced sign-out ([mobile app](../../05-systems/mobile-app.md)).

### Third-party sign-in

`tp_signin` and `handle_third_party_auth` verify the Google or Apple token, find or create the account, and return the same token pair. `provider_link` lets a signed-in user attach a second provider.

### Instagram Login (creators)

`instagram_web_start` creates a one-time state, `instagram_callback` exchanges the code, `create_or_get_instagram_account` is race-safe, and the web page receives a short-lived handoff code that `instagram_mobile_token` or the web token route exchanges for app tokens.

### Registration

register handles the multi-step flow: birthday check, email, username suggestions, username, password, and OTP verification.

### Logout

`logout` and `delete_session` invalidate the session and blocklist the token id.

## <img src="../../../assets/icons/layers.svg" width="22" height="22" align="top"> What it connects to

**Called by**

- The mobile app's `session`, `register` and core request modules; the web submission and publish pages (Instagram web start and token exchange, web refresh).
- Every protected route in the other packages through `jwt_required` and `with_session`.

**Talks to**

- Internal packages imported: `auth`, `authentication`, `config`, `connections`, `database`, `main`, `models`, `services`, `sessions_tokens`, `status`, `tracker`, `verifications`
- Redis (sessions, refresh-token records, blocklist), MongoDB (users and account state), Google ID-token verification, Apple public keys, Instagram Login OAuth, and the mail service for OTP emails.

**Libraries and services**

| &nbsp;&nbsp;&nbsp; | Library | What it does | Documentation |
|---|---|---|---|
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **AsyncStorage** | On-device key-value storage | [Docs](https://react-native-async-storage.github.io/async-storage/) |
| <img src="../../../assets/icons/javascript.svg" width="18" height="18"> | **Axios** | HTTP client | [Docs](https://axios-http.com/docs/intro) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **bcrypt** | Password hashing | [Docs](https://pypi.org/project/bcrypt/) |
| <img src="../../../assets/icons/fastapi-icon.svg" width="18" height="18"> | **FastAPI** | Web framework and routing | [Docs](https://fastapi.tiangolo.com/) |
| <img src="../../../assets/icons/jwt-icon.svg" width="18" height="18"> | **python-jose** | JSON Web Tokens | [Docs](https://python-jose.readthedocs.io/) |
| <img src="../../../assets/icons/javascript.svg" width="18" height="18"> | **jwt-decode** | Package | [Docs](https://www.npmjs.com/package/jwt-decode) |
| <img src="../../../assets/icons/mongodb-icon.svg" width="18" height="18"> | **PyMongo** | MongoDB driver for Python | [Docs](https://pymongo.readthedocs.io/) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **React Native** | Cross-platform mobile UI | [Docs](https://reactnative.dev/docs/getting-started) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-blob-util** | Package | [Docs](https://www.npmjs.com/package/react-native-blob-util) |
| <img src="../../../assets/icons/react.svg" width="18" height="18"> | **react-native-fs** | Package | [Docs](https://www.npmjs.com/package/react-native-fs) |
| <img src="../../../assets/icons/python.svg" width="18" height="18"> | **Requests** | HTTP client | [Docs](https://requests.readthedocs.io/) |

**Data it touches**

<img src="../../../assets/icons/mongodb-icon.svg" width="16" height="16"> `cycle_entries_collection`, `users_collection`

<details>
<summary><b>Environment variables</b> (names only)</summary>

`INSTAGRAM_WEBHOOK_VERIFY_TOKEN`, `JWT_REFRESH_SECRET_KEY`, `JWT_SECRET_KEY`

</details>

## <img src="../../../assets/icons/scale.svg" width="22" height="22" align="top"> Design choices

- **Short-lived access, long-lived refresh.** Access tokens last 15 minutes (web 24 hours); refresh tokens last 30 days, with rotation on every refresh (the rotation code is in routes refresh).
- **Server-side revocation.** The `jti` blocklist lets a logout take effect before the token expires; sessions are keyed by user and device so one device can be signed out alone ([caching](../../05-systems/caching.md)).
- **Race-safe account creation for Instagram.** instagram accounts describes itself as race-safe persistence, so two simultaneous callbacks do not create two users ([ADR-007](../../04-decisions/007-instagram-business-login-identity.md), [ADR-008](../../04-decisions/008-creator-accounts-separate.md)).
- **Reserved usernames and dotted names.** Validation rejects usernames that collide with route words, and the username rules allow the dotted forms that caused the [first incident](../../08-incidents/001-dotted-usernames.md).
- **Device identity.** The `device_id` claim is part of every token, with `unknown-device` as the configured fallback.

## <img src="../../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits and constants

See the token table in [configuration files](config-files.md): 15-minute access token, 24-hour web access token, 30-day refresh token, 60-second clock leeway, HS256, Instagram web handoff 60 s and state 600 s, 30-day deletion grace period. Password length is validated at 8 to 64 characters and username length against configured minimum and maximum values (7 to 20) in validations.

| Constant | Value | Defined in |
|---|---|---|
| `AUTO_RECREATE_SESSION_IF_EXPIRED` | `False` | session management |
| `PROFILE_FIELDS` | `id,username,account_type,media_count` | instagram media test |
| `SYNTHETIC_EMAIL_DOMAIN` | `oauth.rivalarc.invalid` | instagram accounts |

## <img src="../../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> What can go wrong

- Redis unavailable: the blocklist check raises and `jwt_required` returns 401, so protected routes fail closed.
- Refresh token reuse: the session is revoked and the client signs out.
- Instagram callback replay or an expired state: `_consume_web_state` rejects it; `_oauth_error` returns a safe error.
- OTP verification routes are rate limited ([rate limiting](../../06-integrations-security/rate-limiting-abuse.md)).

## <img src="../../../assets/icons/shield-check.svg" width="22" height="22" align="top"> Security and privacy

- Passwords are hashed (`hash_password`) and never stored or logged in clear text.
- Signing keys come only from the environment (`JWT_SECRET_KEY`, `JWT_REFRESH_SECRET_KEY`); an empty value makes a missing secret visible.
- Web return URLs are checked by `_safe_web_return_to`, and private development origins are accepted only for the configured ports.
- HTTP security headers are added by `httpSecurityHeaders.add_security_headers`.
- Credential rotation and scanning are described generically in [auth and security](../../06-integrations-security/auth-security.md).

## <img src="../../../assets/icons/list-checks.svg" width="22" height="22" align="top"> Routes

43 route registrations. Auth `jwt` means the handler is wrapped in `jwt_required`; the rate-limit column is the limiter name or expression used on the handler. Collections are the collection variables the handler body touches directly.

| Method | Path | Auth | Rate limit | Collections | Defined in |
|---|---|---|---|---|---|
| POST | `/api/auth/apple-signin` | none | – | – | appleAuth |
| POST | `/api/auth/finish-apple-signup` | none | – | – | appleAuth |
| POST | `/api/auth/finish-google-signup` | none | – | – | googleAuth |
| POST | `/api/auth/google-signin_` | none | – | – | googleAuth |
| POST | `/api/auth/user-signup` | none | – | – | registerUser |
| POST | `/api/auth/user-login` | none | `login_page_rate_limit` | – | userLogin |
| GET | `/api/auth/user-logout` | none | `logout_rate_limit` | – | userLogout |
| POST | `/api/auth/reset-password-mail-verify` | none | `reset_password_mail_verify_rate_limit` | – | verifications |
| POST | `/api/auth/verify-reset-new-password` | none | `verify_reset_new_password_rate_limit` | – | verifications |
| POST | `/api/auth/verify-reset-password-code` | none | `verify_reset_password_code_rate_limit` | – | verifications |
| POST | `/api/auth/verify-signup-verification-otp` | none | `verify_signup_verification_otp_rate_limit` | – | verifications |
| POST,GET | `/api/auth/verify-update-email-passcode` | jwt | – | – | verifications |
| GET | `/api/auth/auto-login` | none | – | – | auto login |
| GET | `/auth/instagram/callback` | none | – | – | instagram auth |
| POST | `/auth/instagram/callback` | none | – | – | instagram auth |
| POST | `/auth/instagram/mobile-token` | none | – | `users_collection` | instagram auth |
| POST | `/auth/instagram/web-token` | none | `'10/minute'` | – | instagram auth |
| GET | `/auth/instagram/web/start` | none | – | – | instagram auth |
| POST | `/auth/instagram/complete-setup` | jwt | – | `users_collection` | instagram link |
| POST | `/auth/instagram/display-profile-badge` | jwt | – | `users_collection` | instagram link |
| POST | `/auth/instagram/link-token` | jwt | – | – | instagram link |
| POST | `/auth/instagram/unlink` | jwt | – | – | instagram link |
| GET | `/instagram/test/media` | jwt | – | `users_collection` | instagram media test |
| POST | `/api/auth/login` | none | – | `users_collection` | login |
| POST | `/api/auth/reset-password/resend-otp` | none | – | – | login |
| POST | `/api/auth/reset-password/verify-otp` | none | – | – | login |
| POST | `/api/auth/reset-password/verify-password` | none | – | – | login |
| POST | `/api/auth/reset-password/verify-user` | none | – | `users_collection` | login |
| POST,GET | `/api/auth/logout` | jwt | – | – | logout |
| POST | `/auth/logout` | none | – | – | logout |
| POST | `/api/auth/link-provider` | jwt | – | `users_collection` | provider link |
| POST | `/api/auth/new-account/check-dob` | none | – | – | register |
| POST | `/api/auth/new-account/check-email` | none | – | `users_collection` | register |
| POST | `/api/auth/new-account/username` | none | – | `users_collection` | register |
| POST | `/api/auth/new-account/username-suggestions` | none | – | – | register |
| POST | `/api/auth/new-account/verify-email` | none | – | – | register |
| POST | `/api/auth/new-account/verify-password` | none | – | – | register |
| POST | `/api/auth/refresh-token` | none | – | – | routes refresh |
| POST | `/auth/refresh` | none | `'10/minute'` | – | routes refresh |
| POST | `/api/auth/tp-signin` | none | – | – | tp signin |
| POST | `/api/user/email/remove` | jwt | – | `users_collection` | updateInfo |
| POST | `/api/user/email/update/initiate` | jwt | – | `users_collection` | updateInfo |
| POST | `/api/user/email/update/verify` | jwt | – | `users_collection` | updateInfo |

## <img src="../../../assets/icons/graduation-cap.svg" width="22" height="22" align="top"> What to learn from it

**Strengths:** rotation with reuse detection, per-device sessions, a revocation list, and an idempotent Instagram cleanup path. The routers are small and the token logic is in one module.

**Weaknesses:** two generations of auth code coexist (`auth`, `verifications`, `sessions_tokens` next to `authentication`), and core is a React Native style request client (it imports AsyncStorage and `react-native-blob-util`) that sits unused inside the backend package, and session manager is empty. instagram media test is a development diagnostic route that must stay disabled outside development. HS256 uses a shared secret, so every service that verifies tokens must hold it.

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-007: Instagram Business Login as the creator identity layer](../../04-decisions/007-instagram-business-login-identity.md)
- [ADR-008: Creator accounts are permanently separate](../../04-decisions/008-creator-accounts-separate.md)
- [ADR-009: Request only the scopes you can justify](../../04-decisions/009-minimal-instagram-scopes.md)

**Core systems**
- [Caching and Redis](../../05-systems/caching.md)
- [Mobile app (iOS + Android)](../../05-systems/mobile-app.md)

**Integrations and security**
- [Auth and security model](../../06-integrations-security/auth-security.md)
- [Meta / Instagram integration guide](../../06-integrations-security/meta-instagram-integration.md)
- [Privacy and data handling](../../06-integrations-security/privacy-data-handling.md)
- [Rate limiting and abuse prevention](../../06-integrations-security/rate-limiting-abuse.md)

**Incidents**
- [001: Dotted usernames corrupted face-off documents](../../08-incidents/001-dotted-usernames.md)
- [005: Wrong-length Instagram app id broke OAuth](../../08-incidents/005-instagram-app-id-config.md)

**Code reference**
- [Backend: application bootstrap and connection clients](app-bootstrap.md)
- [Backend: base routes (profile, search, settings, notifications, leaderboard)](base-routes.md)
- [Backend: configuration files and settings loader](config-files.md)
- [Map 4: integrations](../maps/4-integrations.md)
- [Mobile: navigation, routes and deep links](../mobile/navigation.md)
- [Mobile: request layer (HTTP client, endpoints and token handling)](../mobile/requests-layer.md)
- [Web: Instagram submission wizard (ig-submit)](../web/submission-wizard.md)

<!-- related:end -->
