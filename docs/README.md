# Clerk Migration

Reads users and organizations from Clerk, one page at a time, and prepares them for import into Gate.

## Contents

1. [Quick start](#1-quick-start)
2. [What it does and does not do](#2-what-it-does-and-does-not-do)
3. [Requirements](#3-requirements)
4. [Install and configure](#4-install-and-configure)
5. [Troubleshooting](#5-troubleshooting)
6. [What it stores and where it sends data](#6-what-it-stores-and-where-it-sends-data)
7. [Limits](#7-limits)
8. [Placeholders](#8-placeholders)
9. [Where to go next](#9-where-to-go-next)

## 1. Quick start

There is no SDK code example. Send each request as an HTTP `POST` with a JSON body and `Authorization: Bearer <operator-token>` to `<gateway-url>/@<project-slug>/extensions/clerk-migration/v1<path>`, in this order.

| Step | Path | Body | Then |
|---|---|---|---|
| 1 | `/runs/start` | `{ "password_handling": "reset_on_first_sign_in" }` | Keep the `run_id` of the answer. |
| 2 | `/runs/step` | `{ "run_id": "<run-id>" }` | Repeat until the answer says `done`. |
| 3 | `/runs/platform-register` | `{ "run_id": "<run-id>" }` | Registers the run with the platform. |
| 4 | `/runs/platform-sync` | `{ "run_id": "<run-id>" }` | Repeat until the answer says `done`. |
| 5 | `/runs/platform-status` | `{ "run_id": "<run-id>" }` | Reads the counts. |
| 6 | `/runs/finish` | `{ "run_id": "<run-id>", "outcome": "completed" }` | Ends the run. |

Starting a run:

```sh
curl -X POST "$GATEWAY_URL/@$PROJECT_SLUG/extensions/clerk-migration/v1/runs/start" \
  -H "Authorization: Bearer $OPERATOR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "password_handling": "reset_on_first_sign_in" }'
```

One curl example for each route you call: [`/runs/start`](snippets/illustrative/runs_start.sh), [`/runs/step`](snippets/illustrative/runs_step.sh), [`/runs/status`](snippets/illustrative/runs_status.sh), [`/runs/finish`](snippets/illustrative/runs_finish.sh), [`/runs/platform-register`](snippets/illustrative/runs_platform_register.sh), [`/runs/platform-sync`](snippets/illustrative/runs_platform_sync.sh), [`/runs/platform-status`](snippets/illustrative/runs_platform_status.sh). Their variables are listed under [Placeholders](#8-placeholders).

## 2. What it does and does not do

- Extracts Clerk users and organizations, and records any user that cannot be translated as an inconsistency.
- Registers the run with the platform and sends it the id and email of each extracted user, so the platform can do the import.
- Sessions are not migrated. Clerk sessions are short-lived tokens, so users sign in again after cutover.
- The frontend packages (`@clerk/clerk-react`, `@clerk/nextjs`) are not changed by this extension. Your application code moves to the Gate equivalents on your side.

### Routes

All routes take a JSON `POST` body and are served by one function, `bff`.

| Route | What it does |
|---|---|
| `/runs/start` | Starts a run. The body names `password_handling`. |
| `/runs/step` | Extracts one page of the source. Call it again until the answer says `done`. |
| `/runs/status` | Reads a run: phase, counts and expiry. |
| `/runs/finish` | Ends a run as `completed` or `failed` and sets the seven-day expiry. |
| `/runs/platform-register` | Registers the run with the platform. It never registers twice. |
| `/runs/platform-sync` | Sends the ids and emails of the extracted users to the platform, 200 per call. |
| `/runs/platform-status` | Reads the platform side of a run: counts only. |
| `/runs/purge-expired` | Deletes expired runs and their rows. Called only by the platform's daily `purge-expired-runs` schedule. |

`/runs/step`, `/runs/status`, `/runs/finish` and the three platform routes take `run_id`. `/runs/finish` also takes `outcome` (`completed` or `failed`) and an optional `reason`. A `completed` outcome needs a run whose phase is `translated`.

### Passwords

The operator chooses `password_handling` once, when the run starts: `reset_on_first_sign_in` or `hash_import`. The extension never reads, copies, stores or logs a password hash, salt, MFA factor or token that the source returns. It copies only the named columns listed under "Data stored". With `hash_import`, the platform handles the hashes and the extension never sees them.

## 3. Requirements

- A credential role named `clerk-api` (shape `bearer`), bound to a Clerk secret key.
- The host `api.clerk.com`. The extension never holds or sees the key.
- A project with the extension installed and consent given for the permissions in section 4.
- A token the gateway accepts for the extension's routes.
- The runtime: one sandbox function, `bff`, on `bun`, with runtime tier `wasm`.

## 4. Install and configure

Bind the credential in section 3 to the role `clerk-api`.

### Permissions

`egress authenticated_send` on `clerk-api`, and read and write access to the extension's own tables.

### Settings

None. Feature flags (project scope): `enable_shadow_mode`, `enable_webhook_translation`, `enable_org_migration`, `enable_mfa_migration`, `enable_codemod_generation` (all on by default), and `enable_session_continuity` (off by default).

The manifest declares one schedule, `purge-expired-runs`, which runs daily.

## 5. Troubleshooting

A failed call answers with an HTTP status and `{ "error": { "code": "<CODE>" } }`. The answer carries no vendor message.

| You see | Cause | Fix |
|---|---|---|
| 400 `CLERK_MIGRATION_VALIDATION_ERROR` | A body field is missing or not valid. | Send the body shown in section 1. |
| 404 `CLERK_MIGRATION_RUN_NOT_FOUND` | No run has that `run_id`. Expired runs are deleted. | Start a new run. |
| 409 `CLERK_MIGRATION_RUN_STATE_INVALID` | The run is not in a phase that allows the call. | Read `/runs/status` and follow the order in section 1. |
| 401 `CLERK_MIGRATION_SECRET_KEY_INVALID` | Clerk refuses the secret key (401). | Bind a valid Clerk secret key to `clerk-api`. |
| 429 `CLERK_MIGRATION_RATE_LIMIT` | Clerk rate limit. | Wait, then call `/runs/step` again. |
| 502 `CLERK_MIGRATION_API_ERROR` | Clerk answers another non-success status or an unreadable body. | Call `/runs/step` again. |
| 503 `CLERK_MIGRATION_CREDENTIAL_BROKER_UNAVAILABLE` | The request carried no platform context for the authenticated send. No request was made. | Call the route through the gateway. |
| 409 `CLERK_MIGRATION_PLATFORM_REFUSED` | The platform refused the request. | A refused registration writes nothing at the platform and can be sent again once the cause is fixed. |
| 502 `CLERK_MIGRATION_PLATFORM_UNAVAILABLE` | The platform did not answer. | Send the call again. |
| 409 `CLERK_MIGRATION_NEEDS_OPERATOR` | The outcome of a registration is unknown. The run is never registered again. | An operator checks whether the platform has the run. |
| 500 `CLERK_MIGRATION_INTERNAL_ERROR` | An unexpected failure. | Read `/runs/status`, then retry the call. |

## 6. What it stores and where it sends data

Tables: `clerk_migration_runs`, `clerk_extracted_users`, `clerk_extracted_orgs`, `clerk_inconsistencies`.

- `clerk_extracted_users` holds the Clerk user id, primary email, username, and banned and locked flags. It is keyed by email for erasure.
- `clerk_inconsistencies` holds the user id, email, the field in question and a severity. It is keyed by email.
- `clerk_migration_runs` and `clerk_extracted_orgs` hold no personal data: counts and phases, and organization name, slug and member count.

A run ends `completed` or `failed`. Seven days later the schedule deletes it and its rows. A run that is never finished is deleted when its 30-day ceiling passes.

Emails are stored trimmed and lower-cased. A user that cannot be translated and has no email is counted and gets no inconsistency row.

**Outbound.** Source requests go through the platform's authenticated send to `api.clerk.com`, under the role `clerk-api`. The extension sends the platform the run's password handling and credential role at registration, then the id and email of each extracted user, on the project's `auth-migrations` routes.

## 7. Limits

| Limit | Value |
|---|---|
| Source page per `/runs/step` | 500 users or organizations |
| Users per `/runs/platform-sync` call | 200 |
| Finished run kept | 7 days |
| Unfinished run kept | 30 days |
| Expired runs deleted per purge | at most 1000 |
| `reason` on `/runs/finish` | 1 to 64 characters from `A-Z`, `0-9` and `_` |

## 8. Placeholders

| Placeholder | Meaning |
|---|---|
| `<gateway-url>` | The base URL of the project's gateway. |
| `<project-slug>` | The project's slug. |
| `<operator-token>` | A token the gateway accepts for the extension's routes. |
| `<path>` | A route path from section 2. |
| `<run-id>` | The `run_id` that `/runs/start` returns. |
| `<CODE>` | An error code from section 5. |
| `$GATEWAY_URL` | The base URL of the project's gateway. |
| `$PROJECT_SLUG` | The project's slug. |
| `$OPERATOR_TOKEN` | A token the gateway accepts for the extension's routes. |
| `$RUN_ID` | The `run_id` that `/runs/start` returns. |

## 9. Where to go next

- [Examples](snippets/illustrative/)
