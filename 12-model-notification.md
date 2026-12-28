# Model · Notification

**Rules defined here:** `NTF-1` … `NTF-16`.

## What it is for

What the product told a person, whether they saw it, what else it sent them,
and what is open for them to do. Each app's inbox reads the same tables through
its own audience.

Domains send topics; the library's worker turns them into rows and deliveries
(`NTF-11`). **Alerts** have no table (`NTF-16`).

## Who implements it

`@turystack/nestjs-notifications` implements this model. A project **has no
`notification` domain and does not recreate these tables**. It uses the
library's entries:

- `/postgresql`: spread `...notificationTables(schema)` into `defineDatabaseSchema`; the project's migrations create the four tables.
- `/postgresql`: import `NotificationsPostgresqlModule.register()`, which binds a store to each table, in the apps that send or read.
- `/contract` and `/routes`: publish `notificationRoutes` / `NotificationRoutesModule` on the audiences that show an inbox or alerts, with the project's permissions.

The project provides:

- **Topics.** Each domain declares its topics and templates in `domains/<domain>/src/notifications/` (`turystack-backend-pattern` › `PRJ-15`). The apps register them in `NotificationsModule.forRoot({ topics })` (`NTF-13`).
- **Alerts.** Each domain declares its kinds and one source (*Alerts*, below).
- **Who receives.** The app's `NotificationRecipientsPort` turns a person or a team into people with contact and locale. Organizations and permissions live in IAM.
- **What a row opens.** Each app maps it to its own screen (`NTF-12`).

## The model

```text
person (user_id, text) ──┬──< notification               one per fact and person, key unique
                         │     organization_id?  workspace_id?  actor_user_id?  audience?
                         │     topic · category · payload
                         │
                         ├──< notification_preference    only what a person changed
                         │     organization_id? (null = their own) × audience? × category × channel
                         │     (in_app · email · whatsapp · push), enabled
                         │
                         └──< notification_push_device   one per platform × token

notification_delivery     one per channel × topic × recipient × fact, key unique
                          channel (email · whatsapp · push) · recipient · status

topic catalogue (code, NTF-13)   each domain's notifications/: topic → category ·
                                 audience · mandatory · recipients · payload schema · channels · templates
alerts (code, NTF-16)            each domain's notifications/: alert kinds → category ·
                                 audience · level · variables; one source → one SQL
                                 statement → rows (alert_id, subject_id, since, variables)
                                 — computed on read, no table, no cache
```

`user_id`, `organization_id`, `workspace_id` and `actor_user_id` are text with
no foreign key: the library does not know the project's tables. The schema
builder adds `is_test` to every table.

## The tables

### `notification`

The in-app inbox: one thing the product told one person. Written only when the
topic has the `inApp` channel and the person's `in_app` switch is on.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `notification_id` | text | no | Prefixed id `ntf_…` |
| `user_id` | text | no | The person, taken from the session on every read (`NTF-2`) |
| `organization_id` | text | yes | Null = the person's own, such as a sign-in; shows in every organization's inbox (`NTF-5`) |
| `workspace_id` | text | yes | Where it happened; null = not about one workspace |
| `actor_user_id` | text | yes | Who caused it, as `send` gave it; null = a job or the system |
| `audience` | text | yes | The topic's `audience`: which app shows it; null = every app |
| `topic` | text | no | Catalogue topic id (`NTF-13`): `shipping.shipment_delivered` |
| `category` | text | no | The topic's category at the time; preferences group by it |
| `payload` | jsonb | no | The topic's payload at `send`, frozen; never reread from the domain (`NTF-4`) |
| `key` | text | no | `<topic>:<user_id>:<identifier>`, the same on every redelivery (`NTF-3`) |
| `is_test` | boolean | no | Written by a test run |
| `read_at` | timestamptz | yes | Null = unread; "Mark as unread" sets it back to null (`NTF-10`) |
| `dismissed_at` | timestamptz | yes | Null = in the inbox; set by "Dismiss" (`NTF-6`) |
| `created_at` | timestamptz | no | When it arrived; the list shows newest first |

Lifecycle: no audit columns. The library's worker inserts it; only the person marks it read, unread or dismissed.

- **Unique** `key` (`notification_key_key`)
- **Index** `(user_id, created_at desc, notification_id desc)` — the inbox

```json
{
  "notification_id": "ntf_00VU8OFxwx0j8LpuqA6fagb3",
  "user_id": "usr_00VU7IeUydeLUNLhxLSmCl6u",
  "organization_id": "org_00VU7Pq2oQdLrS8yW1xZ3aBc",
  "workspace_id": "wks_00VU7TSdMHNZ7cw5Xk7a04ah",
  "actor_user_id": null,
  "audience": "customer",
  "topic": "shipping.shipment_delivered",
  "category": "shipping",
  "payload": {"shipment_id": "shp_00VU6g7JwTNtNko3zjnyv6FP", "product_name": "Mochila 20 L"},
  "key": "shipping.shipment_delivered:usr_00VU7IeUydeLUNLhxLSmCl6u:shp_00VU6g7JwTNtNko3zjnyv6FP",
  "is_test": false,
  "read_at": null,
  "dismissed_at": null,
  "created_at": "2026-09-20T12:04:11.000Z"
}
```

### `notification_delivery`

One e-mail, WhatsApp message or push sent for a fact. It has no link to
`notification`: a contact with no account gets a delivery and no inbox row, and
a topic without `inApp` still delivers.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `notification_delivery_id` | text | no | Prefixed id `ntd_…` |
| `user_id` | text | yes | The person; null for a contact with no account |
| `workspace_id` | text | yes | As `send` gave it |
| `key` | text | no | `<channel>:<topic>:<recipient>:<identifier>`; sent once per key (`NTF-7`) |
| `channel` | text | no | `email` · `whatsapp` · `push` |
| `topic` | text | no | Catalogue topic id |
| `recipient` | text | no | The person's id, the push device's id, or a contact's address or number |
| `attempts` | integer | no | Claims made: `1` on the first; each takeover adds one |
| `error_code` | text | yes | Last failure's code, from the provider or the library; null = none |
| `provider_message_id` | text | yes | The provider's id (SES message, Meta `wamid`, `apns-id`); null until sent |
| `is_test` | boolean | no | Written by a test run |
| `status` | text | no | `sending` (claimed) · `sent` · `failed` |
| `lease_expires_at` | timestamptz | yes | The claiming worker holds it until then (60 s); then another may take over |
| `sent_at` | timestamptz | yes | Null until the provider accepted it |
| `created_at` | timestamptz | no | First claim |
| `updated_at` | timestamptz | no | Last claim or outcome |

Lifecycle: no audit columns, no soft delete. The worker writes it, and it is kept.

- **Unique** `key` (`notification_delivery_key_key`)
- **Index** `(status, updated_at)` (`notification_delivery_status_index`)

```json
{
  "notification_delivery_id": "ntd_00VU79FlwCrsMSyJLRIeVDbt",
  "user_id": "usr_00VU7IeUydeLUNLhxLSmCl6u",
  "workspace_id": "wks_00VU7TSdMHNZ7cw5Xk7a04ah",
  "key": "email:shipping.shipment_delivered:usr_00VU7IeUydeLUNLhxLSmCl6u:shp_00VU6g7JwTNtNko3zjnyv6FP",
  "channel": "email",
  "topic": "shipping.shipment_delivered",
  "recipient": "usr_00VU7IeUydeLUNLhxLSmCl6u",
  "attempts": 1,
  "error_code": null,
  "provider_message_id": "0100018f2c3e-4f2a",
  "is_test": false,
  "status": "sent",
  "lease_expires_at": "2026-09-20T12:05:11.000Z",
  "sent_at": "2026-09-20T12:04:12.000Z",
  "created_at": "2026-09-20T12:04:11.000Z",
  "updated_at": "2026-09-20T12:04:12.000Z"
}
```

### `notification_preference`

A person's switch for one category on one channel (`NTF-8`). No row means on.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `notification_preference_id` | text | no | Prefixed id `ntp_…` |
| `user_id` | text | no | Owner; written only from the session |
| `organization_id` | text | yes | From the session of an organization-scoped app; null = the person's own, everywhere |
| `audience` | text | yes | The app the switch is for; null = the topics of every app |
| `category` | text | no | Catalogue category |
| `channel` | text | no | `in_app` · `email` · `whatsapp` · `push` |
| `enabled` | boolean | no | False = the category no longer reaches this channel; true = turned on again |
| `is_test` | boolean | no | Written by a test run |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write instant |

Lifecycle: no audit columns, no soft delete.

- Two apps using one category keep separate switches.
- **Unique** `(user_id, organization_id, audience, category, channel)` NULLS NOT DISTINCT (`notification_preference_scope_key`, PostgreSQL 15+): the person's own switch is also one row

```json
{
  "notification_preference_id": "ntp_00VU7uaDQC7YYY2Q39DyBwrz",
  "user_id": "usr_00VU7IeUydeLUNLhxLSmCl6u",
  "organization_id": null,
  "audience": "customer",
  "category": "shipping",
  "channel": "email",
  "enabled": false,
  "is_test": false,
  "created_at": "2026-09-21T08:15:00.000Z",
  "updated_at": "2026-09-21T08:15:00.000Z"
}
```

### `notification_push_device`

A device a person registered for push.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `notification_push_device_id` | text | no | Prefixed id `npd_…` |
| `user_id` | text | no | The person it belongs to now |
| `audience` | text | no | The app it was registered from: the route's audience |
| `platform` | text | no | `apns` · `fcm` |
| `token` | text | no | The provider's device token; never returned by the API |
| `invalidation_reason` | text | yes | Why the provider refused it, in its words |
| `is_test` | boolean | no | Written by a test run |
| `revoked_at` | timestamptz | yes | The person removed it |
| `invalidated_at` | timestamptz | yes | A provider refused the token for good |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write instant |

Lifecycle: kept when revoked or invalidated (`NTF-15`).

- **Unique** `(platform, token)` (`notification_push_device_platform_token_key`)
- **Index** `(user_id)` (`notification_push_device_user_id_index`)

```json
{
  "notification_push_device_id": "npd_00VU7Qm3kZ1x8YtRaB2cDe4F",
  "user_id": "usr_00VU7IeUydeLUNLhxLSmCl6u",
  "audience": "customer",
  "platform": "apns",
  "token": "a1b2c3d4e5f60718293a4b5c6d7e8f90a1b2c3d4e5f60718293a4b5c6d7e8f9",
  "invalidation_reason": null,
  "is_test": false,
  "revoked_at": null,
  "invalidated_at": null,
  "created_at": "2026-09-21T08:15:00.000Z",
  "updated_at": "2026-09-21T08:15:00.000Z"
}
```

## Alerts — calculated, never stored

An alert is what is open for a person to do **right now**, such as an invoice
past due. It is the domain's own data, computed on read (`NTF-16`).

```ts
// domains/billing/src/notifications/alerts/invoice-past-due.alert.ts — the kind
export const invoicePastDueAlert = defineNotificationAlert({
  id: 'billing.invoice_past_due',
  category: 'billing',
  audience: 'console',
  level: 'critical',                          // 'critical' | 'warning' | 'info'
  permission: 'console:invoice.read',
  variables: z.object({ invoice_number: z.string(), amount: z.number() }),
  action: { kind: 'open', to: (alert) => `/billing/invoices/${alert.subject_id}` },
})

// domains/billing/src/notifications/billing.alerts.ts — the domain's one statement
export const billingAlertSource = defineNotificationAlertSource({
  alerts: [invoicePastDueAlert, paymentMethodExpiringAlert],
  query: (scope) => sql`
    select 'billing.invoice_past_due' as alert_id, invoice_id as subject_id, due_at as since,
           jsonb_build_object('invoice_number', number, 'amount', amount_due) as variables
      from invoice where organization_id = ${scope.organization_id} and status = 'open' and due_at < now()
    union all
    select 'billing.payment_method_expiring', payment_method_id, null, jsonb_build_object('last4', last4)
      from payment_method where organization_id = ${scope.organization_id} and expires_at < now() + interval '30 days'
  `,
})
```

**Declaring**

- Each kind lives in `domains/<domain>/src/notifications/alerts/<name>.alert.ts` (`defineNotificationAlert`).
- Each domain has **one source**, in `domains/<domain>/src/notifications/<domain>.alerts.ts` (`defineNotificationAlertSource`). Every alert belongs to exactly one source.
- The apps register the sources in `NotificationsModule.forRoot({ alertSources: [...] })`.

**The source's `query(scope)`**

- One SQL statement built with drizzle's `sql`, the kinds joined by `union all`. PostgreSQL only.
- The scope's values are bound, never concatenated.
- It returns exactly `alert_id`, `subject_id`, `since` (timestamptz or null) and `variables` (jsonb).
- It reads and never writes. Joins with other domains' tables follow the usual read rules.
- Each source has a test on a real database.

**Reading: `GET /notification-alerts`**

- The library serves it (`/contract`, `/routes`) per audience, with the project's permission.
- It runs every source of the audience in one `Promise.all` and checks each row against its alert. An unknown `alert_id`, or variables the schema refuses, fail the whole list.
- It keeps only the alerts the person's permission allows.
- It answers `{ alert_id: '<id>:<subject_id>', id, category, level, since, variables, action }`, ordered critical → warning → info, oldest first.

## Variants

The tables are the same in every project. A scope the project does not have is
never written.

| The project | What changes |
| --- | --- |
| No workspaces | `workspace_id` is always null, and no recipient is a workspace's team |
| No organizations | `organization_id` and `workspace_id` are always null. Recipients are a person, or who holds a role of an audience (`10-model-iam.md`, *People only*). Preferences are only the person's own |
| No push | No topic declares `push`; `notification_push_device` stays empty |
| No inbox in the app | No topic declares `inApp`; `notification` stays empty. Preferences and deliveries remain |
| E-mail optional | A person may have only a phone. A topic that must reach everyone declares a channel each contact can receive |

## Invariants

| ID | Law (one line) | Class | Gate |
| --- | --- | --- | --- |
| NTF-1 | One row per person and fact, never one row with a recipient list (`REL-2`). The app's `NotificationRecipientsPort`, called in the worker, resolves a team (`{ organization_id }`, `{ workspace_id }`) into people. | constitutional | `manual` |
| NTF-2 | Every inbox read filters by the session's `user_id` and the route's audience, plus rows with `audience` null. No filter comes from the client. Another person's row, or another app's, answers 404. | constitutional | `manual` |
| NTF-3 | `key` is `<topic>:<user_id>:<identifier>`, unique over every row. The identifier is the caller's fact (`eventIdentifier(…)`, `TAB-14`, `ARC-IDM-2`). A redelivery gets the existing row and writes nothing; a dismissed row is never rewritten. | constitutional | `manual` |
| NTF-4 | The row stores `topic` and `payload`, never title, body, link or language. The app renders in-app text in its own locale; the worker renders the other channels at send, in the recipient's locale. Nothing rendered is stored. | constitutional | `manual` |
| NTF-5 | `audience` is the topic's, so each app's inbox shows its own topics. `workspace_id` and `organization_id` are the ones `send` gave. | constitutional | `manual` |
| NTF-6 | Rows and their deliveries are kept indefinitely (`ARC-DAT-1`, `ARC-DAT-2`). "Dismiss" only sets `dismissed_at`. The list shows dismissed rows only when asked (`include_dismissed`). | constitutional | `manual` |
| NTF-7 | One delivery per `<channel>:<topic>:<recipient>:<identifier>`, claimed before it is sent. Retries are bounded by the queue's `maxReceive`, then go to the DLQ (`ARC-RES-3`, `ARC-RES-5`). | constitutional | `manual` |
| NTF-8 | Every switch is on by default; a preference row exists only where a person changed it. A `mandatory` topic ignores preferences. | constitutional | `manual` |
| NTF-9 | A channel is written only while its switch is on: `in_app` off records no inbox row; `email`, `whatsapp` or `push` off sends nothing there. Turning a switch off hides nothing already recorded. | constitutional | `manual` |
| NTF-10 | "Mark all as read" touches exactly the person's unread rows of the route's audience. Opening a row does not mark it read; the app decides. | constitutional | `manual` |
| NTF-11 | Only the library writes these tables. No domain writes them, and no project declares a `notification` domain. The project's migrations create them from `notificationTables`. | constitutional | `manual` |
| NTF-12 | Each app maps `topic` + `payload` to its own route; no URL, path or token is stored (`ARC-SEC-7`). A `payload` never holds a secret, and is escaped when painted (`ARC-SEC-10`). | constitutional | `manual` |
| NTF-13 | The topic catalogue is a closed code set (`TAB-4`, `TAB-10`). Each domain's `notifications/` declares its topics, listed for the apps' `forRoot({ topics })`. | constitutional | `manual` |
| NTF-14 | An app has one effective switch per category and declared channel (`effectivePreferences`, `notificationPreferenceCatalog`). It is on unless a row turns it off, and `mandatory` when every topic behind it is. | constitutional | `manual` |
| NTF-15 | A device is one row per `(platform, token)`, never deleted. "Revoke" sets `revoked_at`. A provider's definitive refusal sets `invalidated_at` and does not fail the run. | constitutional | `manual` |
| NTF-16 | An alert is always calculated by its domain's one source when `GET /notification-alerts` is read. It is never stored: no alert table, no row in `notification`, no cache, no "opened"/"resolved" event. What is no longer open is not returned. | constitutional | `manual` |

**How it applies**

- `NTF-5`: an organization-scoped app, such as the console, lists, counts and marks only the session organization's rows and those of no organization. Another organization's row answers 404.
- `NTF-7`: the first claim inserts the delivery as `sending`, with a 60 s lease.
- `NTF-7`: a claim of a `sent` delivery is skipped. A claim of one another worker holds gets `busy` and is retried.
- `NTF-7`: a `failed` delivery or an expired lease is taken over by one worker only, with `attempts` + 1.
- `NTF-8`: a switch is one category on one channel, for the person or for one organization. The organization's overrides the person's own there.
- `NTF-8`: a switch whose every topic is mandatory is locked (`notifications.preference_invalid`).
- `NTF-11`: the worker writes inbox rows and deliveries, after the producer's commit (`ARC-CON-5`). The person-side services write the read and dismissed marks, the preferences and the devices.
- `NTF-12`: a topic that carries a code or a link (sign-in code, invitation) declares no `inApp` channel, so it is never stored.
- `NTF-13`: `defineTopic` takes the id `<domain>.<name>`, `category`, `audience?`, `mandatory`, `recipients`, the `payload` Zod schema (validated at `send`), and the `channels` with their templates.
- `NTF-13`: only optional payload fields are added (`ARC-CTR-6`). Removing, retyping or requiring a field makes a new topic. A retired topic stays registered while its rows are kept.
- `NTF-14`: the route saves the person's changes all at once.
- `NTF-15`: registering a token again moves it to that person and app and makes it active.
- `NTF-15`: a push goes only to devices of the apps that show the topic. A topic with no audience goes to the person's devices of every app.

## Across domains

- Offers: the inbox, preference, push-device and alert routes per audience (`notificationRoutes`, `NotificationRoutesModule`), with the project's permissions.
- Each domain sends its own topics with `notificationService.send`, and never imports another's topics, templates or alerts.
- Reads people through the app's `NotificationRecipientsPort`, which asks IAM (`10-model-iam.md`): contact, locale, and the members of an organization or workspace holding a permission.
- Consumes nothing. No topic answers a domain event: the operation that holds the fact sends its topic (`turystack-backend-pattern` › `EVT-4`).

### The base domains' topics

Each topic lives in the `notifications/` of the domain that sends it, with the
id `<domain>.<name>` (`billing.payment_failed`, `iam.member_invited`).

- The base categories are `billing`, `members`, `security` and `data_transfer`, all on by default.
- Every topic below goes out on `in_app` and `email`; `email_changed` only on `email`.
- Security topics carry no workspace and no audience, so they show in every app's inbox.

| Topic | Category | Payload |
| --- | --- | --- |
| `payment_succeeded` | `billing` | `invoice_id`, `payment_id`, `invoice_number`, `amount`, `currency` |
| `payment_failed` | `billing` | `invoice_id`, `payment_id`, `invoice_number`, `amount`, `currency`, `failure_code`, `last4`?, `next_retry_at`? |
| `payment_refunded` | `billing` | `invoice_id`, `payment_id`, `amount`, `currency` |
| `boleto_issued` | `billing` | `invoice_id`, `payment_id`, `amount`, `currency`, `boleto_line`, `due_at` |
| `pix_expired` | `billing` | `invoice_id`, `payment_id`, `amount`, `currency` |
| `subscription_activated` | `billing` | `subscription_id`, `product_name`, `current_period_ends_at` |
| `subscription_past_due` | `billing` | `subscription_id`, `invoice_id`, `access_ends_at` |
| `subscription_change_scheduled` | `billing` | `subscription_id`, `product_name`, `scheduled_at` |
| `subscription_changed` | `billing` | `subscription_id`, `product_name` |
| `subscription_cancel_scheduled` | `billing` | `subscription_id`, `cancel_at` |
| `subscription_reactivated` | `billing` | `subscription_id`, `current_period_ends_at` |
| `subscription_ended` | `billing` | `subscription_id`, `ended_at` |
| `trial_ending` | `billing` | `subscription_id`, `trial_ends_at` |
| `payment_method_expiring` | `billing` | `payment_method_id`, `brand`, `last4`, `exp_month`, `exp_year` |
| `mandate_revoked` | `billing` | `payment_method_id`, `institution` |
| `member_invited` | `members` | `invitation_id`, `email`, `role_name` — for inviters except the one who invited |
| `member_joined` | `members` | `membership_id`, `role_name` — for the invitation's `created_by` |
| `new_sign_in` | `security` | `session_id`, `method`, `device`, `location`, `signed_in_at` — new device, not first (`IAM-22`) |
| `password_changed` | `security` | `changed_at` |
| `email_changed` | `security` | `email` (new address); also sent to the previous verified one |
| `social_identity_linked` | `security` | `provider` |
| `export_ready` | `data_transfer` | `data_transfer_job_id`, `resource`, `format`, `row_count`, `file_name` |
| `export_failed` | `data_transfer` | `data_transfer_job_id`, `resource`, `failure_code` |
| `import_finished` | `data_transfer` | `data_transfer_job_id`, `resource`, `row_count`, `succeeded_count`, `failed_count` (`DTR-6`) |
| `import_failed` | `data_transfer` | `data_transfer_job_id`, `resource`, `failure_code` |

`?` marks a nullable field: `last4` is null unless a card, `next_retry_at` when
no retry is scheduled. Every `security` topic is mandatory: it declares
`mandatory: true` (`NTF-8`).

## Not in the library

`@turystack/nestjs-notifications` does not implement the items below. A project
does not add them by recreating the tables; one that needs them asks for the
library to grow them.

- On `notification`: `updated_at`, `updated_by`, `deleted_by`, foreign keys to `user`, `organization` and `workspace`, and checks tying `audience` and `workspace_id` to the organization.
- Preferences per topic, `frequency` (`instant` · `weekly`), digestible topics, the Monday 09:00 digest in `user.time_zone`, and the delivery's `scheduled_at`.
- An `in_app` mute that also hides rows already recorded, until unmuted.
- On the delivery: `notification_id`, `provider`, and the `queued` and `skipped` statuses.
- Partial indexes for the inbox and the bell count.
- Erasure of a person's or an organization's rows before IAM's.
- A discriminated union of topics in OpenAPI: the routes return `payload` as an object.
