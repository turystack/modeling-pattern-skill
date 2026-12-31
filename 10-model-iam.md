# Model · IAM

**Rules defined here:** `IAM-1` … `IAM-14` · `IAM-18` … `IAM-29`.

## What it is for

Who a person is (`user`), where they act (`membership`, the only link to an
organization), and what they may do there (`role` → `permission`, resolved at
sign-in into the session). `auth` proves identity; every audience with a
session reads scope and permissions from here.

- The CLI generates this model literally for `auth`, `console` and `backoffice`. A difference is a bug in one of the two.
- Every audience but `auth` acts inside an organization. A buyer is an organization too (`BIL-25`).
- Tables are declared with the `iam_` prefix (`TAB-2`); this file names them by entity. Keys carry no prefix: `iam_user.user_id`.

Two libraries own tables of the IAM database that are not modelled here:

- `oauth_store_record`, OAuth sign-ins in progress: `oauthStoreTables(schema)` of `@turystack/nestjs-oauth`, read by `PostgresqlOAuthCodeStore`.
- `test_run` · `test_run_entry`, the test ledger: `testAudienceTables` of `@turystack/nestjs-testing/postgresql`.

## The model

```text
organization ──┬──< workspace
  kind:        ├──< membership >── user ──┬──< user_social_identity
  customer     │         │                ├──< otp
  platform     │         │                └──< session ──> organization?, workspace?
               └──< invitation                  one per sign-in per OAuth client
                          │
                    role ─┘   membership and invitation carry one role each
                     │
                     └──< role_permission >── permission   key <audience>:<resource>.<action>

role.kind   environment    every organization, shipped by the product
            organization   one organization, written by the customer
            platform       the platform only
```

A person holds at most one membership per scope: the organization, or one
workspace in it.

## The tables

### `user`

The person. Not scoped to an organization (`SCP-1` exception).

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `user_id` | text | no | Prefixed id `usr_…` |
| `name` | text | no | Display name |
| `email` | text | no | Lower-cased before every write; unique globally (`IAM-10`) |
| `phone` | text | yes | E.164; null means none given |
| `password_hash` | text | yes | Null means social or code sign-in only (`IAM-8`) |
| `time_zone` | text | no | IANA zone, in its canonical spelling |
| `locale` | text | no | BCP 47; language of codes, invitations and e-mail (`NTF-4`) |
| `failed_sign_in_attempts` | integer | no | Wrong passwords since the last right one, default `0` (`IAM-25`) |
| `email_verified_at` | timestamptz | yes | Null means unverified |
| `phone_verified_at` | timestamptz | yes | Null means unverified (`IAM-11`) |
| `password_changed_at` | timestamptz | yes | Null means never set (`IAM-22`) |
| `last_signed_in_at` | timestamptz | yes | Null means never signed in |
| `sign_in_unlocks_at` | timestamptz | yes | Password sign-in is refused until then; null means not locked (`IAM-25`) |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write instant |
| `deleted_at` | timestamptz | yes | Null means live (`ARC-DAT-4`) |
| `created_by` | text | yes | Null when the person signed themselves up |
| `updated_by` | text | yes | Last writer; null means seed or job |
| `deleted_by` | text | yes | Who withdrew it; null while live |

- **Unique** `(email)` · `(phone) where phone is not null`
- Sign-up takes the browser's `time_zone`, or `UTC` when the server does not recognise it; an unknown zone never blocks sign-up. A change on the profile refuses one.

```json
{
  "user_id": "usr_00VTzkOEyE9SeFK6Zu8GaYEK",
  "name": "Alice Ramos",
  "email": "alice@acme.com",
  "phone": "+5511998877665",
  "password_hash": "$argon2id$v=19$…",
  "time_zone": "America/Sao_Paulo",
  "locale": "pt-BR",
  "failed_sign_in_attempts": 0,
  "email_verified_at": "2026-09-01T14:22:10.000Z",
  "phone_verified_at": null,
  "password_changed_at": "2026-09-01T14:20:02.000Z",
  "last_signed_in_at": "2026-09-07T09:41:33.000Z",
  "sign_in_unlocks_at": null,
  "created_at": "2026-09-01T14:20:02.000Z",
  "updated_at": "2026-09-07T09:41:33.000Z",
  "deleted_at": null,
  "created_by": null,
  "updated_by": null,
  "deleted_by": null
}
```

### `user_social_identity`

A provider a person signs in with. Owned by `user`.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `user_social_identity_id` | text | no | Prefixed id `usi_…` |
| `user_id` | text → `user` | no | Owner (`REL-5`) |
| `provider` | text | no | `apple` · `facebook` · `google` · `microsoft` |
| `provider_user_id` | text | no | The provider's subject; stable across e-mail changes |
| `provider_email` | text | yes | As asserted at link, never verified; null means none asserted |
| `last_used_at` | timestamptz | yes | Last sign-in through it; null means never used |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write instant |
| `created_by` | text | yes | Null means seed or job |
| `updated_by` | text | yes | Last writer; null means seed or job |

Lifecycle: No `deleted_*`. Unlinking deletes the row, so it can be linked again.

- **Unique** `(provider, provider_user_id)`, global (`TAB-12`)

```json
{
  "user_social_identity_id": "usi_00VU0UiVcEd7DP5cnXWodP0H",
  "user_id": "usr_00VTzkOEyE9SeFK6Zu8GaYEK",
  "provider": "google",
  "provider_user_id": "104729183746501928374",
  "provider_email": "alice@acme.com",
  "last_used_at": "2026-09-07T09:41:33.000Z",
  "created_at": "2026-09-03T11:02:47.000Z",
  "updated_at": "2026-09-07T09:41:33.000Z",
  "created_by": "usr_00VTzkOEyE9SeFK6Zu8GaYEK",
  "updated_by": "usr_00VTzkOEyE9SeFK6Zu8GaYEK"
}
```

### `otp`

A one-time code for one purpose. Owned by `user`.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `otp_id` | text | no | Prefixed id `otp_…` |
| `user_id` | text → `user` | no | Owner |
| `purpose` | text | no | `email_change` · `email_verification` · `phone_verification` · `password_reset` · `sign_in` |
| `channel` | text | no | `email`: the only channel until an SMS transport exists |
| `target` | text | no | Address or number it went to (`IAM-12`) |
| `code_hash` | text | no | Hashed (`TAB-8`) |
| `attempts` | integer | no | Failed verifications, default `0` (`IAM-6`) |
| `expires_at` | timestamptz | no | The code's deadline |
| `consumed_at` | timestamptz | yes | Null means still usable (`IAM-6`) |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write instant |

Lifecycle: Only `created_at`, `updated_at`; the actor is `user_id`. Rows are kept, never withdrawn.

- **Index** `(user_id, purpose) where consumed_at is null`
- **Index** `(purpose, target, created_at)` — the issue limit (`IAM-24`)

```json
{
  "otp_id": "otp_00VU1aNsW2lVGewQLlPEzFNa",
  "user_id": "usr_00VTzkOEyE9SeFK6Zu8GaYEK",
  "purpose": "sign_in",
  "channel": "email",
  "target": "alice@acme.com",
  "code_hash": "$argon2id$v=19$…",
  "attempts": 0,
  "expires_at": "2026-09-07T09:51:00.000Z",
  "consumed_at": null,
  "created_at": "2026-09-07T09:41:00.000Z",
  "updated_at": "2026-09-07T09:41:00.000Z"
}
```

### `session`

One sign-in of one person in one OAuth client, kept indefinitely (`IAM-22`).
"Where you're signed in" lists these rows.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `session_id` | text | no | Prefixed id `ses_…`; the access token carries it |
| `user_id` | text → `user` | no | Owner (`REL-5`), `ON DELETE CASCADE` |
| `organization_id` | text → `organization` | yes | Scope from sign-in (`IAM-7`); null means none chosen yet. `RESTRICT` |
| `workspace_id` | text → `workspace` | yes | Null means whole organization, or none. `ON DELETE RESTRICT` |
| `client` | text | no | `console` · `backoffice`: one per registered OAuth client; `checkout` when a product adds it |
| `method` | text | no | `password` · `social` · `code` |
| `refresh_token_hash` | text | no | Unsalted SHA256 hex of the current refresh token (`TAB-8`) |
| `previous_refresh_token_hash` | text | yes | Token the last rotation replaced; null before the first |
| `user_agent` | text | yes | As sent at sign-in; null when none |
| `device` | text | yes | Browser and OS family ("Chrome on macOS"); null without a user agent |
| `ip_address` | text | yes | Sign-in origin; null when unknown |
| `location` | text | yes | City, country from `ip_address`; null when unresolved |
| `revoke_reason` | text | yes | `sign_out` · `signed_out_elsewhere` · `password_changed` · `refresh_reuse`; null unless `revoked` |
| `status` | text | no | `active` · `revoked` · `expired` |
| `expires_at` | timestamptz | no | Refresh token deadline; each rotation moves it forward |
| `last_used_at` | timestamptz | no | The last refresh, shown as "Last active" |
| `revoked_at` | timestamptz | yes | Null unless `revoked`, like `revoke_reason` |
| `created_at` | timestamptz | no | The sign-in |
| `updated_at` | timestamptz | no | Last write instant |
| `updated_by` | text | yes | The person, revoking it from another session; null otherwise |

Lifecycle: No `created_by`: the owner creates it by signing in. No `deleted_*`.

- **Unique** `(refresh_token_hash)` · `(previous_refresh_token_hash) where previous_refresh_token_hash is not null` — the reuse lookup
- **Check** `workspace_id is null or organization_id is not null`
- **Check** `num_nonnulls(revoked_at, revoke_reason) in (0, 2)`
- **Check** `(status = 'revoked') = (revoked_at is not null)`
- **Index** `(user_id, last_used_at desc) where status = 'active'` — the list, which also filters `expires_at > now()`
- **Index** `(user_id, device)` — the new-device check (`IAM-22`)

```json
{
  "session_id": "ses_00VTzLx9UFqyobXogHV5CdNU",
  "user_id": "usr_00VTzkOEyE9SeFK6Zu8GaYEK",
  "organization_id": "org_00VU0eVwuaTQnipi0MvUIyd5",
  "workspace_id": null,
  "client": "console",
  "method": "code",
  "refresh_token_hash": "4b8e2f1a…8d5b",
  "previous_refresh_token_hash": null,
  "user_agent": "Mozilla/5.0 (Macintosh; …)",
  "device": "Chrome on macOS",
  "ip_address": "189.40.12.77",
  "location": "São Paulo, Brasil",
  "revoke_reason": null,
  "status": "active",
  "expires_at": "2026-09-14T09:41:33.000Z",
  "last_used_at": "2026-09-07T09:41:33.000Z",
  "revoked_at": null,
  "created_at": "2026-09-07T09:41:33.000Z",
  "updated_at": "2026-09-07T09:41:33.000Z",
  "updated_by": null
}
```

### `organization`

The tenant; the root of every scope.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `organization_id` | text | no | Prefixed id `org_…` |
| `kind` | text | no | `customer` (a tenant) · `platform` (`IAM-2`); no `personal` kind |
| `name` | text | no | What a person sees |
| `slug` | text | no | Unique globally: nothing above it to scope by |
| `workspace_mode` | text | no | `single` · `multi` (`IAM-9`) |
| `status` | text | no | `active` · `suspended`: people still authenticate, but no scope resolves |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write instant |
| `deleted_at` | timestamptz | yes | Null means live (`ARC-DAT-4`) |
| `created_by` | text | yes | Null for the platform organization and for a self-service sign-up |
| `updated_by` | text | yes | Last writer; null means seed or job |
| `deleted_by` | text | yes | Who withdrew it; null while live |

- **Unique** `(slug)`
- **Index** `(created_at) where is_test` — the Test Sweeper's read (`IAM-23`)

```json
{
  "organization_id": "org_00VU0eVwuaTQnipi0MvUIyd5",
  "kind": "customer",
  "name": "Acme Viagens",
  "slug": "acme-viagens",
  "workspace_mode": "multi",
  "status": "active",
  "created_at": "2026-08-12T10:00:00.000Z",
  "updated_at": "2026-09-01T14:20:02.000Z",
  "deleted_at": null,
  "created_by": null,
  "updated_by": "usr_00VTzkOEyE9SeFK6Zu8GaYEK",
  "deleted_by": null
}
```

### `workspace`

A division inside an organization; exists in both workspace modes.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `workspace_id` | text | no | Prefixed id `wks_…` |
| `organization_id` | text → `organization` | no | Owner (`REL-5`) |
| `name` | text | no | What a person sees |
| `slug` | text | no | Unique within the organization (`SCP-5`) |
| `is_default` | boolean | no | Where a session lands when none is picked; one per organization |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write instant |
| `deleted_at` | timestamptz | yes | Null means live (`ARC-DAT-4`) |
| `created_by` | text | yes | Null for the workspace created with the organization |
| `updated_by` | text | yes | Last writer; null means seed or job |
| `deleted_by` | text | yes | Who withdrew it; null while live |

- **Unique** `(organization_id, slug)` · `(organization_id) where is_default`

```json
{
  "workspace_id": "wks_00VU0cQuuewdLc3xv0fiOLzK",
  "organization_id": "org_00VU0eVwuaTQnipi0MvUIyd5",
  "name": "Operações",
  "slug": "operacoes",
  "is_default": true,
  "created_at": "2026-08-12T10:00:00.000Z",
  "updated_at": "2026-08-12T10:00:00.000Z",
  "deleted_at": null,
  "created_by": null,
  "updated_by": null,
  "deleted_by": null
}
```

### `membership`

A person holding a role in an organization, once access was claimed
(`IAM-13`). Owned by `organization`.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `membership_id` | text | no | Prefixed id `mbr_…` |
| `user_id` | text → `user` | no | The person |
| `organization_id` | text → `organization` | no | Never null (`IAM-1`) |
| `workspace_id` | text → `workspace` | yes | Null means the whole organization |
| `role_id` | text → `role` | no | `ON DELETE RESTRICT` (`REL-5`) |
| `status` | text | no | `active` · `suspended` |
| `created_at` | timestamptz | no | When access began (`IAM-13`) |
| `updated_at` | timestamptz | no | Last write instant |
| `deleted_at` | timestamptz | yes | Null means live (`ARC-DAT-4`) |
| `created_by` | text | yes | Who accepted or created the organization; null for a provisioning handler |
| `updated_by` | text | yes | Last writer; null means seed or job |
| `deleted_by` | text | yes | Who withdrew it; null while live |

- Removing or demoting a member first locks the organization's row, so two simultaneous removals cannot leave no owner
- Who offered the access is the invitation's `created_by`
- **Unique** `nulls not distinct (user_id, organization_id, workspace_id)` over live rows — a removed member can be invited back. Spelled as two partial uniques (`(user_id, organization_id) where workspace_id is null and deleted_at is null`, and the three columns `where workspace_id is not null and deleted_at is null`)

```json
{
  "membership_id": "mbr_00VU1Qz9UmZFTE3RF27NT4kD",
  "user_id": "usr_00VTzkOEyE9SeFK6Zu8GaYEK",
  "organization_id": "org_00VU0eVwuaTQnipi0MvUIyd5",
  "workspace_id": null,
  "role_id": "rol_00VU0ZLRwHPDUZTuSk4lFriM",
  "status": "active",
  "created_at": "2026-09-01T14:25:40.000Z",
  "updated_at": "2026-09-01T14:25:40.000Z",
  "deleted_at": null,
  "created_by": "usr_00VU2EWx6Jb4AjcuHIDMyQgJ",
  "updated_by": null,
  "deleted_by": null
}
```

### `invitation`

An offer of access to an e-mail that may have no `user` yet (`IAM-13`). Owned
by `organization`.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `invitation_id` | text | no | Prefixed id `ivt_…` |
| `organization_id` | text → `organization` | no | The organization being joined |
| `workspace_id` | text → `workspace` | yes | Null means the whole organization |
| `role_id` | text → `role` | no | Role the membership will carry. `ON DELETE RESTRICT` |
| `user_id` | text → `user` | yes | Who accepted; null until then (`IAM-14`) |
| `email` | text | no | Lower-cased address; not a foreign key |
| `token_hash` | text | no | Unsalted SHA256 hex, so the link finds the row (`TAB-8`); plaintext only in the link |
| `status` | text | no | `pending` · `accepted` · `revoked` · `expired` |
| `expires_at` | timestamptz | no | When the offer lapses |
| `accepted_at` | timestamptz | yes | Null until accepted |
| `revoked_at` | timestamptz | yes | Null unless withdrawn before acceptance |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write instant |
| `deleted_at` | timestamptz | yes | Null means live (`ARC-DAT-4`) |
| `created_by` | text | yes | The person who sent the offer |
| `updated_by` | text | yes | The person who accepted or revoked it |
| `deleted_by` | text | yes | Who withdrew it; null while live |

- **Unique** `(organization_id, email) where status = 'pending'` · `(token_hash)` — the link lookup

```json
{
  "invitation_id": "ivt_00VU1P2Rcway4HximUNGeVy4",
  "organization_id": "org_00VU0eVwuaTQnipi0MvUIyd5",
  "workspace_id": null,
  "role_id": "rol_00VU0ZLRwHPDUZTuSk4lFriM",
  "user_id": "usr_00VTzkOEyE9SeFK6Zu8GaYEK",
  "email": "alice@acme.com",
  "token_hash": "9f2c4e1a…f708",
  "status": "accepted",
  "expires_at": "2026-09-08T14:20:02.000Z",
  "accepted_at": "2026-09-01T14:25:40.000Z",
  "revoked_at": null,
  "created_at": "2026-09-01T14:20:02.000Z",
  "updated_at": "2026-09-01T14:25:40.000Z",
  "deleted_at": null,
  "created_by": "usr_00VU2EWx6Jb4AjcuHIDMyQgJ",
  "updated_by": "usr_00VTzkOEyE9SeFK6Zu8GaYEK",
  "deleted_by": null
}
```

### `role`

A named bundle of permissions; `kind` says who may hold it.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `role_id` | text | no | Prefixed id `rol_…` |
| `organization_id` | text → `organization` | yes | Set only for `kind = 'organization'`; null means no customer owns it (`IAM-4`) |
| `kind` | text | no | `environment` · `organization` · `platform` |
| `key` | text | no | `owner`, `admin`, `member`, `operator`, or a customer's own |
| `name` | text | no | What a person sees |
| `description` | text | yes | Shown in the role editor; null means none written |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write instant |
| `deleted_at` | timestamptz | yes | Null means live (`ARC-DAT-4`) |
| `created_by` | text | yes | Null for a seeded role |
| `updated_by` | text | yes | Last writer; null means seed or job |
| `deleted_by` | text | yes | Who withdrew it; null while live |

- **Unique** `nulls not distinct (organization_id, key)` — roles with no organization share one namespace. Spelled as two partial uniques: `(key) where organization_id is null`, `(organization_id, key) where organization_id is not null`
- Nobody acts on a role granting a key they lack: inviting with it, giving it, removing or demoting its holder, editing or deleting it, writing its keys (`IAM-4`)

```json
{
  "role_id": "rol_00VU0ZLRwHPDUZTuSk4lFriM",
  "organization_id": null,
  "kind": "environment",
  "key": "owner",
  "name": "Owner",
  "description": "Full access to the organization, including billing and members.",
  "created_at": "2026-08-01T00:00:00.000Z",
  "updated_at": "2026-08-01T00:00:00.000Z",
  "deleted_at": null,
  "created_by": null,
  "updated_by": null,
  "deleted_by": null
}
```

### `permission`

The platform-wide catalogue, seeded from code and never edited by hand
(`EVO-5`, `ARC-SEC-12`).

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `permission_id` | text | no | Prefixed id `prm_…` |
| `key` | text | no | `<audience>:<resource>.<action>`, unique globally (`IAM-5`) |
| `audience` | text | no | `auth` · `console` · `backoffice` (`IAM-5`) |
| `description` | text | no | Shown in the role editor; grouping parses the key |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write instant |

Lifecycle: Only `created_at`, `updated_at`. Nobody writes it; drift is reported.

- **Unique** `(key)`

```json
{
  "permission_id": "prm_00VU1Ylyy5zq9mOecQwmCXNL",
  "key": "console:workspace.create",
  "audience": "console",
  "description": "Create a workspace inside the organization.",
  "created_at": "2026-08-01T00:00:00.000Z",
  "updated_at": "2026-08-01T00:00:00.000Z"
}
```

### `role_permission`

Grants one permission to one role (`REL-3`). Owned by `role`.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `role_permission_id` | text | no | Prefixed id `rlp_…` |
| `role_id` | text → `role` | no | The role granted |
| `permission_id` | text → `permission` | no | The permission granted |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write instant |
| `created_by` | text | yes | Who granted it |
| `updated_by` | text | yes | Last writer; null means seed or job |

Lifecycle: No `deleted_*`. Revoking deletes the row.

- **Unique** `(role_id, permission_id)`

```json
{
  "role_permission_id": "rlp_00VU2RcbgHNXPdB5Zqx9fCan",
  "role_id": "rol_00VU0ZLRwHPDUZTuSk4lFriM",
  "permission_id": "prm_00VU1Ylyy5zq9mOecQwmCXNL",
  "created_at": "2026-08-01T00:00:00.000Z",
  "updated_at": "2026-08-01T00:00:00.000Z",
  "created_by": null,
  "updated_by": null
}
```

**Seed**, idempotent, from code (`EVO-5`):

- the platform organization (`kind = 'platform'`, slug `platform`, `multi`) with its default workspace;
- `environment` roles `owner`, `admin`, `member`, holding `console:` keys;
- `platform` role `operator`, holding every `backoffice:` key;
- the permission catalogue derived from code (`entities/permission/permission.constants.ts`): `auth:`, `console:` and `backoffice:`.

## Variants

The tables above are the fullest form. A project removes columns and tables
when it is created, never leaving them empty and never using an `if` at runtime
(`EVO-3`). What a variant does not mention stays.

### Who the customer is

| Variant | What changes |
| --- | --- |
| Organizations and workspaces | The model above |
| Organizations only | No `workspace`. `workspace_id` leaves `membership`, `invitation` and `session`; `workspace_mode` leaves `organization`. Unique `(user_id, organization_id)` over live memberships. `IAM-9` does not apply |
| People only | No `organization`, `workspace` or `membership`. `user_role` says what a person may do; the session names only the person |

**People only**, column by column:

- `role`: `organization_id` and `kind` leave. `audience` enters: `customer` (uses the product) or `platform` (operates it). Unique `(key)`.
- `invitation`: `organization_id` and `workspace_id` leave. It invites an operator; a customer signs up.
- `session`: `organization_id` and `workspace_id` leave. Signing in has no second step (`IAM-7`).
- A `backoffice:` permission attaches only to a role of `platform` (`IAM-3`), and the backoffice opens only to who holds one (`IAM-26`).
- `IAM-1`, `IAM-2`, `IAM-9`, `IAM-13`, `IAM-14`, `IAM-19`, `IAM-20` and `IAM-28` do not apply.
- Every other table is scoped by `user_id` in place of `organization_id` (`SCP-7`).

#### `user_role`

What a person may do, one role per audience. Exists only in *People only*.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `user_role_id` | text | no | Prefixed id `uro_…` |
| `user_id` | text → `user` | no | The person. `ON DELETE CASCADE` |
| `role_id` | text → `role` | no | `ON DELETE RESTRICT` (`REL-5`) |
| `audience` | text | no | `customer` · `platform`, the role's |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write instant |
| `deleted_at` | timestamptz | yes | Null means live (`ARC-DAT-4`) |
| `created_by` | text | yes | Who gave it; null for a sign-up |
| `updated_by` | text | yes | Last writer; null means seed or job |
| `deleted_by` | text | yes | Who withdrew it; null while live |

- **Unique** `(user_id, audience) where deleted_at is null`

```json
{
  "user_role_id": "uro_00VU1Qz9UmZFTE3RF27NT4kD",
  "user_id": "usr_00VTzkOEyE9SeFK6Zu8GaYEK",
  "role_id": "rol_00VU0ZLRwHPDUZTuSk4lFriM",
  "audience": "customer",
  "created_at": "2026-09-01T14:25:40.000Z",
  "updated_at": "2026-09-01T14:25:40.000Z",
  "deleted_at": null,
  "created_by": null,
  "updated_by": null,
  "deleted_by": null
}
```

### Which contact a person must have

One contact is always required.

| Variant | What changes |
| --- | --- |
| E-mail required, phone optional | The model above |
| Phone required, e-mail optional | `phone` is not null and unique; `email` is nullable, unique when present. The invitation and the code go to the phone |
| Both required | Both not null, both unique |
| E-mail only | `phone` and `phone_verified_at` leave |

- With a phone channel (WhatsApp or SMS), a `phone_verification` code fills `phone_verified_at`. Each contact is still proved on its own (`IAM-11`).
- `IAM-10` holds for whichever contact signs the person in.

### How a person signs in

| Not offered | What leaves |
| --- | --- |
| Password | `password_hash`, `password_changed_at`, `failed_sign_in_attempts`, `sign_in_unlocks_at`; the `password_reset` code; `IAM-8` and `IAM-25` |
| Google, Apple and others | `user_social_identity` |
| Code | The `sign_in` purpose of `otp`; the table stays, for verification and reset |

### How a person is invited

| Variant | What changes in `invitation` |
| --- | --- |
| By e-mail | The model above |
| By phone | `phone` enters; exactly one of `email` and `phone` is set (`REL-6`); one pending per organization and address |
| By a link anyone may open | `email` is null; the link carries the role, expires, and is revoked by hand |
| Into one workspace | `workspace_id`, as above. Without this choice the column leaves and access covers the whole organization |

## Invariants

| ID | Law (one line) | Class | Gate |
| --- | --- | --- | --- |
| IAM-1 | `membership.organization_id` is NOT NULL: no membership exists outside an organization. Only `workspace_id` is nullable; null means the whole organization. | constitutional | `manual` |
| IAM-2 | The platform operator is a member of the one organization with `kind = 'platform'`, created by the seed and never through the product. | constitutional | `manual` |
| IAM-3 | A `backoffice:` permission attaches only to a `platform` role, granted only inside the platform organization. The seed and a role-editing rule enforce it. | constitutional | `manual` |
| IAM-4 | `role.kind` decides who may hold a role: `organization` requires `organization_id`; `environment` and `platform` forbid it. A customer edits only its own `organization` roles. | constitutional | `manual` |
| IAM-5 | A permission key is `<audience>:<resource>.<action>`. Only `auth`, `console` and `backoffice` own a namespace; `checkout` and `webhooks` own none (`BIL-20`). One audience's permission never satisfies another's check. | constitutional | `manual` |
| IAM-6 | An OTP is consumed once: `consumed_at` is set in the accepting transaction. A consumed or expired code answers exactly like a wrong one. | constitutional | `manual` |
| IAM-7 | Sign-in identifies the person, not the tenant. Choosing the organization is a second step that produces the session scope. An audience acting in an organization refuses a person without an active membership there. | constitutional | `manual` |
| IAM-8 | `password_hash` is null for a person with no password, never a placeholder, a random value or the hash of an empty string. | constitutional | `manual` |
| IAM-9 | `workspace_mode` is organization configuration, never a schema or build difference (`EVO-3`). Both modes have a `workspace`; `single` refuses a second. One bundle hides the selector at runtime. | constitutional | `manual` |
| IAM-10 | `user.email` is unique globally, an exception to `SCP-5`: sign-in happens before any organization is known. | constitutional | `manual` |
| IAM-11 | E-mail and phone are verified independently: verifying one never sets the other's `*_verified_at`. A code proves only the channel it was delivered to. | constitutional | `manual` |
| IAM-12 | `otp.channel` and `otp.target` are frozen at issue. A code is accepted only for its target; changing the person's e-mail or phone never retargets it. | constitutional | `manual` |
| IAM-13 | An invitation is its own table, addressed to an e-mail, not a user. Only an accepted invitation, creating the organization (sign-up) or being provisioned as its owner (purchase, `IAM-19`) gives a `membership`. | constitutional | `manual` |
| IAM-14 | Accepting writes the `membership` and stamps `accepted_at`, `user_id` and `accepted` on the invitation, in one transaction. The invitation is never deleted. | constitutional | `manual` |
| IAM-18 | Other domains never write IAM's tables nor inject their repositories: an action is IAM's operation, called by a flow (`ARC-LAY-4`). A read may join the Identity columns of `user`, `organization` and `workspace` (`REL-7`, `ARC-CTR-3`), never a credential, a session or a code. Only resolving a slug is served without a session (`BIL-19`); it returns only `organization_id` and `name`. | constitutional | `manual` |
| IAM-19 | Only IAM's flows create a person or organization (sign-up, accepted invitation, backoffice operator), never billing or `checkout`. | constitutional | `manual` |
| IAM-20 | IAM receives the seat limit as an input, read from billing by the flow that adds the person (`BIL-21`). IAM's operation refuses beyond the limit or under `no_subscription`. A lower limit never suspends a member. | constitutional | `manual` |
| IAM-21 | Erasure runs every other domain first, IAM last (`ARC-DAT-3`). Where a kept `RESTRICT` key refuses, pseudonymise and keep the key (`ARC-DAT-6`). | constitutional | `manual` |
| IAM-22 | A `session` is written at code exchange with the step-2 scope (`IAM-7`). Each refresh rotates `refresh_token_hash`. An expired or revoked session never refreshes, and a revoked one's access token stops at once. | constitutional | `manual` |
| IAM-23 | `organization.is_test` (`TAB-17`) is `true` for a tenant created through the test audience, or by the product's own sign-up inside a run. The test context stamps it, never a route. | constitutional | `manual` |
| IAM-24 | Issuing a code is limited per `purpose` and `target`, by counting that pair's `otp` rows in the window. Above it the request is refused with `iam.otp_limit_exceeded`; nothing is sent. | constitutional | `manual` |
| IAM-25 | The 5th wrong password in a row locks the person's password sign-in for 15 minutes, the right password included. Code and social sign-ins are not locked. | constitutional | `manual` |
| IAM-26 | The backoffice is for operators only, decided on the server. A client of `platform` organizations refuses, with `iam.operator_required`, whoever has no active membership in an active platform organization. | constitutional | `test:e2e` |
| IAM-27 | Only a client of `customer` organizations opens an account (`opensSignUp` in the client registry). Any other refuses with `iam.sign_up_closed` before writing a person or an organization. | constitutional | `test:e2e` |
| IAM-28 | A session acts only for an organization of its client's kind: `platform` (the backoffice) or `customer`. Every path that scopes an authorization enforces it. | constitutional | `test:e2e` |
| IAM-29 | Changing the sign-in e-mail is two steps, asking and confirming, each its own action under `<audience>:profile.change_email`. The code goes to the **new** address. | constitutional | `test:e2e` |

**How it applies**

- `IAM-5`: the prefix is part of the key, not a filter column. Each action has its own `<action>`: `console:invoice.void`, never `console:invoice.update` reused (`turystack-backend-pattern` › `CTL-14`).
- `IAM-6`: each wrong code increments `attempts`. Past 5, any code is refused like a wrong one (`MAX_OTP_ATTEMPTS`, `otp.constants.ts`).
- `IAM-11`: until an SMS transport exists, `phone_verified_at` stays null and no `phone_verification` code is issued.
- `IAM-19`: a buyer with no membership gets an organization and holds `owner` in it. This is idempotent by `checkout_session_id` (`ARC-IDM-6`), recorded in the idempotency store, not in an IAM column.
- `IAM-19`: completing the order rewrites the buyer's `checkout` session scope to it. Release withdraws it if nobody joined (`IAM-21`).
- `IAM-20`: the limit is the `seats` entitlement of the `trialing`, `active` or `past_due` subscription: a number or `unlimited`. Without one, or with an `incomplete` one, it is `no_subscription`.
- `IAM-20`: it applies to sending or accepting an invitation and to reactivating a membership.
- `IAM-21`: IAM erases sessions, codes, social identities, the `user` and a sole-member `organization`.
- `IAM-21`: pseudonymised values are a fixed placeholder `name`, `email` `<user_id>@erased.invalid`, null `phone` and `password_hash`, an organization's `slug` `erased-<organization_id>`, and `deleted_at` set.
- `IAM-22`: switching organization or workspace rewrites the session.
- `IAM-22`: rotation keeps the replaced token. Replayed inside the grace window, it gets an access token of the current session; the refresh cookie stays as the browser holds it, since only hashes are kept.
- `IAM-22`: replayed after the window, it revokes the session (`refresh_reuse`). An older token is refused without revoking.
- `IAM-22`: sign-out revokes, with the current token or the one just replaced. A password change revokes every other session; a reset, every one.
- `IAM-22`: a new `device`, not the person's first, publishes `new_sign_in`.
- `IAM-23`: outside a run the product does not see the tenant (`TAB-17`). The Test Sweeper finds a run's leftovers by it (`turystack-backend-pattern` › `TST-11`).
- `IAM-24`, per 15 min: 5 for `sign_in`, `email_verification` and `email_change` (per new address); 3 for `phone_verification`, once an SMS channel exists. Per 60 min: 3 for `password_reset`.
- `IAM-24`: `otp.constants.ts` holds the numbers. No request counter or second store does.
- `IAM-25`: each wrong password increments `failed_sign_in_attempts`; the 5th in a row sets `sign_in_unlocks_at`. An accepted password resets the counter to `0` and clears the lock.
- `IAM-25`: `user.constants.ts` holds `SIGN_IN_FAILURE_LIMIT = 5` and `SIGN_IN_LOCK_MINUTES = 15`.
- `IAM-26`: the refusal comes before any authorization completes, and includes an account of sign-up. No backoffice session exists for them, whatever a screen hides.
- `IAM-27`: covers sign-up and a provider's first sign-in that would found an organization. "Create account" shows only where sign-up is open; the sign-up route sends other clients back to sign-in.
- `IAM-28`: sign-in (password, code, provider) and the organization choice filter by kind. Switching keeps the console's kind.
- `IAM-28`: accepting an invitation to an organization the client does not serve is refused with `iam.organization_outside_client`, before any account, membership or claim is written.
- `IAM-29`, asking: sends an `email_change` code, limited by `IAM-24`. The address already held is refused with `iam.email_unchanged`.
- `IAM-29`, confirming: takes the person's own code for that address (`IAM-12`), then sets `user.email`, normalized, and `email_verified_at`.
- `IAM-29`, address of another account, removed ones included (`IAM-10`): refused with `iam.email_taken`, only after the code is proved. Nobody else is told that an address has an account.
- `IAM-29`, after the commit: `email_changed` goes to the new address, and to the old one if it was verified (`NTF-8`).
- `IAM-29`: sessions and social identities stay. Codes already sent to the old address stop being accepted, because it is no longer the person's.

## Across domains

**Offers** (`IAM-18`)

- Resolve an `active` organization by slug, without a session (`BIL-19`).
- Count seats in use, for billing: distinct people with an `active` membership.
- List an organization's people holding a permission, for the app's `NotificationRecipientsPort` (`NTF-1`).
- Read a person's `email`, `email_verified_at`, `locale` and `time_zone` (`NTF-4`).
- Resolve Identities (`user_id` + `name`, `organization_id` + `name`) by ids (`ARC-CTR-3`, `ADT-4`).
- Provision and release a buyer's organization by `checkout_session_id` (`IAM-19`, `BIL-25`).
- Erase a person or an organization (`IAM-21`).

**Consumes** nothing from another domain. The flows `InvitePersonFlow`,
`AcceptInvitationFlow` and `ReactivateMembershipFlow` of
`domains/~orchestration` read the seat limit from billing and call IAM
(`IAM-20`, `turystack-backend-pattern` › `04-use-cases.md` › *Flows and steps*).

**Publishes** one event per state change, after the outermost commit
(`turystack-backend-pattern` › events):

- `iam.invitation_created` · `_renewed` · `_revoked` · `_claimed`
- `iam.membership_created` · `iam.membership_role_changed` · `iam.membership_deleted`
- `iam.organization_created` · `_updated` · `_locked` · `_deleted`
- `iam.otp_created` · `iam.otp_consumed`
- `iam.role_created` · `_updated` · `_deleted`
- `iam.session_created` · `_rotated` · `_scope_changed` · `_organization_changed` · `_workspace_changed` · `_revoked`
- `iam.social_identity_created` · `_deleted`
- `iam.user_created` · `_updated` · `_email_changed` · `_email_verified` · `_password_changed` · `_last_sign_in_changed` · `_sign_in_failed` · `_sign_in_unlocked`
- `iam.workspace_created` · `_updated` · `_deleted`

It declares its audit actions (`ADT-2`, `ADT-3`).

**Notifications** (invitation, sign-in code, welcome, `email_changed`)

- The use-case that holds the fact sends them: `notificationService.send(topic, { identifier, payload, … })`, never awaited, with what the channels need to render (`turystack-backend-pattern` › `EVT-4`). The `nestjs-notifications` worker delivers them.
- Topics live in `domains/iam/src/notifications/` (`defineTopic`), templates in `domains/iam/src/notifications/emails/` and `…/whatsapp/` (`PRJ-15`).
- Links come from `AUTH_APP_URL`; the language is `user.locale`.
- The invitation, sign-in code and welcome topics declare no `inApp` channel, so a code or a link is never stored (`NTF-12`).
- E-mail always. The sign-in code also goes by WhatsApp when the project chose it (`defineWhatsAppAuthentication`, delivery keyed `whatsapp:<topic>:<number>:<otp_id>`). There is no SMS channel.
