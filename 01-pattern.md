# The pattern

**Rules defined here:** `TAB-1` … `TAB-20` · `REL-1` … `REL-7` ·
`SCP-1` … `SCP-7` · `EVO-1` … `EVO-5`.

This file holds every general rule. The models (`10`–`15`) apply the rules and
never restate them.

## Three layers

- **Shape** — tables, columns, keys, tenancy. This skill covers it. It is the
  slowest to change, because rows already use it.
- **Rules** — what the domain enforces on the shape (a second workspace is
  refused). They live in use cases and entities.
- **Presentation** — what a screen shows. It never enforces a rule
  (`ARC-SEC-2`).

The costliest mistakes, in order:

1. A policy modelled as a shape: "this plan has one workspace" (`EVO-3`).
2. A row that cannot say which customer owns it (`SCP-2`).
3. A unique without the tenant: `unique(slug)` (`SCP-5`).
4. A polymorphic key: `target_type` + `target_id` (`REL-6`).
5. A null with no stated meaning (`TAB-7`).

## Tables and columns

| ID | Law (one line) | Class | Gate |
| --- | --- | --- | --- |
| TAB-1 | A thing with its own identity and lifetime is a table. A value that lives inside one parent row, and is always read with it, is a column. | constitutional | `manual` |
| TAB-2 | A table's name carries its domain prefix (`iam_user`); a column's never does. The primary key is the entity's name + `_id` (`user_id`). A foreign key, and the id in a route's path, repeats the name of the key it references. | constitutional | `gate:model-key-naming` |
| TAB-3 | Every table has `created_at` and `updated_at`. A table whose rows can be withdrawn has `deleted_at` (`ARC-DAT-4`). | constitutional | `manual` |
| TAB-4 | A closed set the product owns is `text` + a Zod enum, never a database enum, with its values declared once. A set the customer can extend is a table. | constitutional | `manual` |
| TAB-5 | A table is singular `snake_case`. A boolean starts with `is_`/`has_`, an instant ends in `_at`, and a duration names its unit. The schema key, entity property and wire field spell the column unchanged. | constitutional | `gate:model-field-case` |
| TAB-6 | Money is an integer in minor units, named for the thing (`amount`, `total`), with `currency` beside it. Never a float. | constitutional | `manual` |
| TAB-7 | A nullable column has one stated meaning for its null. Absence is never `''`, `0`, `-1` or the epoch. | constitutional | `manual` |
| TAB-8 | A secret that is only compared is stored as a hash, and the column says so: `password_hash`, `code_hash` (`ARC-SEC-6`). | constitutional | `manual` |
| TAB-9 | A table a person writes has `created_by` and `updated_by`, plus `deleted_by` with soft delete. They are `text`, not FKs: the seed and jobs also write, as null (`ARC-SEC-9`). | constitutional | `manual` |
| TAB-10 | Closed-set values are lowercase `snake_case` (`active`, `password_reset`), the same string in column, Zod enum and wire. Never `SCREAMING_CASE`, never a label. | constitutional | `gate:model-enum-case` |
| TAB-11 | A key names its role, `<role>_<key>`, when the row points at one table twice or the plain name means something else (`buyer_organization_id` → `iam_organization`). Never `owner`, `customer_ref`. | constitutional | `gate:model-key-naming` |
| TAB-12 | An id from another system is `provider` + `provider_<object>_id`, named for the provider's record (`provider_customer_id`, `provider_invoice_id`). Never a bare external `provider_id`, `external_id`, `*_ref`, `stripe_id`. | constitutional | `gate:model-key-naming` |
| TAB-13 | A pointer says where the value lives: `<purpose>_secret_name` for a stored secret (`ARC-SEC-11`), `<purpose>_storage_key` for a private file, `<purpose>_url` for a public file. | constitutional | `gate:model-key-naming` |
| TAB-14 | No product column stops a repeated request or message: no `idempotency_key`, no `dedup_key`. The libraries keep those keys (`ARC-IDM-1`, `ARC-IDM-6`). | constitutional | `manual` |
| TAB-15 | `_id` ends only a key (PK, FK, `provider_<object>_id`). Any other identifier is `<thing>_number` or `<thing>_code`: `tax_number`, `coupon.code`. | constitutional | `gate:model-key-naming` |
| TAB-16 | A closed set, and each shape a route answers for one entity, carries its name in the contract with `.meta({ id })`. One name is one schema. | constitutional | `manual` |
| TAB-17 | Every table has `is_test boolean not null default false`, added by the schema builder and never declared by hand. It is `true` exactly for a row a test wrote. | constitutional | `manual` |
| TAB-18 | Text a user writes for others to read (a name, a description, terms, a customer's review) is an i18n field, `schema.i18nText(LOCALES)`, never `text`. | constitutional | `manual` |
| TAB-19 | An entity is a strong aggregate or a weak entity, which exists only inside its owner's context. A strong aggregate keeps the short name. A weak entity's name opens with its context, and every artifact spells the whole name. | constitutional | `manual` |
| TAB-20 | A table's own key is a prefixed, sortable id, `<prefix>_<24 base62>`. Every table declares its own prefix. The repository of `@turystack/nestjs-database` generates the key on insert; the project never does, by hand or with a library. | constitutional | `gate:model-key-prefix` · `gate:no-hand-made-id` |

**How it applies**

- `TAB-1`: ask "can it be created or removed on its own?". An address always shown
  with its organization is columns; an address book the customer edits is a table.
- `TAB-2`, strong aggregate: the key drops the domain prefix (`iam_user.user_id`,
  `billing_invoice.invoice_id`). When that is ambiguous across domains, it keeps the
  whole table name (`billing_webhook.billing_webhook_id`).
- `TAB-2`, weak entity (`TAB-19`): the key is the whole name, context included
  (`billing_catalog_product_price.product_price_id`,
  `shipping_label_sequence.shipping_label_sequence_id`,
  `store_member.store_member_id`).
- `TAB-2`, 1:1 extension: a table whose single primary key is the parent's id and also
  a foreign key to the parent's key. It shares that key and may carry its name
  (`account_settings.account_id` → `account.account_id`). The structure defines it,
  never a list.
- `TAB-2`, extension's routes: the path id is the parent's key
  (`account-settings/{account_id}`).
- `TAB-2`: a table of no domain keeps its name (`oauth_store_record`, `test_run`). A
  natural key is a scoped unique, never the PK.
- `TAB-4`: declare the values in `packages/database/src/schema/<domain>.enums.ts`
  (`OTP_PURPOSES`), the column as `schema.text({ enum: OTP_PURPOSES })` and the domain's
  schema as `z.enum(OTP_PURPOSES)`. The repository's row is already typed.
- `TAB-7`: a column null for two reasons needs a state column instead.
- `TAB-12`: one `provider` covers every such id on the row. Two providers take a role
  prefix (`payment_provider` + `payment_provider_charge_id`).
- `TAB-12`: unique on the pair (a written `SCP-5` exception) or on the pair plus its
  scope.
- `TAB-12`: `provider_user_id` is the provider's user, never a key to `user`. A key to a
  table whose name holds `provider` stays a key (`provider_id` beside a `provider`
  table).
- `TAB-12`: the row's state changes only after the provider confirms. If that comes
  later, the closed set needs a pending value (`turystack-backend-pattern` › `UC-12`).
- `TAB-13`: the storage context's visibility decides private or public. In a jsonb list
  the item is `storage_key` or `url`.
- `TAB-13`, private: read only through `sign-download`; never keep a stored or signed URL
  (`ARC-SEC-7`).
- `TAB-13`, public: the full URL of the project's own storage, never of anywhere else.
  The write committed it or checked it against the context's folder for that row
  (`turystack-backend-pattern` › `STG-1`, `turystack-backend-pattern` › `STG-5`).
- `TAB-14`: `@turystack/nestjs-idempotency` keeps a request's key,
  `@turystack/nestjs-events` a message's. A library's own tables keep their columns.
- `TAB-14`: a column that says which fact a row came from is `<thing>_reference`, named
  for what it refers to, or the sender's `provider_<object>_id` (`TAB-12`).
- `TAB-14`: that column is unique only when the business says once per fact: one invoice
  per covered period, one `<domain>_webhook` row per notification (`ARC-DEL-10`).
- `TAB-16`: the id is the export in PascalCase, in full, without the role suffix
  (`roleKindSchema` → `RoleKind`, `roleItem` → `Role`, `profileResponse` → `Profile`).
  Two schemas under one name fail the document build.
- `TAB-17`: a test's row comes through the test audience, or through a product route the
  E2E called inside a run. `is_test` is stamped at insert from the test context, never
  written by a caller, never changed.
- `TAB-17`: outside a test, a test row does not exist: the repository answers none and
  writes none (`turystack-backend-pattern` › `05-repositories.md`). Only SQL written by
  hand and the test cleanup read the column. A provider object made for the row carries the run's
  mark.
- `TAB-18`: the schema builder adds one `jsonb` with the **reference** as typed (`$ref`)
  and a translation per served locale, `<field>_source_locale`, a generated
  `<field>_<locale>` per locale, a generated `<field>_reference` and `i18n_revision`.
- `TAB-18`: `<field>_<locale>` is `coalesce(<field>->>'<locale>', <field>->>'$ref')`. A
  query with no locale reads `<field>_reference`.
- `TAB-18`: there is no default locale and no writer locale. The translator detects the
  reference's language; `<field>_source_locale` is `null` until then.
- `TAB-18`: a field sorted, filtered or searched stays `queryable` (one btree per locale,
  a trigram GIN with `search: true`). A long text only read is `queryable: false`.
- `TAB-18`: a key, a code, a slug, a closed set or a person's own name is not i18n. Never
  use a column per language (`name_pt`, `name_en`) or a translation table.
- `TAB-20`: in `usr_00VTzkOEyE9SeFK6Zu8GaYEK`, the first 9 characters after the prefix are
  the creation instant and the last 15 are random. Ids sort by creation.
- `TAB-20`: a prefix is 2 to 4 lowercase letters, unique in the schema, written in the
  model beside the key (`iam_user` → `usr`, `billing_invoice` → `inv`). `obx`, `tre` and
  `idk` are the libraries' own.
- `TAB-20`: the schema refuses to boot with a duplicate, invalid or reserved prefix, or an
  `idRef` to a prefix no table owns. Another table's id is a 422 (`wrong_id_prefix`)
  before any query.
- `TAB-20`: declare the key `schema.id('<prefix>')` and a foreign key
  `schema.idRef('<prefix of the table it points at>')`. The entity reads both as
  `PrefixedIdSchema('<prefix>')` (`@turystack/fields`). The column is `text COLLATE "C"`,
  never `uuid`.
- `TAB-20`, 1:1 extension: declare `schema.idRef('<parent prefix>').primaryKey()` plus
  `schema.foreignKey(…)` to the parent's key. It has no prefix of its own, and the insert
  writes the parent's id.
- `TAB-20`: the natural key of a table of no domain stays the caller's.

| Table | PK | Id prefix (`TAB-20`) | FK elsewhere |
| --- | --- | --- | --- |
| `iam_user` | ✅ `user_id` · ❌ `id`, `iam_user_uuid` | `usr` | `user_id`, `actor_user_id` |
| `billing_invoice` | ✅ `invoice_id` | `inv` | `invoice_id` |
| `billing_webhook` | ✅ `billing_webhook_id` (`webhook_id` is ambiguous) | `bwh` | `billing_webhook_id` |
| `billing_catalog_product_price` (weak, of `Product`) | ✅ `product_price_id` · ❌ `price_id`, `billing_catalog_product_price_id` | `pri` | `product_price_id`, `scheduled_product_price_id` |
| `shipping_label_sequence` (weak, of the shipping domain) | ✅ `shipping_label_sequence_id` · ❌ `label_sequence_id` | `sls` | `shipping_label_sequence_id` |
| `account_settings` (1:1 extension of `account`) | ✅ `account_id`, `idRef('acc')` + FK to `account.account_id` · ❌ `account_id` with no FK to `account` | — the parent's, `acc` | `account_id` |
| `test_run` (no domain) | ✅ `test_run_id` | — natural key, the caller's | `test_run_id` |

### Strong aggregate or weak entity (`TAB-19`)

Defined only here; every other skill cites `TAB-19` and never restates it.

- **Strong aggregate:** `Product`, `Subscription`, `Invoice`, `Shipment`,
  `Notification`, `Warehouse`, `Order`, `Organization`, `User`, and `Store`, the root of
  its domain.
- **Weak entity:** it has no meaning alone. Its owner is an aggregate (`ProductPrice`) or
  the domain itself (`ShippingLabelSequence`). The context in its name is the owner,
  another aggregate or the domain.

**The test.** Ask, in order:

1. Does a person name it without naming its owner? "A price" always means "the price of
   something"; "an invoice" stands alone.
2. Does it end or cascade when its owner ends?
3. Is it read through its owner?

The first question decides; the other two confirm. A weak entity answers no, yes, yes. A
cascade alone does not make an entity weak.

| Entity | Strong or weak | Why |
| --- | --- | --- |
| `Product` | strong | Created, listed and archived by itself |
| `ProductPrice` | weak, of `Product` | Always a product's; ends with it |
| `Invoice` | strong | Opened, paid and voided by itself |
| `InvoiceLine` | weak, of `Invoice` | No meaning outside its invoice; read with it |
| `User` | strong | A person, with their own lifetime |
| `UserSocialIdentity` | weak, of `User` | One person's sign-in link; cascades with the user |
| `Store` | strong | The root of the store domain |
| `StoreLocation` | weak, of `Store` | A store's address book, read on the store |
| `Shipment` | strong | Has its own states and screens |
| `ShippingLabelSequence` | weak, of the shipping domain | A counter for shipping's labels; belongs to no shipment |

The weak entities of an online store, by context:

- **Notification:** `NotificationPreference`, `NotificationDelivery`,
  `NotificationPushDevice`.
- **Billing catalog:** `ProductPrice`, `ProductStock`, `ProductEntitlement`,
  `ProductVariant`, `ProductWorkspace`, `PriceProvider`.
- **Billing:** `SubscriptionEntitlementUsage`, `InvoiceLine`.
- **Store:** `StoreLocation`, `StoreReview`, `StoreJoinRequest`,
  `StoreMember`.
- **Customer:** `CustomerAddress`, `CustomerProfile`.
- **Order:** `OrderCancellationPolicy`, `OrderItem`, `OrderStatusChange`.
- **Shipping:** `ShippingLabelSequence`, `ShipmentItem`, `WarehouseShelf`.
- **Others:** `ProductFollow`, `TermVersion`, `TermAcceptance`,
  `TicketMessage`, `UserSocialIdentity`.

**One name, everywhere.** Never shorten a weak entity's name: a bare `Preference`,
`Price` or `LabelSequence` collides with another domain's word.

| Where | `ShippingLabelSequence` | Owned by |
| --- | --- | --- |
| Table, key and foreign keys | `shipping_label_sequence`, the key `shipping_label_sequence_id`, every foreign key `shipping_label_sequence_id` | `TAB-2` |
| Entity folder, class, schema, types, mock, constants | `entities/shipping-label-sequence/`, `ShippingLabelSequence`, `shippingLabelSequenceSchema`, `mockShippingLabelSequence`, `SHIPPING_LABEL_SEQUENCE_…` | `turystack-backend-pattern` › `PRJ-4` |
| Closed sets and sub-schemas | `shippingLabelSequence<Name>Schema` / `ShippingLabelSequence<Name>` | `turystack-backend-pattern` › `SCH-5` |
| Controller folder | `controllers/console/shipping/shipping-label-sequence/` | `turystack-backend-pattern` › `CTL-10` |
| Route resource | `shipping-label-sequences/{shipping_label_sequence_id}` | `turystack-backend-pattern` › `CTL-7` |
| `operationId` and exports | `getShippingLabelSequence`, `shippingLabelSequenceConsoleRoutes` | `turystack-backend-pattern` › `CTL-15` |
| Event | `shipping.shipping_label_sequence_prefix_changed` | `turystack-backend-pattern` › `EVT-1` |

The worked example, file by file, is `turystack-backend-pattern` ›
`01-project-structure.md` › *A weak entity, end to end*.

**The table and its key.**

- The table is the domain prefix + the whole name, a repeated word written once:
  `shipping_label_sequence`, not `shipping_shipping_label_sequence`;
  `notification_preference`; `iam_user_social_identity`; `billing_catalog_product_price`.
- The key is `shipping_label_sequence_id`, `product_price_id`, `user_social_identity_id`,
  not `label_sequence_id`, `price_id`, `social_identity_id`. A foreign key and the path id
  repeat it (`scheduled_product_price_id`, `/product-prices/{product_price_id}`).
- A 1:1 extension shares its parent's key instead (`TAB-2`).
- Rename a table with an older name (`billing_catalog_price`, `price_id`). In development,
  use one migration of renames; with rows in production, the four-step rename (`EVO-2`).
  Renaming code never migrates data.
- `gate:model-key-naming` finds weak tables by comparing the folder under `entities/` with
  the table's short name in each domain's `database.tables.ts`, and names the expected PK
  and FK. `gate:contract-entity-name` does the same for the path id.

One name does not follow it:

- **The permission key.** It stays as the permission catalogue documents it
  (`console:shipping_label.update_prefix`), because a role already granted it
  (`IAM-5`). Renaming the entity never renames it.

### Column order

Every model table, Zod schema and entity lists fields in one order
(`turystack-backend-pattern` › `ENT-5`, `turystack-backend-pattern` › `SCH-8`):

```text
PK → FKs → important → less important → booleans → status → instants + audit
```

The last group is every `*_at`, the domain's own first (`expires_at`), then the
base columns.

### Base columns

A model table lists all of its columns, base ones included. The one exception is
`is_test` (`TAB-17`): no table lists it and no JSON example shows it. A table that
gives a base column a different meaning says so in its own row.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `created_at` | timestamptz | no | Insert instant |
| `updated_at` | timestamptz | no | Last write instant |
| `deleted_at` | timestamptz | yes | Null means live (`ARC-DAT-4`) |
| `created_by` | text | yes | Principal who inserted; null means seed or job |
| `updated_by` | text | yes | Principal of the last write; null means seed or job |
| `deleted_by` | text | yes | Principal who withdrew it; null while live |
| `is_test` | boolean | no | A row a test wrote (`TAB-17`); every table, never listed |

A table that leaves some out says which and why in one line under it:

```text
Lifecycle: No `deleted_*` — revoking deletes the row.
```

## Relationships

| ID | Law (one line) | Class | Gate |
| --- | --- | --- | --- |
| REL-1 | Write the cardinality in words in the model before writing the migration. The foreign key follows from it. | constitutional | `manual` |
| REL-2 | One-to-many puts the FK on the many side. An array, CSV string or JSON list of ids is not a relationship. | constitutional | `manual` |
| REL-3 | Many-to-many is a table with its own primary key (`TAB-2`), timestamps and a unique on the pair. Name it for what it is (`membership`), never `a_b`. | constitutional | `manual` |
| REL-4 | An optional relationship is a nullable FK whose null has a stated meaning (`TAB-7`), never a second table for absence. | constitutional | `manual` |
| REL-5 | One parent owns a row's lifetime, and the model names it. Deleting the owner reaches the row; deleting a non-owner never silently takes it. | constitutional | `manual` |
| REL-6 | No polymorphic FK. Two kinds of parent are two nullable FKs plus a check that exactly one is set. | constitutional | `manual` |
| REL-7 | An FK crosses domain packages only in the direction they already depend (`ARC-LAY-1`, `ARC-LAY-4`). Otherwise hold the id unconstrained. A read joins the other domain's table for what it shows, filters or orders by (`turystack-backend-pattern` › `05-repositories.md`); a write to it is the other domain's operation. | constitutional | `manual` |

**How it applies**

- `REL-6`: a lone `target_id` holding `inv_…` is still a polymorphic key; the database does
  not enforce the prefix.
- `REL-6`: a value that must point at rows of any table (the audit trail's `subject`, a
  storage key's owning row) holds the prefixed id unconstrained, as a written exception.
- `REL-5`: cascade follows ownership only. `workspace` cascades from `organization`;
  `membership.role_id` restricts, so deleting a role never silently removes access. A model
  that restricts everywhere says so as a written exception.
- `REL-5`: erasing a person follows `ARC-DAT-3`, not a cascade from `user`.

## Scoping

| ID | Law (one line) | Class | Gate |
| --- | --- | --- | --- |
| SCP-1 | Every product row belongs to one organization, and the model states the path. No path means a platform-wide catalogue or a modelling error; the model says which. | constitutional | `manual` |
| SCP-2 | A row read by scope carries `organization_id` itself, even when a parent already has it. Never scope through joins. | constitutional | `manual` |
| SCP-3 | The scope value comes from the authenticated context (`ARC-SEC-1`), never from a client field. | constitutional | `manual` |
| SCP-4 | A workspace-scoped row carries both `organization_id` (the tenant) and `workspace_id` (the narrowing). | constitutional | `manual` |
| SCP-5 | Every uniqueness includes its scope: `unique(organization_id, slug)`. A global natural key is a written exception. | constitutional | `manual` |
| SCP-6 | A scoped read always requires its scope, filled from the authenticated context. The scope is the declared reader when more than one audience reads the table, and `organization_id` when one does. | constitutional | `manual` |
| SCP-7 | A read by id answers another organization's row as not found: 404, never 403. | constitutional | `manual` |

**How it applies**

- `SCP-6`, with readers: every call requires a reader the table declares
  (`turystack-backend-pattern` › `REP-13`). One operation serves every audience; the
  operator's reader reads across organizations.
- `SCP-6`, one audience: the read requires `organization_id` in its input. A read across
  organizations is a separate operation whose name says so, never an optional scope in one
  method serving two surfaces.
- `SCP-7`, with readers: the read carries the reader, so the row never comes back and the
  entity checks nothing (`turystack-backend-pattern` › `ENT-11`).
- `SCP-7`, without readers: the read fetches the row and the entity's guard refuses another
  organization's (`turystack-backend-pattern` › `ENT-1`).

Two kinds of table have no owning organization, and the model says which: a
**catalogue owned by the code** (`permission`) and **rows owned by a person**
(`user` and what hangs off it: `otp`, `session`, the inbox).

Platform records carry the platform organization. Anything else is unfinished
modelling.

```ts
// scoped read — the scope required, compared as an equality that refuses undefined
ListOrdersUseCase.execute(input: { organization_id: string; query: ListOrdersQuery })
this.orderRepository.findPage({ where: { organization_id: input.organization_id }, ... })

// client surface — forced from the profile, never from the request
this.listOrdersUseCase.execute({ organization_id: profile.organization_id, query: request.query })

// internal surface — its own operation; the choice to read every tenant is in its name
ListOrdersAcrossOrganizationsUseCase.execute(input: { query: ListOrdersQuery })

// by id — fetch, then let the entity refuse
const order = await this.orderRepository.findByIdOrThrow(input.order_id, notFound)
order.checkIfBelongsToOrganization(input.organization_id)

// a table several audiences read — the reader is the scope, declared once with the table
export const invoiceReaders = defineReaders(tables.billing_invoice, {
  operator: () => undefined,
  system: () => undefined,
  team: (fields, reader, { eq }) => eq(fields.seller_organization_id, reader.organization_id as PrefixedId<'org'>),
  person: (fields, reader, { eq }) => eq(fields.buyer_user_id, reader.user_id as PrefixedId<'usr'>),
})
this.listInvoicesUseCase.execute({ query: request.query }, { reader: readerFromContext(this.contextService.get(), 'team') })
this.invoiceRepository.findByIdOrThrow(input.invoice_id, notFound, { reader: options.reader })
```

A table with readers still carries its scope column (`SCP-2`). The model states
which column scopes the row and, for a row a person owns, which column names the
person.

A missing scope never widens the read. The required field fails to compile, and the
repository throws on an `undefined` equality. On a table with readers, it refuses a
call without a reader or with a kind the table does not declare.

## Evolution

| ID | Law (one line) | Class | Gate |
| --- | --- | --- | --- |
| EVO-1 | Change is additive first: add nullable, write both, backfill, constrain. A `NOT NULL` column without default on a populated table is refused. | constitutional | `manual` |
| EVO-2 | A rename is add, copy, switch readers, drop, in four deploys. The old name stays until you verify that nothing reads it. | constitutional | `manual` |
| EVO-3 | A choice a customer can flip is a policy, not a shape. Model the general case and constrain it with a rule; never a schema per plan or customer. | constitutional | `manual` |
| EVO-4 | Dropping a column or table updates the erasure path (`ARC-DAT-3`) in the same change. | constitutional | `manual` |
| EVO-5 | A catalogue seeded from code (`permission`) is owned by the code: idempotent seed, drift fails a gate, no hand edits. | constitutional | `manual` |

Example of `EVO-3`: single-workspace and multi-workspace accounts share one schema.
`workspace` always exists, and a rule refuses the second on the single plan.
Upgrading is a setting, not a migration.

```text
1. add          workspace.archived_at NULL     nothing reads it yet
2. write both   writers set it; readers keep the old signal
3. backfill     restartable; ends with a count proving 0 rows left
4. constrain    readers switch; the old signal goes in a later deploy
```

Steps 1 and 4 never share a deploy. A rollback can land between them, so both
shapes must work there.

## Never do

```text
❌ deleted BOOLEAN                    ✅ deleted_at NULL = live              TAB-3
❌ email PRIMARY KEY                  ✅ user_id PK + unique(email)          TAB-2
❌ id UUID PRIMARY KEY                ✅ user_id TEXT PRIMARY KEY (usr_…)   TAB-2
❌ user_id UUID DEFAULT uuidv7()      ✅ user_id schema.id('usr')           TAB-20
❌ randomUUID() / generateId on write ✅ the repository generates the key   TAB-20
❌ organization_id schema.text()      ✅ schema.idRef('org').notNull()      TAB-20
❌ two tables with prefix inv         ✅ one prefix per table, in the model TAB-20
❌ table user / invoice               ✅ iam_user / billing_invoice          TAB-2
❌ iam_user.iam_user_uuid             ✅ iam_user.user_id                    TAB-2
❌ membership.iam_user_id             ✅ membership.user_id → iam_user       TAB-2
❌ CREATE TYPE … AS ENUM              ✅ status TEXT + z.enum([...])        TAB-4
❌ z.enum(['a', 'b']) in the domain   ✅ STATUSES in schema/<domain>.enums.ts TAB-4
❌ is_test declared on a table        ✅ the schema builder adds it          TAB-17
❌ is_test only on organization       ✅ is_test on every row a test wrote   TAB-17
❌ membershipId in the schema         ✅ membership_id everywhere            TAB-5
❌ amount FLOAT                       ✅ amount INTEGER + currency           TAB-6
❌ expires_at DEFAULT '1970-01-01'    ✅ expires_at NULL = never expires     TAB-7
❌ otp.code                           ✅ otp.code_hash                       TAB-8
❌ created_by TEXT REFERENCES user    ✅ created_by TEXT NULL                TAB-9
❌ status 'ACTIVE'                    ✅ status 'active'                     TAB-10
❌ customer_id / owner                ✅ buyer_organization_id               TAB-11
❌ stripe_customer_id / provider_id   ✅ provider + provider_customer_id     TAB-12
❌ webhook_secret                     ✅ webhook_secret_name                 TAB-13
❌ invoice.pdf_url (private)          ✅ invoice.document_storage_key        TAB-13
❌ store.logo_storage_key (public)    ✅ store.logo_url                      TAB-13
❌ idempotency_key / dedup_key        ✅ nestjs-idempotency, nestjs-events   TAB-14
❌ tax_id                             ✅ tax_number                          TAB-15
❌ kind: z.enum([...]) unnamed        ✅ .meta({ …, id: 'RoleKind' })         TAB-16
❌ workspace.member_ids TEXT[]        ✅ membership table                    REL-2
❌ attachment(owner_type, owner_id)   ✅ order_id? + invoice_id? + CHECK     REL-6
❌ CASCADE on membership.role_id      ✅ RESTRICT                            REL-5
❌ unique(slug)                       ✅ unique(organization_id, slug)       SCP-5
❌ ListOrders({ organization_id? })   ✅ ListOrders + ListOrdersAcross…      SCP-6
❌ ADD COLUMN kind TEXT NOT NULL      ✅ NULL → backfill → SET NOT NULL      EVO-1
❌ if (plan === 'starter') no table   ✅ one schema + a rule                 EVO-3
```

## How a model file is written

Every `1x-model-*.md` opens with a **Rules defined here** line, then the same six
sections:

1. **What it is for** — the product question, one paragraph.
2. **The model** — an ASCII sketch with cardinalities. A null's meaning stays in its
   column's row (`TAB-7`), never repeated here.
3. **The tables** — one `` ### `table` `` per table, named by its entity (`user`,
   `invoice`). The migration adds the domain prefix (`TAB-2`). The parts are listed
   below.
4. **Variants** — what leaves, enters or changes when the project has no workspaces,
   no organizations, or makes another choice. The tables show the fullest form; a
   variant says only the difference, and lists every column of a table only it has.
5. **Invariants** — `<MODEL>-n`, only what no generic rule above can say.
6. **Across domains** — what it offers, publishes or consumes.

Each table has, in order:

- A purpose line.
- The `Column | Type | Null | Meaning` table, with every column in column order. The
  key is typed `text` and its meaning opens with the prefix
  (`` Prefixed id `usr_…` ``, `TAB-20`). A foreign key is typed `text → table`.
- A `Lifecycle:` line when base columns are absent.
- The unique/index bullets.
- A *Search index* block when the table is searched.
- A JSON example row with every column, one key per line.

### Search index

A table that a screen searches by free text declares its index after the unique/index
bullets, in the shape `defineIndex` takes. A list over columns is not a search and
declares nothing here (`turystack-backend-pattern` › `SRC-5`).

```text
Search index: product — tenant organization_id · key product_id · language pt-br
```

| Field | Type | Boost | Why |
| --- | --- | --- | --- |
| `name` | `text` | 3 | What the customer types first |
| `description` | `text` | 1 | Matches, ranked below the name |
| `brand` | `keyword` | — | Filter and facet |
| `price_cents` | `number` | — | Range filter and sort |
| `created_at` | `date` | — | Range filter and sort |

- **Tenant** — the table's scope column (`SCP-1`), never a field of the index. The
  query takes it from the token (`turystack-backend-pattern` › `SRC-1`).
- **Fields** — columns of this table, spelled as the column (`TAB-5`). `text` is
  searched and carries a boost. `keyword`, `number`, `date` and `boolean` filter and
  sort. Only `keyword` facets.
- **Language** — one per index. `pt-br` stems and drops stopwords; `simple` only folds
  case and accents.
- **Key** — the table's primary key (`TAB-2`) unless written.
- **Reserved names** — `search_document`, `search_text`, `search_index` and
  `search_key` never name a column.

A new model takes the next number and its own three-letter namespace. One id never
means two laws: `ADT` is not `AUD`, because `AUD` already names rules elsewhere.
