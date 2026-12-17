# Internals

Technical details for authentication, collector behavior, browser alerts, saved-reset redemption, and data semantics.

## Authentication and storage

Live mode uses a dedicated OAuth device authorization created by `bun run auth:login -- /data/oauth.json`, separate from `~/.codex/auth.json`, OMP credentials, or browser cookies. The login command writes only `access_token`, `refresh_token`, and the selected ChatGPT account ID to one owner-only (`0600`) file inside a directory accessible only to the service user. Do not share that file with another refreshing client.

The collector refreshes expiring tokens proactively and performs one refresh-and-retry on `401`/`403`. Invalid grants or account-context changes transition to `auth_failed` until reauthorized. Transient errors use bounded exponential backoff and transition through `error` to `stale` while retaining the last good observation and full history.

For local review on a trusted workstation, `USAGE_SOURCE_MODE=command` reads `omp usage --json` (importing only the `openai-codex` report) so OAuth refresh stays inside OMP. Keep command-mode processes local.

SQLite stores timestamps, meter names, percentages, reset times, source state, credit expiry and status, redemption audit records, opted-in browser push subscriptions, and notification cursors. Credentials, raw provider responses, notification payload history, emails, and account identifiers are kept out of SQLite, API responses, browser assets, and logs. Push subscription endpoints and `p256dh`/`auth` keys are treated as secrets and omitted from API responses and logs.

Put the UI and API (including push subscription endpoints) behind an authenticated reverse proxy such as Pomerium, and keep the container listener bound to `127.0.0.1` unless a protected ingress network requires otherwise. Subscription mutations additionally enforce an exact same-origin `Origin`, bounded schema validation, and an HTTPS endpoint from an allowlisted browser push vendor.

## Browser alerts

Alerts are opt-in per browser via the collapsed **Alerts** control. **Over budget** defaults to on; **25% remaining**, **15% remaining**, **5% remaining**, **Weekly reset**, and **Unscheduled reset** default to off. Changing options while unsubscribed edits only the local draft; browser notification permission is requested on **Enable alerts**. On iOS/iPadOS 16.4+, add the site to the Home Screen first and enable alerts from the installed web app.

Notifications fire on:

- Fresh safe-to-over-budget transitions (including exhausted usage)
- Selected downward remaining-threshold crossings (coalesced into one alert if multiple cross in one sample)
- Confirmed resets at the regular weekly boundary or materially early
- Final automatic-redemption outcomes (provider-confirmed success or final failure; intermediate retries stay quiet)

Enabling or re-enabling records the current trustworthy state as the baseline, so there are no historical or catch-up alerts. Gaps, ambiguous resets, anomaly rebounds, unknown pace, repeated over-budget samples, restarts, and prior redemption incidents do not generate alerts.

Preferences, per-cycle baselines, and delivery cursors persist per subscription. Redemption-result cursors commit before delivery so polls and restarts avoid duplicate alerts. Gone endpoints (`404`/`410`) are pruned; explicit transient HTTP rejections get at most one bounded retry, while ambiguous transport errors are not retried. Payloads contain only the alert type and minimal display value (percentage, threshold, or redemption outcome), and notification clicks open `/`.

References: [MDN Push API](https://developer.mozilla.org/en-US/docs/Web/API/Push_API), [MDN `showNotification`](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerRegistration/showNotification), [WebKit iOS/iPadOS Web Push](https://webkit.org/blog/138202/web-push-for-web-apps-on-ios-and-ipados/), [RFC 8292 (VAPID)](https://www.rfc-editor.org/rfc/rfc8292).

## Saved-reset redemption

Automatic redemption (`AUTO_REDEEM=true`) is off by default. When enabled, the collector:

1. Requires a fresh live usage report no more than 10 minutes old.
2. Live-lists credits and selects the available one with the earliest exact, parseable, timezone-aware `expires_at` (credit ID breaks ties deterministically).
3. Starts attempting at or inside `AUTO_REDEEM_HORIZON_HOURS` (default 1 hour) before expiry, regardless of current allowance usage.
4. Re-fetches both the credit listing and usage report immediately before each attempt.
5. Commits a durable credit-specific idempotency key (`redeem_request_id`) before sending the consume request.
6. Records provider-confirmed outcomes (`reset`, `already_redeemed`, `no_credit`, `nothing_to_reset`).
7. Reconciles uncertain outcomes against a fresh provider listing, replaying the same idempotency key only while the credit remains available.
8. Retries transient or ambiguous outcomes after `max(COLLECT_INTERVAL_SECONDS, 60s, Retry-After)`, up to 12 attempts, stopping before expiry.
9. Treats confirmed `nothing_to_reset` as a safe eligibility delay and plans a new idempotency key for a later poll.

Credits with a missing or unparseable expiry stay observation-only. Because collection is polled, the first automatic attempt runs on the first successful poll inside the horizon rather than at the exact boundary second.

Manual redemption (`POST /api/reset-credits/redeem`) can run outside the automatic horizon, but only for the earliest-expiring credit in the live listing. It rechecks live credits and usage, rejects stale or later-credit selections without substituting another credit, and shares the same serialized audit and idempotency path with the scheduler.

## Data semantics and upstream endpoints

Polling produces interval estimates rather than message-level timings. Raw observations are retained indefinitely; duplicate timestamps do not weight pace, and transient drops are quarantined from derived history, summaries, events, and projections. A reset is confirmed when usage hits zero with an advanced target, or on a missed-zero observation after crossing the scheduled boundary with an advanced target. Sustained corrections are admitted after corroboration and marked uncertain.

The weekly projection extrapolates cycle-to-date usage against elapsed time in the reported weekly cycle. Recent local velocity appears once at least five minutes of same-cycle observations exist. Subscription renewal and cancellation-effective dates are omitted unless an upstream source provides them (the current Codex usage endpoint does not).

Upstream endpoints used by current Codex clients:

- `GET https://chatgpt.com/backend-api/wham/usage`
- `GET https://chatgpt.com/backend-api/wham/rate-limit-reset-credits`
- `POST https://chatgpt.com/backend-api/wham/rate-limit-reset-credits/consume`

OAuth login and token rotation follow the open-source Codex client's [device authorization flow](https://github.com/openai/codex/blob/main/codex-rs/login/src/device_code_auth.rs), [OAuth callback exchange](https://github.com/openai/codex/blob/main/codex-rs/login/src/server.rs), and [refresh-token manager](https://github.com/openai/codex/blob/main/codex-rs/login/src/auth/manager.rs). See OpenAI's [Codex usage help](https://help.openai.com/en/articles/11369540) and [banked Codex resets](https://help.openai.com/en/articles/20001498) for plan-level behavior. These subscription endpoints are separate from the public [organization Usage API](https://developers.openai.com/api/reference/resources/admin/subresources/organization/subresources/usage) and may change with upstream client updates.
