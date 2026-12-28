---
name: turystack-modeling-pattern
description: "How a Turystack product is modelled: what becomes a table, how tables relate, how rows are scoped to a customer, how a model changes once it has rows. Open it before writing a migration, adding an entity, changing a cardinality or designing a domain. Covers identity and naming, keys, nulls, money, closed sets, relationships and cascade, tenancy and scoped uniqueness, additive evolution. Five models with variants (no workspaces, no organizations, phone instead of e-mail, organizations that sell): IAM (organization, workspace, user, membership, role, permission), billing (plans, prices, coupons, checkout, subscriptions, invoices, payments, provider webhooks), notification (inbox, topics, e-mail deliveries, preferences), data transfer (export and import jobs, a record per row) and audit trail (append-only events, action catalogue). Postgres only; DynamoDB is not modelled. Code mechanics and file storage: turystack-backend-pattern. Boundaries, consistency and data lifetime: turystack-architecture-pattern."
---

# turystack-modeling-pattern

What is a table, how tables relate, and who owns each row.

## How to use

1. Read `01-pattern.md`. It holds every general rule and a ❌/✅ list.
2. If a model below covers your domain, follow it. The CLI generates IAM literally.
   Use the others unchanged unless the project writes down why. Each shows its
   fullest form; read its *Variants* for your project.
3. For a new domain, copy the six-section template at the end of `01-pattern.md` and
   use any model file as the example.
4. For the code, read `turystack-backend-pattern`. For boundaries, transactions,
   retention and erasure, read `turystack-architecture-pattern`.

| File | Read it for |
| --- | --- |
| `01-pattern.md` | Tables, keys, naming, nulls, relationships, tenancy, migrations, a search index |
| `10-model-iam.md` | Sign-in, organizations, workspaces, members, roles, permissions, or people only |
| `11-model-billing.md` | Plans, prices, coupons, checkout, subscriptions, invoices, payments, organizations that sell |
| `12-model-notification.md` | Inbox, topics, e-mail deliveries, preferences |
| `14-model-data-transfer.md` | CSV/JSON/JSONL export and import, a record per row |
| `15-model-audit-trail.md` | Who changed what, the action catalogue, audit reads |

Each law has a stable id (`TAB-2`, `BIL-13`) that reviews and gates cite. Laws of
another skill (`ARC-*`, `ENT-*`) are cited, never restated.
