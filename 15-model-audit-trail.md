# Model · Audit Trail

**Rules defined here:** `ADT-1` … `ADT-6` · `ADT-9` · `ADT-10`.

**Retired ids:** `ADT-7` is retired; never reuse the number. `ADT-8` is retired;
never reuse the number.

## What it is for

Who changed what, when and from where, for every action the product declares
(`ARC-SEC-9`). An organization's administrator reads changes to their
organization's data. The platform operator reads every organization's, plus changes
to people's own accounts.

The catalogue covers every write a person performs: each POST, PUT, PATCH and DELETE
of every audience. Exceptions are listed with their reason.
`gate:write-operation-effects` checks it against the docs' coverage tables
(`turystack-blueprint` › `DOC-15`).

## The model

```text
organization? ──< audit_event >── user?      actor_user_id — who (TAB-11)
workspace?    ──┘      │     └─── session?   the sign-in they acted through
                       │
                       action        the catalogue (ADT-3)
                       actor_kind    user · operator · system · provider
                       subject       ids it was about — no constraint (ADT-4)
                       changes       { field: { before, after } }

producing domain ── commits, then publishes the fact (ARC-CON-5)
                        └──> audit handler ──> audit_event (fact_reference <action>:<fact id>)
```

## The tables

### `audit_event`

One committed action, append-only. Scoped by the organization whose data changed (`ADT-5`).

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `audit_event_id` | text | no | Prefixed id `aud_…`; cursor tie-breaker after `occurred_at` |
| `organization_id` | text → `organization` | yes | Whose data changed; null = person's own account. RESTRICT |
| `workspace_id` | text → `workspace` | yes | Workspace narrowing; null = not one workspace's. RESTRICT |
| `actor_user_id` | text → `user` | yes | Person who acted; null = system or provider. RESTRICT |
| `session_id` | text → `session` | yes | Session acted through; null = none. RESTRICT |
| `action` | text | no | One action of the catalogue (`ADT-3`) |
| `actor_kind` | text | no | `user` · `operator` · `system` · `provider` (`ADT-6`) |
| `subject` | jsonb | no | Ids the action declares, plus naming values, unconstrained |
| `changes` | jsonb | no | `{ field: { before, after } }`; `{}` when nothing declared changed |
| `ip_address` | text | yes | Request origin; null = no person's request, or unknown |
| `user_agent` | text | yes | Browser's agent string; null as `ip_address` |
| `fact_reference` | text | no | `<action>:<fact id>`, same on every redelivery; the library's column (`TAB-14`) |
| `occurred_at` | timestamptz | no | Commit instant by the producer's clock; the list orders by it |
| `created_at` | timestamptz | no | When the trail wrote the row, after `occurred_at` |
| `updated_at` | timestamptz | no | Always equal to `created_at` (`ADT-1`); kept for `TAB-3` |

Lifecycle: No `deleted_*`, no audit trio — append-only, handler-written.

- **Unique** `nulls not distinct (organization_id, fact_reference)`
- **Check** `(actor_user_id is not null) = (actor_kind in ('user','operator'))`
- **Check** `session_id is null or actor_user_id is not null`
- **Check** `actor_kind in ('user','operator') or num_nonnulls(ip_address, user_agent) = 0`
- **Check** `workspace_id is null or organization_id is not null`
- **Index** `(organization_id, occurred_at desc, audit_event_id desc)` — the list and its cursor
- **Index** `(organization_id, action, occurred_at desc)` — the action filter
- **Index** `(actor_user_id, occurred_at desc)` — the actor filter
- **Index** GIN `subject` (`jsonb_path_ops`) — one record's history

```json
{
  "audit_event_id": "aud_00VUAouEihBIimwHdBq1evD6",
  "organization_id": "org_00VUA9cP2h1otgzsCT9Feqrf",
  "workspace_id": null,
  "actor_user_id": "usr_00VUB0JpgVqRpleyzLpp1cZC",
  "session_id": "ses_00VUC4VtIHn2MlEm9OqUFtKb",
  "action": "member_role_changed",
  "actor_kind": "user",
  "subject": {
    "membership_id": "mbr_00VUBBC8860NaHmeg4AsVCzs",
    "user_id": "usr_00VUBCKtExusvoMgdC78NY18"
  },
  "changes": {
    "role_id": {
      "before": "rol_00VUAqv6eWh9smJ1DKDe1Piq",
      "after": "rol_00VUAnlTcvhEMqGLeg9qwrWC"
    },
    "role_name": {
      "before": "Member",
      "after": "Owner"
    }
  },
  "ip_address": "189.40.12.80",
  "user_agent": "Mozilla/5.0 (Macintosh) Chrome/128.0",
  "fact_reference": "member_role_changed:mbr_00VUBBC8860NaHmeg4AsVCzs#2026-09-24T16:02:08.000Z",
  "occurred_at": "2026-09-24T16:02:08.000Z",
  "created_at": "2026-09-24T16:02:09.000Z",
  "updated_at": "2026-09-24T16:02:09.000Z"
}
```

## Variants

The library declares the columns. A scope the project does not have is never
written, and its reads leave.

| The project | What changes |
| --- | --- |
| No workspaces | `workspace_id` is always null; the organization reads its whole trail |
| No organizations | `organization_id` and `workspace_id` are always null (`ADT-5`). Only the backoffice reads the trail. A product that shows people their own activity reads by `actor_user_id`, from the session |
| Something narrower than a workspace, or beside it | The project declares its own scope column in the library's table: nullable, set only with an organization |
| No audit | No table and no catalogue; the `TAB-9` columns stay |

## Invariants

| ID | Law (one line) | Class | Gate |
| --- | --- | --- | --- |
| ADT-1 | `audit_event` is append-only: no person or job updates, withdraws or deletes a row. No surface creates, edits or deletes an event. | constitutional | `manual` |
| ADT-2 | Producers publish the fact after commit (`ARC-CON-5`), and the handler writes it idempotently (`ARC-IDM-2`). Delivery is at-most-once: facts are never stored. A no-change action (a download) publishes before answering. | constitutional | `manual` |
| ADT-3 | The action catalogue is a closed set in code (`TAB-4`), named `<subject>_<past participle>`. Each action declares its subject schema, changed fields, read scope and actors, validated on write. | constitutional | `manual` |
| ADT-4 | What an event is about lives in `subject`, unconstrained, never an FK nor `target_type` + `target_id`. This is a written exception to `REL-2` and `REL-6`, so the trail outlives the rows it names (`REL-5`). | constitutional | `manual` |
| ADT-5 | `organization_id` is the organization whose data changed, whoever acted. It is null only for a person's own account (`user`, `session`, `user_social_identity`). `workspace_id` is set only with it. | constitutional | `manual` |
| ADT-6 | The actor comes from the authenticated context (`ARC-SEC-1`). `actor_user_id` is set exactly for `user` and `operator`. Session, address and agent are null when no request of the person carried the change. | constitutional | `gate:audit-actor-from-envelope` |
| ADT-9 | Each surface has one list and one read by id. `console` (`console:audit.read`) reads the session organization's events; `backoffice` (`backoffice:audit.read`) reads all, account-level included. By id refuses another organization's (`SCP-7`). | constitutional | `manual` |
| ADT-10 | The trail is a record, never state: no domain reads it to decide. It replaces no `TAB-9` column. It holds only catalogue actions, and no read except a declared sensitive download. | constitutional | `manual` |

**How it applies**

- `ADT-2`: the fact carries actor, session, address, agent, subject and before/after.
- `ADT-3`: schemas only add optional fields (`ARC-CTR-6`). Retired actions stay while rows exist.
- `ADT-5`: a no-change action is read in its job's organization.
- `ADT-9`: when the session carries a workspace, `console` reads only that workspace's events and
  the organization-wide ones.

## Across domains

- Consumes the facts IAM, billing and data transfer publish; no domain inserts or reads `audit_event`.
- Exposes the catalogue in OpenAPI as a union over `action`, with a catch-all member.
- Reads IAM only for Identities: a join brings the actor and the subject of each row (`IAM-18`, `ARC-CTR-3`).
- Notification and storage declare no actions; a domain wanting a download recorded declares it.
- Seeded catalogue actions, which the product extends (`deal_stage_changed`):

| Domain · read in | Actions |
| --- | --- |
| IAM · the organization (workspace ones also that workspace) | `organization_updated`, `workspace_created`/`_updated`/`_deleted`, `member_invited`, `invitation_revoked`, `member_joined`, `member_role_changed`, `member_suspended`/`_reactivated`/`_removed`, `role_created`/`_updated`/`_deleted` |
| IAM · account-level | `password_changed`, `email_changed`, `social_identity_linked`/`_unlinked`, `session_revoked` (`system` on refresh reuse) |
| Billing · the seller (`BIL-1`) | `billing_seller_updated`, `product_created`/`_updated`, `price_created`/`_archived`, `coupon_created`/`_archived`, `billing_buyer_created`/`_updated`, `payment_method_added`/`_removed`/`_default_changed`, `subscription_changed`/`_change_scheduled`/`_cancel_scheduled`/`_reactivated`/`_canceled`, `invoice_voided`, `payment_succeeded`/`_failed` (`provider`), `payment_refunded` |
| Data transfer · the job's organization and workspace | `export_started`, `import_started`, `export_downloaded` |
