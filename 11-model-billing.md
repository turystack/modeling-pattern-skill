# Model · Billing

**Rules defined here:** `BIL-1` … `BIL-30`.

## What it is for

Who sells, who buys, what is sold, charged and paid. The same tables serve two flows:

- **Flow A**: the platform sells plans to customer organizations.
- **Flow B**: a customer organization sells to other organizations.

A person as buyer is a variant (*Variants*). The tables name no payment vendor.
An `invoice` is a charge record, never a tax document.

## The model

```text
organization (seller) ──┬── billing_seller            1:1 — makes it a seller
  organization_id on    ├──< billing_webhook           what the provider notified, per seller
  every row below       ├──< product ──┬──< product_price
                        │              └──< product_entitlement
                        ├──< coupon ──< coupon_redemption
                        ├──< checkout_session ──> product_price, coupon, subscription ×2, invoice
                        └──< billing_buyer ──┬──< payment_method ──< payment
                              │                ├──< checkout_session
                              │                └──< subscription ──┬──< coupon_redemption
                              │                     ≤1 live        └──< invoice ──┬──< invoice_line
                              │                                                   └──< payment (1 per attempt)
              buyer: buyer_organization_id → organization   (flow A and flow B)
```

Billing rows are kept (`ARC-DAT-2`), so every FK is `ON DELETE RESTRICT`, a written `REL-5` exception.
Only `product_price`/`product_entitlement` → `product` and `invoice_line` → `invoice` cascade, and only a `draft` reaches that.

## The tables

### `billing_seller`

Makes an organization a seller: legal identity ("Recebedor"), provider account and collection rules.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `billing_seller_id` | text | no | Prefixed id `bsl_…` |
| `organization_id` | text → `organization` | no | The seller; owner |
| `legal_name` | text | no | Registered name, shown as receiver |
| `tax_number` | text | no | Digits only |
| `tax_number_kind` | text | no | `cpf` · `cnpj` |
| `currency` | text | no | The seller's only currency (`BIL-5`) |
| `provider` | text | yes | Adapter in use; null while `pending` |
| `provider_account_id` | text | yes | Merchant account; null while `pending` |
| `credentials_secret_name` | text | yes | Secret name of the API credentials; null while `pending` |
| `webhook_secret_name` | text | yes | Secret name of the webhook key; null while `pending` |
| `next_order_number` | integer | no | Locked counter for `order_number` (`BIL-18`); starts at 1 |
| `next_invoice_number` | integer | no | Locked counter for `invoice.number` (`BIL-8`); starts at 1 |
| `grace_days` | integer | no | Access kept after `past_due_at` (`BIL-23`) |
| `retry_interval_days` | integer | no | Days between retries in grace; sets `next_retry_at` |
| `checkout_expiration_minutes` | integer | no | Unpaid order lifetime; sets `checkout_session.expires_at` |
| `pix_expiration_minutes` | integer | no | Pix code lifetime (4 h = `240`); sets `payment.expires_at` |
| `boleto_due_days` | integer | no | Days from issue to a boleto's due date |
| `boleto_notice_days` | integer | no | Days before due date a renewal boleto is sent |
| `status` | text | no | `pending` · `active` · `suspended` |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write |
| `created_by` | text | yes | Null for the platform's row, which the seed creates |
| `updated_by` | text | yes | Last writer; null: seed or job |

Lifecycle: No `deleted_*`. It is suspended, never withdrawn.

- **Unique** `(organization_id)`
- **Unique** `(provider, provider_account_id) where provider_account_id is not null` — global, a written `SCP-5` exception
- **Check** provider pair both or neither
- **Check** provider pair and both secret names set unless `pending`

```json
{
  "billing_seller_id": "bsl_00VU1YuJ6DHEPEKrdUxJOtpI",
  "organization_id": "org_00VU4IgqGndoMf0lc7UKIOQK",
  "legal_name": "Acme Tecnologia Ltda",
  "tax_number": "12345678000190",
  "tax_number_kind": "cnpj",
  "currency": "brl",
  "provider": "sandbox",
  "provider_account_id": "M-5KQ2W7",
  "credentials_secret_name": "billing/bsl_00VU1YuJ6DHEPEKrdUxJOtpI/credentials",
  "webhook_secret_name": "billing/bsl_00VU1YuJ6DHEPEKrdUxJOtpI/webhook",
  "next_order_number": 48214,
  "next_invoice_number": 1043,
  "grace_days": 7,
  "retry_interval_days": 2,
  "checkout_expiration_minutes": 1440,
  "pix_expiration_minutes": 240,
  "boleto_due_days": 3,
  "boleto_notice_days": 10,
  "status": "active",
  "created_at": "2026-08-01T00:00:00.000Z",
  "updated_at": "2026-08-20T13:05:00.000Z",
  "created_by": null,
  "updated_by": "usr_00VU4CJQ8JDqXuvYJzzInFPF"
}
```

### `billing_buyer`

The buyer as one seller sees it, with the details for the next invoice.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `billing_buyer_id` | text | no | Prefixed id `bby_…` |
| `organization_id` | text → `organization` | no | The seller (`BIL-1`); owner |
| `buyer_organization_id` | text → `organization` | no | Buying organization (`BIL-3`) |
| `legal_name` | text | yes | Razão social or full name; null only if `erased` |
| `tax_number` | text | yes | Digits; null only if `erased` |
| `tax_number_kind` | text | yes | `cpf` · `cnpj`; null only if `erased` |
| `email` | text | yes | Receives invoices and boletos; null only if `erased` |
| `address_line` | text | yes | Address is all or none; null: none given, or erased |
| `address_number` | text | yes | As `address_line` |
| `address_complement` | text | yes | Null means none, or erased |
| `district` | text | yes | As `address_line` |
| `city` | text | yes | As `address_line` |
| `region` | text | yes | State as written (`SP`); as `address_line` |
| `postal_code` | text | yes | Digits; as `address_line` |
| `country` | text | yes | ISO alpha-2, lowercase; as `address_line` |
| `provider` | text | yes | Set with `provider_customer_id` |
| `provider_customer_id` | text | yes | Buyer at the seller's provider; null until first charge |
| `status` | text | no | `active` · `closed` (no new charge) · `erased` |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write |
| `created_by` | text | yes | Person whose checkout created it; null for a handler |
| `updated_by` | text | yes | Last writer; null: seed or job |

Lifecycle: No `deleted_*`. It is closed or erased; invoices point at it.

- **Unique** `(organization_id, buyer_organization_id)`
- **Unique** `(organization_id, provider, provider_customer_id) where provider_customer_id is not null`
- **Check** `buyer_organization_id <> organization_id` · provider pair both or neither

```json
{
  "billing_buyer_id": "bby_00VU4AEO8WUMsYy0kgsPH4Hs",
  "organization_id": "org_00VU4IgqGndoMf0lc7UKIOQK",
  "buyer_organization_id": "org_00VU3qxncz3JQoagt3G6tKLU",
  "legal_name": "Padaria Estrela Ltda",
  "tax_number": "98765432000110",
  "tax_number_kind": "cnpj",
  "email": "financeiro@padariaestrela.example",
  "address_line": "Rua Augusta",
  "address_number": "1500",
  "address_complement": "Sala 4",
  "district": "Consolação",
  "city": "São Paulo",
  "region": "SP",
  "postal_code": "01310300",
  "country": "br",
  "provider": "sandbox",
  "provider_customer_id": "C-8H3N2Q",
  "status": "active",
  "created_at": "2026-09-26T14:02:11.000Z",
  "updated_at": "2026-09-26T14:02:11.000Z",
  "created_by": "usr_00VU3uaZ6hv7T0HEdWkiyw8B",
  "updated_by": null
}
```

### `product`

What a seller sells. Plans only in v1.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `product_id` | text | no | Prefixed id `prd_…` |
| `organization_id` | text → `organization` | no | The seller; owner |
| `name` | text | no | "Starter", "Pro" |
| `description` | text | yes | Card subtitle; null: none |
| `display_features` | jsonb | no | Display only: `[{key,row_label,card_label,value}]`, or `[]` |
| `sort_order` | integer | no | Pricing-page position, ascending |
| `is_highlighted` | boolean | no | The "Recomendado" card |
| `is_self_serve` | boolean | no | False: "Falar com vendas"; checkout refuses |
| `status` | text | no | `draft` · `active` · `archived` (keeps subscribers) |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write |
| `created_by` | text | yes | Null for a seeded product |
| `updated_by` | text | yes | Last writer; null: seed or job |

Lifecycle: No `deleted_*`. It is archived; only an unsold `draft` is deleted.

- **Unique** `(organization_id, name)` · `(organization_id) where is_highlighted and status = 'active'`
- **Index** `(organization_id, status, sort_order)`

```json
{
  "product_id": "prd_00VU3JnbkXUznHjV5wNSUxxR",
  "organization_id": "org_00VU4IgqGndoMf0lc7UKIOQK",
  "name": "Pro",
  "description": "Para equipes que vendem em vários canais.",
  "display_features": [
    {
      "key": "users",
      "row_label": "Usuários",
      "card_label": "Até 10 usuários",
      "value": "10"
    }
  ],
  "sort_order": 2,
  "is_highlighted": true,
  "is_self_serve": true,
  "status": "active",
  "created_at": "2026-08-01T00:00:00.000Z",
  "updated_at": "2026-08-01T00:00:00.000Z",
  "created_by": null,
  "updated_by": null
}
```

### `product_price`

What a product costs and how often (`BIL-6`). "Economize 10%" is derived.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `product_price_id` | text | no | Prefixed id `pri_…` |
| `organization_id` | text → `organization` | no | The seller |
| `product_id` | text → `product` | no | Owner; cascades while unsold |
| `amount` | integer | no | Each charge, minor units, taxes included |
| `currency` | text | no | The seller's currency (`BIL-5`) |
| `billing_interval` | text | no | `month` · `year` |
| `interval_count` | integer | no | Per charge: `month` × 3 is quarterly |
| `trial_days` | integer | no | Trial length at sign-up; `0` means no trial |
| `status` | text | no | `active` · `archived` (keeps charging) |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write |
| `created_by` | text | yes | Null for a seeded price |
| `updated_by` | text | yes | Last writer; null: seed or job |

Lifecycle: No `deleted_*`. It is archived; subscriptions point at it.

- **Unique** `(product_id, billing_interval, interval_count) where status = 'active'`
- **Index** `product_id`

```json
{
  "product_price_id": "pri_00VU3kihcAH1wOhKv5m87jre",
  "organization_id": "org_00VU4IgqGndoMf0lc7UKIOQK",
  "product_id": "prd_00VU3JnbkXUznHjV5wNSUxxR",
  "amount": 106800,
  "currency": "brl",
  "billing_interval": "year",
  "interval_count": 1,
  "trial_days": 14,
  "status": "active",
  "created_at": "2026-08-01T00:00:00.000Z",
  "updated_at": "2026-08-01T00:00:00.000Z",
  "created_by": null,
  "updated_by": null
}
```

### `product_entitlement`

What a product grants. An edit reaches every subscriber.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `product_entitlement_id` | text | no | Prefixed id `pen_…` |
| `organization_id` | text → `organization` | no | The seller |
| `product_id` | text → `product` | no | Owner; cascades |
| `key` | text | no | Closed set declared in code: `seats`, `advanced_reports`, … |
| `limit_value` | integer | yes | Ceiling; null: unlimited, or simply on |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write |
| `created_by` | text | yes | Who inserted it; null: seed or job |
| `updated_by` | text | yes | Last writer; null: seed or job |

Lifecycle: No `deleted_*`. Revoking deletes the row.

- **Unique** `(product_id, key)`

```json
{
  "product_entitlement_id": "pen_00VU4aLXEsqJndEOIXmpHXDu",
  "organization_id": "org_00VU4IgqGndoMf0lc7UKIOQK",
  "product_id": "prd_00VU3JnbkXUznHjV5wNSUxxR",
  "key": "seats",
  "limit_value": 10,
  "created_at": "2026-08-01T00:00:00.000Z",
  "updated_at": "2026-08-01T00:00:00.000Z",
  "created_by": null,
  "updated_by": null
}
```

### `coupon`

A seller's discount, typed by a buyer or applied by the system (a retention offer).

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `coupon_id` | text | no | Prefixed id `cpn_…` |
| `organization_id` | text → `organization` | no | The seller; owner |
| `code` | text | yes | Typed code, uppercased; null: only the system applies it |
| `name` | text | no | Shown name ("Oferta para ficar") |
| `kind` | text | no | `percent` · `fixed` |
| `percent_off` | integer | yes | Whole percent; null unless `percent` |
| `amount_off` | integer | yes | Minor units; null unless `fixed` |
| `currency` | text | yes | Beside `amount_off`; null unless `fixed` |
| `duration` | text | no | `once` · `repeating` · `forever` |
| `duration_months` | integer | yes | Null unless `repeating` |
| `max_redemptions` | integer | yes | Null: no ceiling; uses are counted, never stored (`BIL-22`) |
| `is_first_purchase_only` | boolean | no | Refused once the buyer ever paid here |
| `status` | text | no | `active` · `archived` |
| `expires_at` | timestamptz | yes | Last redeemable moment; null: never expires |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write |
| `created_by` | text | yes | Who inserted it; null: seed or job |
| `updated_by` | text | yes | Last writer; null: seed or job |

Lifecycle: No `deleted_*`. It is archived; redemptions point at it.

- **Unique** `(organization_id, code) where code is not null`
- **Check** exactly the columns `kind` and `duration` need are set

```json
{
  "coupon_id": "cpn_00VU57iDIAxw6dkJ8NgsODM5",
  "organization_id": "org_00VU4IgqGndoMf0lc7UKIOQK",
  "code": "BEMVINDO20",
  "name": "20% na primeira cobrança",
  "kind": "percent",
  "percent_off": 20,
  "amount_off": null,
  "currency": null,
  "duration": "once",
  "duration_months": null,
  "max_redemptions": 500,
  "is_first_purchase_only": true,
  "status": "active",
  "expires_at": "2026-12-31T23:59:59.000Z",
  "created_at": "2026-09-01T10:00:00.000Z",
  "updated_at": "2026-09-01T10:00:00.000Z",
  "created_by": "usr_00VU4CJQ8JDqXuvYJzzInFPF",
  "updated_by": null
}
```

### `coupon_redemption`

A coupon applied to one subscription for a time window.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `coupon_redemption_id` | text | no | Prefixed id `cpr_…` |
| `organization_id` | text → `organization` | no | The seller |
| `coupon_id` | text → `coupon` | no | The coupon redeemed |
| `billing_buyer_id` | text → `billing_buyer` | no | The buyer (`BIL-2`) |
| `subscription_id` | text → `subscription` | no | Owner |
| `starts_at` | timestamptz | no | Reaches lines with `period_starts_at` ≥ this |
| `ends_at` | timestamptz | yes | Exclusive window end; null: `forever` |
| `voided_at` | timestamptz | yes | Set when its checkout died unpaid; null: in effect |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write |
| `created_by` | text | yes | Buyer who typed it or accepted the offer; null: the system applied it |
| `updated_by` | text | yes | Last writer; null: seed or job |

Lifecycle: No `deleted_*`. `voided_at` withdraws it.

- **Unique** `(coupon_id, billing_buyer_id) where voided_at is null`
- **Index** `(subscription_id, starts_at)`

```json
{
  "coupon_redemption_id": "cpr_00VU5f4tMqMKnBzDdSfYtDxs",
  "organization_id": "org_00VU4IgqGndoMf0lc7UKIOQK",
  "coupon_id": "cpn_00VU57iDIAxw6dkJ8NgsODM5",
  "billing_buyer_id": "bby_00VU4AEO8WUMsYy0kgsPH4Hs",
  "subscription_id": "sub_00VU6OG8m6abnNrs7MT5PbmP",
  "starts_at": "2026-09-26T14:02:11.000Z",
  "ends_at": "2027-09-26T14:02:11.000Z",
  "voided_at": null,
  "created_at": "2026-09-26T14:02:11.000Z",
  "updated_at": "2026-09-26T14:02:11.000Z",
  "created_by": "usr_00VU3uaZ6hv7T0HEdWkiyw8B",
  "updated_by": null
}
```

### `checkout_session`

One order, owned by the person placing it (`BIL-18`). Opening the same order twice answers with the first. `@turystack/nestjs-idempotency` keeps the request's key, never a column (`TAB-14`).

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `checkout_session_id` | text | no | Prefixed id `cks_…`; the only id in the URL |
| `organization_id` | text → `organization` | no | The seller; owner |
| `user_id` | text → `user` | no | Person placing it, from the session; not the buyer |
| `billing_buyer_id` | text → `billing_buyer` | yes | The buyer; null until submit when the buyer is new |
| `product_price_id` | text → `product_price` | no | Bought or moved to; rewritten while `open` |
| `coupon_id` | text → `coupon` | yes | Null: no coupon |
| `target_subscription_id` | text → `subscription` | yes | Subscription changed; null: new purchase |
| `result_subscription_id` | text → `subscription` | yes | Subscription produced or changed; null until it is |
| `invoice_id` | text → `invoice` | yes | Charge issued; null: not submitted or nothing due |
| `order_number` | integer | yes | "Pedido nº", per seller; null before submit |
| `intent` | text | no | `new` · `upgrade` · `downgrade` · `interval_change` |
| `billing_snapshot` | jsonb | yes | New buyer's typed details; null: buyer row exists, or done |
| `currency` | text | no | The quote's currency |
| `subtotal` | integer | no | Lines before coupon, credits included |
| `discount` | integer | no | Coupon reduction; `0` when none |
| `total` | integer | no | `subtotal − discount`; `0` for a scheduled change |
| `status` | text | no | `open` · `awaiting_payment` · `completed` · `expired` |
| `expires_at` | timestamptz | no | Opening + `checkout_expiration_minutes`; never before the pending payment's |
| `completed_at` | timestamptz | yes | Null until `completed` |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write |
| `created_by` | text | yes | Same value as `user_id` |
| `updated_by` | text | yes | Last writer; null: seed or job |

Lifecycle: No `deleted_*`. `expired` rows are hard-deleted after 30 days.

- **Unique** `(organization_id, order_number) where order_number is not null`
- **Index** `(user_id, status)` · `(status, expires_at)`

`billing_snapshot` is `{ legal_name, tax_number, tax_number_kind, email, address }`.

```text
open ──submit──> awaiting_payment ──payment succeeded──> completed
  │                  └──buyer edits the order──> open      (open invoice voided)
  └──nothing due today (a scheduled change)──> completed
open | awaiting_payment ──expires_at passes──> expired
```

```json
{
  "checkout_session_id": "cks_00VU6RY5wsgqGVkLMR7zPEb6",
  "organization_id": "org_00VU4IgqGndoMf0lc7UKIOQK",
  "user_id": "usr_00VU3uaZ6hv7T0HEdWkiyw8B",
  "billing_buyer_id": "bby_00VU4AEO8WUMsYy0kgsPH4Hs",
  "product_price_id": "pri_00VU3kihcAH1wOhKv5m87jre",
  "coupon_id": "cpn_00VU57iDIAxw6dkJ8NgsODM5",
  "target_subscription_id": null,
  "result_subscription_id": "sub_00VU6OG8m6abnNrs7MT5PbmP",
  "invoice_id": "inv_00VU7AjLMu2kdDlK7ATmEVU8",
  "order_number": 48213,
  "intent": "new",
  "billing_snapshot": null,
  "currency": "brl",
  "subtotal": 106800,
  "discount": 21360,
  "total": 85440,
  "status": "completed",
  "expires_at": "2026-09-27T13:58:00.000Z",
  "completed_at": "2026-09-26T14:03:40.000Z",
  "created_at": "2026-09-26T13:58:00.000Z",
  "updated_at": "2026-09-26T14:03:40.000Z",
  "created_by": "usr_00VU3uaZ6hv7T0HEdWkiyw8B",
  "updated_by": null
}
```

### `subscription`

What a buyer holds, until when, and what comes next.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `subscription_id` | text | no | Prefixed id `sub_…` |
| `organization_id` | text → `organization` | no | The seller |
| `billing_buyer_id` | text → `billing_buyer` | no | The buyer (`BIL-2`); owner |
| `product_price_id` | text → `product_price` | no | What is charged now |
| `scheduled_product_price_id` | text → `product_price` | yes | Replaces `product_price_id` at `scheduled_at`; null: none |
| `cancel_reason` | text | yes | `price`·`usage`·`feature`·`competitor`·`technical`·`other`; null: none |
| `cancel_comment` | text | yes | Free text ≤ 500 chars; null: none |
| `provider` | text | yes | Set with `provider_subscription_id` |
| `provider_subscription_id` | text | yes | Provider's subscription; null: billing schedules renewals |
| `status` | text | no | `trialing`·`active`·`past_due`·`canceled`·`expired`·`incomplete` |
| `current_period_starts_at` | timestamptz | yes | Period (or trial) start; null only while `incomplete` |
| `current_period_ends_at` | timestamptz | yes | "Renova em"; null only while `incomplete` |
| `trial_ends_at` | timestamptz | yes | Null: never had a trial |
| `scheduled_at` | timestamptz | yes | Period end; null exactly when `scheduled_product_price_id` is null |
| `past_due_at` | timestamptz | yes | When renewal went unpaid; null: not past due |
| `cancel_at` | timestamptz | yes | Scheduled cancellation, at period end; null: none |
| `canceled_at` | timestamptz | yes | When cancellation was decided; null: never, or reactivated |
| `ended_at` | timestamptz | yes | When access stopped; null: not ended |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write |
| `created_by` | text | yes | Person whose checkout created it; null: a trial handler |
| `updated_by` | text | yes | Person who changed, canceled or reactivated it; null: the scheduler |

Lifecycle: No `deleted_*`. It ends `canceled` or `expired`.

- **Unique** `(billing_buyer_id) where status in ('trialing','active','past_due','incomplete')` (`BIL-10`)
- **Check** scheduled pair both or neither · provider pair both or neither
- **Index** `(status, current_period_ends_at)`

```text
incomplete ──first charge paid──> active        incomplete ──checkout dies──> expired
trialing   ──trial ends: charged──> active | fails──> past_due | no method──> expired
active     ──renewal unpaid──> past_due ──paid──> active
past_due   ──grace runs out──> canceled        active ──cancel_at reached──> canceled
```

A scheduled cancellation keeps `status = 'active'` until `cancel_at`. The "Cancelada" badge is derived.

```json
{
  "subscription_id": "sub_00VU6OG8m6abnNrs7MT5PbmP",
  "organization_id": "org_00VU4IgqGndoMf0lc7UKIOQK",
  "billing_buyer_id": "bby_00VU4AEO8WUMsYy0kgsPH4Hs",
  "product_price_id": "pri_00VU3kihcAH1wOhKv5m87jre",
  "scheduled_product_price_id": null,
  "cancel_reason": null,
  "cancel_comment": null,
  "provider": null,
  "provider_subscription_id": null,
  "status": "active",
  "current_period_starts_at": "2026-09-26T14:02:11.000Z",
  "current_period_ends_at": "2027-09-26T14:02:11.000Z",
  "trial_ends_at": null,
  "scheduled_at": null,
  "past_due_at": null,
  "cancel_at": null,
  "canceled_at": null,
  "ended_at": null,
  "created_at": "2026-09-26T14:02:11.000Z",
  "updated_at": "2026-09-26T14:03:40.000Z",
  "created_by": "usr_00VU3uaZ6hv7T0HEdWkiyw8B",
  "updated_by": null
}
```

### `invoice`

A charge, frozen at issue (`BIL-8`).

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `invoice_id` | text | no | Prefixed id `inv_…` |
| `organization_id` | text → `organization` | no | The seller |
| `billing_buyer_id` | text → `billing_buyer` | no | The buyer (`BIL-2`) |
| `subscription_id` | text → `subscription` | no | Owner; every v1 charge has one |
| `number` | integer | yes | Per seller at issue; null while `draft` |
| `buyer_legal_name` | text | yes | Copied at issue; null while `draft` |
| `buyer_tax_number` | text | yes | Copied at issue; null while `draft` |
| `buyer_tax_number_kind` | text | yes | `cpf` · `cnpj`, copied; null while `draft` |
| `buyer_address` | jsonb | yes | `address_line`…`country` block copied; null: `draft`, or none given |
| `currency` | text | no | The seller's currency |
| `subtotal` | integer | no | Sum of non-discount lines |
| `discount` | integer | no | Minus discount lines' sum; `0` when none |
| `total` | integer | no | `subtotal − discount`, what is owed |
| `amount_paid` | integer | no | `0`, or `total` once paid; refunds live on `payment` |
| `document_storage_key` | text | yes | Rendered PDF (`turystack-backend-pattern` › `STG-6`); null until rendered |
| `status` | text | no | `draft` · `open` · `paid` · `void` · `uncollectible` (`BIL-9`) |
| `issued_at` | timestamptz | yes | Null while `draft` |
| `due_at` | timestamptz | yes | At issue; boleto: +`boleto_due_days`; renewal: period start; null while `draft` |
| `paid_at` | timestamptz | yes | Null: unpaid |
| `next_retry_at` | timestamptz | yes | Next automatic attempt; null: none |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write |
| `created_by` | text | yes | Buyer whose checkout issued it; null: the renewal scheduler |
| `updated_by` | text | yes | Operator who voided it; null: the system |

Lifecycle: No `deleted_*`. It is kept or `void`; only a `draft` is deleted.

- **Unique** `(organization_id, number) where number is not null`
- **Index** `(billing_buyer_id, issued_at desc)` · `next_retry_at where status = 'open'`

```json
{
  "invoice_id": "inv_00VU7AjLMu2kdDlK7ATmEVU8",
  "organization_id": "org_00VU4IgqGndoMf0lc7UKIOQK",
  "billing_buyer_id": "bby_00VU4AEO8WUMsYy0kgsPH4Hs",
  "subscription_id": "sub_00VU6OG8m6abnNrs7MT5PbmP",
  "number": 1042,
  "buyer_legal_name": "Padaria Estrela Ltda",
  "buyer_tax_number": "98765432000110",
  "buyer_tax_number_kind": "cnpj",
  "buyer_address": {
    "address_line": "Rua Augusta",
    "address_number": "1500",
    "address_complement": "Sala 4",
    "district": "Consolação",
    "city": "São Paulo",
    "region": "SP",
    "postal_code": "01310300",
    "country": "br"
  },
  "currency": "brl",
  "subtotal": 106800,
  "discount": 21360,
  "total": 85440,
  "amount_paid": 85440,
  "document_storage_key": "organizations/org_00VU4IgqGndoMf0lc7UKIOQK/invoice-document/inv_00VU7AjLMu2kdDlK7ATmEVU8/5d2c…5c6d.pdf",
  "status": "paid",
  "issued_at": "2026-09-26T14:02:11.000Z",
  "due_at": "2026-09-26T14:02:11.000Z",
  "paid_at": "2026-09-26T14:03:40.000Z",
  "next_retry_at": null,
  "created_at": "2026-09-26T14:02:11.000Z",
  "updated_at": "2026-09-26T14:03:40.000Z",
  "created_by": "usr_00VU3uaZ6hv7T0HEdWkiyw8B",
  "updated_by": null
}
```

### `invoice_line`

One amount on an invoice and what it is for.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `invoice_line_id` | text | no | Prefixed id `inl_…` |
| `organization_id` | text → `organization` | no | The seller |
| `invoice_id` | text → `invoice` | no | Owner; cascades for a `draft` |
| `billing_buyer_id` | text → `billing_buyer` | no | The buyer, copied from the invoice (`BIL-2`) |
| `product_price_id` | text → `product_price` | yes | Price charged or credited; null: a discount line |
| `coupon_redemption_id` | text → `coupon_redemption` | yes | Discount applied; null: a price line |
| `kind` | text | no | `subscription` · `proration` · `discount` |
| `description` | text | no | "Acme Pro · Anual", in the seller's language |
| `currency` | text | no | The invoice's currency |
| `amount` | integer | no | Minor units; negative for a credit or discount |
| `period_starts_at` | timestamptz | yes | Span charged or credited; null for a discount line |
| `period_ends_at` | timestamptz | yes | As above |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write |

Lifecycle: Timestamps only. Written once, with its invoice.

- **Check** exactly one of `product_price_id`, `coupon_redemption_id`
- **Check** `kind = 'discount'` exactly when `coupon_redemption_id` is set
- **Index** `invoice_id`

```json
{
  "invoice_line_id": "inl_00VU4wESGrLbUhq3anyIETYr",
  "organization_id": "org_00VU4IgqGndoMf0lc7UKIOQK",
  "invoice_id": "inv_00VU7AjLMu2kdDlK7ATmEVU8",
  "billing_buyer_id": "bby_00VU4AEO8WUMsYy0kgsPH4Hs",
  "product_price_id": "pri_00VU3kihcAH1wOhKv5m87jre",
  "coupon_redemption_id": null,
  "kind": "subscription",
  "description": "Acme Pro · Anual",
  "currency": "brl",
  "amount": 106800,
  "period_starts_at": "2026-09-26T14:02:11.000Z",
  "period_ends_at": "2027-09-26T14:02:11.000Z",
  "created_at": "2026-09-26T14:02:11.000Z",
  "updated_at": "2026-09-26T14:02:11.000Z"
}
```

### `payment_method`

A way to charge again: a kept card, a Pix Automático mandate, or boleto as the standing choice.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `payment_method_id` | text | no | Prefixed id `pmt_…` |
| `organization_id` | text → `organization` | no | The seller |
| `billing_buyer_id` | text → `billing_buyer` | no | Owner |
| `kind` | text | no | `card` · `pix_automatic` · `boleto` |
| `brand` | text | yes | `visa`, `mastercard`, …; null unless a card |
| `last4` | text | yes | Null unless a card |
| `exp_month` | integer | yes | Null unless a card |
| `exp_year` | integer | yes | Four digits; null unless a card |
| `institution` | text | yes | Payer's bank; null unless an authorized mandate |
| `mandate_limit` | integer | yes | Ceiling per charge; null: no ceiling, or not a mandate |
| `currency` | text | yes | Beside `mandate_limit`; null unless it is set |
| `mandate_period` | text | yes | `month` · `year`; null unless a mandate |
| `mandate_interval_count` | integer | yes | Units per charge; null unless a mandate |
| `provider` | text | no | Seller's provider when saved |
| `provider_payment_method_id` | text | yes | Card token or mandate id (`BIL-14`); null for `boleto` |
| `is_default` | boolean | no | The method renewals charge (`BIL-15`) |
| `status` | text | no | `pending` · `active` · `rejected` · `expired` · `revoked` |
| `mandate_starts_at` | timestamptz | yes | First charge allowed; null unless a mandate |
| `mandate_ends_at` | timestamptz | yes | Null: until revoked, or not a mandate |
| `mandate_authorized_at` | timestamptz | yes | Bank-reported consent; null unless an `active` or later mandate |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write |
| `deleted_at` | timestamptz | yes | "Remover", a withdrawal (`ARC-DAT-4`); null while live |
| `created_by` | text | yes | Who inserted it; null: seed or job |
| `updated_by` | text | yes | Last writer; null: seed or job |
| `deleted_by` | text | yes | Who withdrew it; null while live |

Lifecycle: "Remover" sets `deleted_at`; payments still point at it.

- **Unique** `(billing_buyer_id) where is_default and deleted_at is null`
- **Unique** `(organization_id, provider, provider_payment_method_id) where provider_payment_method_id is not null`
- **Index** `billing_buyer_id where deleted_at is null`

```json
{
  "payment_method_id": "pmt_00VU5Tb8Kjem3VySsZMy4NGV",
  "organization_id": "org_00VU4IgqGndoMf0lc7UKIOQK",
  "billing_buyer_id": "bby_00VU4AEO8WUMsYy0kgsPH4Hs",
  "kind": "card",
  "brand": "visa",
  "last4": "4242",
  "exp_month": 8,
  "exp_year": 2028,
  "institution": null,
  "mandate_limit": null,
  "currency": null,
  "mandate_period": null,
  "mandate_interval_count": null,
  "provider": "sandbox",
  "provider_payment_method_id": "T-2V8K4L",
  "is_default": true,
  "status": "active",
  "mandate_starts_at": null,
  "mandate_ends_at": null,
  "mandate_authorized_at": null,
  "created_at": "2026-09-26T14:02:11.000Z",
  "updated_at": "2026-09-26T14:03:40.000Z",
  "deleted_at": null,
  "created_by": "usr_00VU3uaZ6hv7T0HEdWkiyw8B",
  "updated_by": null,
  "deleted_by": null
}
```

### `payment`

One attempt to collect one invoice (`BIL-12`).

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `payment_id` | text | no | Prefixed id `pay_…` |
| `organization_id` | text → `organization` | no | The seller |
| `invoice_id` | text → `invoice` | no | Owner |
| `billing_buyer_id` | text → `billing_buyer` | no | The buyer (`BIL-2`) |
| `payment_method_id` | text → `payment_method` | yes | Saved method charged; null: a one-off |
| `kind` | text | no | `card` · `pix` · `pix_automatic` · `boleto` |
| `amount` | integer | no | The invoice's `total`; v1 collects in full |
| `currency` | text | no | The invoice's currency |
| `attempt_number` | integer | no | 1, 2, 3… per invoice |
| `instructions` | jsonb | yes | `{pix_code}` or `{boleto_line, boleto_document_url}`; null: no action |
| `failure_code` | text | yes | Normalised by the adapter; null unless failed |
| `failure_message` | text | yes | Provider's words, for operators only (`ARC-ERR-5`); null unless failed |
| `provider` | text | no | The provider called |
| `provider_payment_id` | text | yes | Charge at the provider; null until it accepted the call |
| `status` | text | no | `pending`·`succeeded`·`failed`·`expired`·`refunded` (`BIL-13`) |
| `expires_at` | timestamptz | yes | Pix/boleto payable until; null when no `instructions` |
| `paid_at` | timestamptz | yes | Null: not collected |
| `failed_at` | timestamptz | yes | Null unless `failed` |
| `refunded_at` | timestamptz | yes | Null: not refunded |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write |
| `created_by` | text | yes | Buyer who pressed "Pagar"; null: the scheduler |
| `updated_by` | text | yes | Seller or operator who refunded it; null: the system |

Lifecycle: No `deleted_*`. Every attempt is kept.

- **Unique** `(invoice_id, attempt_number)`
- **Unique** `(organization_id, provider, provider_payment_id) where provider_payment_id is not null`
- **Index** `(status, expires_at) where status = 'pending'`

`failure_code` values: `declined` · `insufficient_funds` · `expired_card` · `invalid_data` · `authentication_required` · `processing_error`.

```json
{
  "payment_id": "pay_00VU60xoO3IE5Q9ZYP5Qe4YF",
  "organization_id": "org_00VU4IgqGndoMf0lc7UKIOQK",
  "invoice_id": "inv_00VU7AjLMu2kdDlK7ATmEVU8",
  "billing_buyer_id": "bby_00VU4AEO8WUMsYy0kgsPH4Hs",
  "payment_method_id": "pmt_00VU5Tb8Kjem3VySsZMy4NGV",
  "kind": "card",
  "amount": 85440,
  "currency": "brl",
  "attempt_number": 1,
  "instructions": null,
  "failure_code": null,
  "failure_message": null,
  "provider": "sandbox",
  "provider_payment_id": "P-9T4R1M",
  "status": "succeeded",
  "expires_at": null,
  "paid_at": "2026-09-26T14:03:40.000Z",
  "failed_at": null,
  "refunded_at": null,
  "created_at": "2026-09-26T14:02:11.000Z",
  "updated_at": "2026-09-26T14:03:40.000Z",
  "created_by": "usr_00VU3uaZ6hv7T0HEdWkiyw8B",
  "updated_by": null
}
```

### `billing_webhook`

One row per notification the provider sends to `/api/v1/webhooks/billing/<billing_seller_id>`. The route writes it, the consumer updates it and the schedule reads it (`BIL-16`).

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `billing_webhook_id` | text | no | Prefixed id `bwh_…` |
| `organization_id` | text → `organization` | no | The seller the event is about |
| `billing_seller_id` | text → `billing_seller` | no | Seller whose URL and secret received it |
| `provider` | text | no | The sending provider |
| `provider_event_id` | text | no | The provider's event id |
| `type` | text | no | Normalised; `unsupported` has no effect |
| `payload` | jsonb | no | Body as received; personal fields redacted on erasure |
| `attempts` | integer | no | Times the consumer tried; default 0 |
| `last_error` | text | yes | Last failure, cut short; null: none failed |
| `status` | text | no | `received` · `processed` · `ignored` · `failed` |
| `occurred_at` | timestamptz | no | Provider's clock; the apply order (`BIL-17`) |
| `processed_at` | timestamptz | yes | When the consumer finished; null until then |
| `created_at` | timestamptz | no | When the route stored it |
| `updated_at` | timestamptz | no | Last write |

Lifecycle: No audit trio, no `deleted_*`. The system writes it; it is kept forever.

- **Unique** `(provider, provider_event_id)`: a resend finds the row and publishes nothing (`TAB-14`)
- **Index** `(status, updated_at)`: for the schedule

`type` values: `payment_succeeded` · `payment_failed` · `payment_expired` · `payment_refunded` · `mandate_authorized` · `mandate_rejected` · `mandate_revoked` · `payment_method_expired` · `unsupported`.

`status` is `ignored` when the event is `unsupported`, or older than the state it speaks of (`BIL-17`).

```json
{
  "billing_webhook_id": "bwh_00VU6YKUSnFICI8jpWHGZ39E",
  "organization_id": "org_00VU4IgqGndoMf0lc7UKIOQK",
  "billing_seller_id": "bsl_00VU1YuJ6DHEPEKrdUxJOtpI",
  "provider": "sandbox",
  "provider_event_id": "E-7Y3P0B",
  "type": "payment_succeeded",
  "payload": {
    "id": "E-7Y3P0B",
    "subject": "P-9T4R1M",
    "state": "paid"
  },
  "attempts": 1,
  "last_error": null,
  "status": "processed",
  "occurred_at": "2026-09-26T14:03:38.000Z",
  "processed_at": "2026-09-26T14:03:40.000Z",
  "created_at": "2026-09-26T14:03:39.000Z",
  "updated_at": "2026-09-26T14:03:40.000Z"
}
```

## Variants

What a variant does not mention stays as written above.

| The project | What changes |
| --- | --- |
| Only the platform sells | The seed writes one `billing_seller`, the platform's. The tables do not change (`BIL-4`) |
| Organizations sell too | *When an organization sells*, below |
| A person buys, not an organization | `billing_buyer.buyer_user_id → user` replaces `buyer_organization_id`; unique `(organization_id, buyer_user_id)`. The person still signs in first (`BIL-25`); no organization is provisioned |
| Both buy | Both columns, nullable, at most one set (`REL-6`) |
| Someone with no account buys, at the counter | Neither column is set. `legal_name` and `phone` identify the buyer; one active row per phone and seller. Signing up later fills `buyer_user_id` on the same row |
| No organizations at all | The platform is the only seller and the person is the buyer. `organization_id` leaves every table; what was unique per seller becomes unique in the table |
| Workspaces | Nothing. A product that reports by workspace adds `workspace_id` to `invoice`, frozen at issue; never to `billing_seller` or `billing_buyer` |

### When an organization sells

A customer organization charges its own buyers inside the product, and the
platform may keep a fee. Both kinds of sale use the same tables; the seller
tells them apart:

```text
platform ──────── sells a plan ─────────> organization      seller: the platform's row
organization ──── sells its products ───> person or organization   seller: the organization's row
                        │
                        ├── charged on the organization's own account at the provider
                        ├── application fee ──> the platform
                        └── the rest ──> payout ──> the organization's bank account
```

`billing_seller` gains:

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `platform_fee_basis_points` | integer | no | The platform's fee, `100` = 1%; `0` for none |
| `bank_name` | text | yes | Where payouts land; null until informed |
| `bank_account_last4` | text | yes | Last digits only (`BIL-28`) |
| `account_requirements` | jsonb | no | What the provider still asks, `[{ requirement, reason }]`; empty when nothing |
| `is_platform` | boolean | no | The platform's own row; only one, by partial unique index |
| `account_status` | text | no | The provider's word: `none` · `in_review` · `action_required` · `rejected` · `active` |
| `requirements_due_at` | timestamptz | yes | Deadline; null: none |

```json
{
  "platform_fee_basis_points": 100,
  "bank_name": "Banco Exemplo",
  "bank_account_last4": "4821",
  "account_requirements": [],
  "is_platform": false,
  "account_status": "active",
  "requirements_due_at": null
}
```

`status` stays the platform's decision: `active` · `suspended`.
`credentials_secret_name` and `webhook_secret_name` leave the table. The
platform's own credentials act on the account, and its own secret verifies the
notifications (`BIL-16`).

`invoice` gains:

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `platform_fee_basis_points` | integer | yes | Fee copied at issue; null on the platform's own sales |
| `application_fee_amount` | integer | no | What the platform kept; `0` when none |
| `application_fee_refunded_amount` | integer | no | Fee returned with refunds; never above the fee |
| `provider_fee_amount` | integer | no | What the provider charged the seller |

```json
{
  "platform_fee_basis_points": 100,
  "application_fee_amount": 1500,
  "application_fee_refunded_amount": 0,
  "provider_fee_amount": 4485
}
```

#### `payout`

Money the provider sent from the seller's balance to its bank (`BIL-30`).

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `payout_id` | text | no | Prefixed id `pyo_…` |
| `organization_id` | text → `organization` | no | The seller |
| `billing_seller_id` | text → `billing_seller` | no | The account it left |
| `provider` | text | no | Adapter in use |
| `provider_payout_id` | text | no | The payout there |
| `currency` | text | no | The seller's currency |
| `amount` | integer | no | What reaches the bank |
| `failure_code` | text | yes | Why it failed; null otherwise |
| `status` | text | no | `pending` · `in_transit` · `paid` · `failed` · `canceled` |
| `arrives_at` | timestamptz | no | When the bank should have it |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write |

Lifecycle: No audit trio, no `deleted_*`.

- **Unique** `(provider, provider_payout_id)`
- **Index** `(billing_seller_id, arrives_at desc)`

```json
{
  "payout_id": "pyo_00VU7AjLMu2kdDlK7ATmEVU8",
  "organization_id": "org_00VU4IgqGndoMf0lc7UKIOQK",
  "billing_seller_id": "bsl_00VU1YuJ6DHEPEKrdUxJOtpI",
  "provider": "sandbox",
  "provider_payout_id": "O-4T8R2K",
  "currency": "brl",
  "amount": 148500,
  "failure_code": null,
  "status": "paid",
  "arrives_at": "2026-09-30T12:00:00.000Z",
  "created_at": "2026-09-28T03:10:00.000Z",
  "updated_at": "2026-09-30T12:04:10.000Z"
}
```

Before the first sale, the project decides and writes down:

- who pays the provider's fee, and who answers for a disputed charge: the seller or the platform;
- which sales carry the platform's fee; a sale settled outside the provider, in cash, has none;
- whether a refund returns the fee;
- what the organization may do while its account is not `active`: prepare its catalogue, record a cash sale, or nothing.

## Invariants

| ID | Law (one line) | Class | Gate |
| --- | --- | --- | --- |
| BIL-1 | `organization_id` on every billing row is the **seller** (`SCP-2`). A buyer is never there, only in `billing_buyer`. | constitutional | `manual` |
| BIL-2 | A buyer reaches billing only through `billing_buyer_id`, resolved on the server from the session (`ARC-SEC-1`, `SCP-3`). Every buyer-owned table carries it. | constitutional | `manual` |
| BIL-3 | A `billing_buyer` names one buying organization, in `buyer_organization_id`, and never the seller. There is one row per buyer per seller. | constitutional | `manual` |
| BIL-4 | An organization sells only while its `billing_seller` is `active`. Becoming a seller adds a row, never a schema (`EVO-3`). | constitutional | `manual` |
| BIL-5 | A seller charges only in `billing_seller.currency`. Every price, quote, invoice, line and payment carries it. Multi-currency is out of v1. | constitutional | `manual` |
| BIL-6 | A referenced price never changes `amount`, `currency`, `billing_interval`, `interval_count` or `trial_days`. A change is a new row; the old one is `archived`. | constitutional | `manual` |
| BIL-7 | A checkout quote (`currency`, `subtotal`, `discount`, `total`) freezes when it leaves `open`, and the invoice is issued from it. Editing reopens it and voids its open invoice. | constitutional | `manual` |
| BIL-8 | An invoice freezes its amounts and the buyer's details at issue. `number` comes from the counter, locked `FOR UPDATE` only at issue (`ARC-CON-4`). | constitutional | `manual` |
| BIL-9 | `invoice.status` is only `draft · open · paid · void · uncollectible`. "Falhou" (open, last payment failed) and "Estornada" (paid, payment refunded) are derived, never stored. | constitutional | `manual` |
| BIL-10 | A billing buyer has at most one live subscription (`trialing`, `active`, `past_due`, `incomplete`). A partial unique index enforces it. | constitutional | `manual` |
| BIL-11 | A change that leaves a credit above today's charge is scheduled for the period's end. Billing never stores a balance. | constitutional | `manual` |
| BIL-12 | A `payment` is committed `pending` **before** the provider call. That call is never inside a transaction (`ARC-CON-3`). | constitutional | `grit:no-external-call-in-tx` |
| BIL-13 | A refund reverses a whole payment: `status` becomes `refunded` and `refunded_at` is set. Partial refunds are out of v1. | constitutional | `manual` |
| BIL-14 | Billing stores only `brand`, `last4`, `exp_month`, `exp_year` and the provider token. Card number and security code never reach storage, logs or responses (`ARC-SEC-7`). | constitutional | `manual` |
| BIL-15 | Each buyer has exactly one live `is_default` method, and renewals charge it. | constitutional | `manual` |
| BIL-16 | A provider notification is verified with its seller's webhook secret (`ARC-SEC-8`). One transaction stores it in `billing_webhook` and publishes it as an event; then it is acknowledged. The consumer applies the effect. | constitutional | `manual` |
| BIL-17 | `payment` and `payment_method` statuses only move forward. An event older by `occurred_at` has no effect, and its row says `ignored`. | constitutional | `manual` |
| BIL-18 | A `checkout_session` is written only for a signed-in person. Only that person reads and changes it (`SCP-7`, `ARC-SEC-3`). | constitutional | `manual` |
| BIL-19 | The public catalogue shows only `active` products and prices of an `active` seller, and quotes without writing. | constitutional | `manual` |
| BIL-20 | The portal needs `console:billing.*`. A checkout needs `console:billing.purchase`, or IAM provisions an organization (`IAM-19`). Sellers use `console:sales.*`; the platform uses `backoffice:billing.*`. | constitutional | `manual` |
| BIL-21 | Billing never writes IAM's tables, nor IAM billing's. A billing read joins the organization or the person it shows (`REL-7`, `IAM-18`); an action between the two is a flow over each one's operations (`IAM-19`). | constitutional | `manual` |
| BIL-22 | A coupon's uses are counted from non-voided redemptions, under a lock on the coupon (`ARC-CON-4`). A buyer has one live redemption per coupon. | constitutional | `manual` |
| BIL-23 | A `past_due` subscription keeps access until `past_due_at` + `grace_days`. Then, if unpaid, one transaction makes it `canceled` and its open invoice `uncollectible`. | constitutional | `manual` |
| BIL-24 | Provider credentials and the webhook key are never on the seller row. `*_secret_name` points into the secret store, and only the adapter reads it (`TAB-13`, `ARC-SEC-11`). | constitutional | `manual` |
| BIL-25 | Every buyer is an organization: the session's, or one IAM provisions (`IAM-19`). The person placing the order signs in at `auth` first (`IAM-7`); a purchase never creates a person. | constitutional | `manual` |
| BIL-26 | Money that arrives for a dead order is recorded `succeeded` and refunded in full at once. It never revives the order or becomes a balance (`BIL-11`). | constitutional | `manual` |
| BIL-27 | A trial starts only at sign-up, on a price with `trial_days > 0`, for a buyer that never subscribed at this seller. Checkout never grants a trial. | constitutional | `manual` |
| BIL-28 | An organization charges through its own account at the provider, and only while `account_status` and `status` are both `active`. | constitutional | `manual` |
| BIL-29 | The platform's fee is copied to the invoice at issue and never read back from the seller. A new fee reaches only the next charges. | constitutional | `manual` |
| BIL-30 | A payout is the provider's record. Only its notifications write and move it (`BIL-16`), in any order (`BIL-17`); it is never calculated from invoices. | constitutional | `manual` |

**How it applies**

- `BIL-2`: a `checkout_session` only points at the buyer; the person owns it (`BIL-18`).
- `BIL-8`: each line rounds once, halves away from zero. `subtotal` and `discount` come from sums of lines; `total = subtotal − discount`.
- `BIL-11`: this covers a downgrade and a longer-to-shorter interval.
- `BIL-12`: the provider receives the key `<invoice_id>:<attempt_number>`, built from the row and never stored apart. A retry then never charges twice there (`ARC-IDM-2`, `ARC-IDM-7`).
- `BIL-15`: the default can be removed only after another method takes the role. Removal sets `deleted_at`.
- `BIL-16`, consumer: it marks the row. It writes a failure on the row and rethrows, and the queue delivers again.
- `BIL-16`, schedule: it only publishes again what stood still (`ARC-DEL-10`, `manual`).
- `BIL-17`: subscription status is derived from billing's own rows, never from events.
- `BIL-18`: no quote is stored before sign-in. The `order_number` counter is locked only at submit.
- `BIL-19`, seller: IAM resolves its slug (`IAM-18`, an `ARC-SEC-1` exception). No enumerable id is exposed.
- `BIL-19`, limits: the reverse proxy or API gateway limits the rate, never a shared store by default (`ARC-CON-12`).
- `BIL-19`, coupon: a quoted coupon is validated again when the session opens.
- `BIL-20`: `checkout` and `webhooks` own no permission namespace (`IAM-5`); billing's permissions cover them.
- `BIL-21`: the operations cover slugs, organization provisioning and release, and seat counts. A flow reads the seat limit here and hands it to IAM (`IAM-20`, `ARC-LAY-4`).
- `BIL-22`: `is_first_purchase_only` refuses a buyer that ever paid this seller.
- `BIL-26`: a dead order is a Pix or boleto paid after its invoice was voided or its session expired.
- `BIL-27`: a trial requires no payment method. At `trial_ends_at` the default method is charged; with none, the subscription becomes `expired`.
- `BIL-28`: the account's documents, bank number and proof of identity are typed at the provider or go straight to it. They are never stored, logged or published.
- `BIL-29`: what the seller received is `amount_paid` less its fees and refunds, from the invoice's own columns.

## Across domains

- **Offers** "open a trial" to the app's sign-up flow (`BIL-27`). IAM never calls billing.
- **Offers** "erase an organization" (`ARC-DAT-3`):
  - its `billing_buyer` rows become `erased`;
  - snapshots and `cancel_comment` are cleared, and payloads redacted;
  - provider tokens are deleted;
  - invoices are kept (`ARC-DAT-2`).
- **Offers** "get the seat limit" of an organization, for the flows that add people to it (`IAM-20`):
  - it answers the `seats` entitlement of the platform subscription in `trialing`, `active` or `past_due`;
  - `unlimited` when `limit_value` is null;
  - `no_subscription` otherwise; an `incomplete` one grants no seats.
- **Consumes** IAM operations (`BIL-21`). Provisioning and release go by `checkout_session_id`.
- **Publishes** after commit (`ARC-CON-5`):
  - the `billing` topics of `12-model-notification.md`, declared in `domains/billing/src/notifications/` (`NTF-13`);
  - audit actions (`ADT-3`), read in the seller's organization (`ADT-5`).
- **Writes** invoice PDFs to `INVOICE_DOCUMENT` (`turystack-backend-pattern` › `STG-6`). The storage route signs them from the key the invoice's read answered (`turystack-backend-pattern` › `STG-7`).
- **Owns** its provider ports in `domains/billing/src/ports/` and their adapters in `domains/billing/src/adapters/` (`ARC-LAY-8`, `turystack-backend-pattern` › `ADP-L1`). For example:
  - `payment`, a strategy over Stripe, the App Store and Google Play: verify a webhook, normalise its event, read a subscription and its transactions;
  - `payment-gateway`, direct to Stripe: checkout, subscription changes, refund, connected account, payout.
- **Fills** the `provider` set with the adapters the domain ships. `BillingModule.registerAsync` receives their credentials from each app that delivers billing, never from the environment.
- **Seeds** the platform organization's `billing_seller` in `pending`, with the legal name, tax number and currency the generator asks for. It also seeds the permission keys (`ARC-SEC-12`, `EVO-5`):
  - `console:billing.read · .update · .purchase · .cancel · .pay`;
  - `console:sales.read · .manage_catalogue · .manage_coupons · .manage_subscriptions · .refund · .manage_profile`;
  - the six of `console:sales.*`, also under `backoffice:billing.*`.
