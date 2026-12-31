# Model · Data Transfer

**Rules defined here:** `DTR-1` … `DTR-8`.

## What it is for

Bulk export and import. A worker builds an export's file. An import is a file the person
uploads, each row applied or refused with reasons. Both are jobs with their own page, and
both record every row. This domain knows no resource.

## The model

```text
organization ──< data_transfer_job ──< data_transfer_record     one per row read (import)
  workspace? ─┘    user ── the requester, who owns it             or exported (export),
                   direction: export · import                     succeeded or failed
                   source_storage_key? / result_storage_key? ─> object (backend: 17-storage.md)

resource catalogue (code, DTR-2) ── DataTransferResourcePort (read rows in order, create a batch)
```

- A job has one organization, at most one workspace, one person.
- A job has one record per row its worker read (import) or exported (export), none before
  the worker reaches it.

The resource catalogue, one entry per resource:

| Entry declares | Meaning |
| --- | --- |
| columns | Column keys a transfer may carry, in order |
| row schema · filter schema | What a row and `filters` must match; the worker validates each row |
| formats | The subset of `csv` · `json` · `jsonl` it offers |
| permissions | `<audience>:<resource>.export` and `<audience>:<resource>.import` |
| max file size | `max_file_size` in bytes, the ceiling of its storage contexts |
| person key | Column naming a person, plus personal columns (`DTR-8`) |
| port | `DataTransferResourcePort`: scoped read in a stable order from a row number, idempotent create of a batch |

`@turystack/nestjs-file-transfer` exports the contract's Zod schemas, spelled as
here: format, job status, record status, `failure_code`, row error, cell. react-ui
reads them through the generated SDK and never declares its own.

## The tables

### `data_transfer_job`

One export or import, start to outcome. Owned by the requester (`DTR-1`).

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `data_transfer_job_id` | text | no | Prefixed id `dtj_…`; the job page's address, same field in react-ui |
| `organization_id` | text → `organization` | no | Session's organization at start, frozen. `ON DELETE RESTRICT` |
| `workspace_id` | text → `workspace` | yes | Session's workspace, frozen; null = whole organization. RESTRICT |
| `user_id` | text → `user` | no | Requester and owner. `ON DELETE RESTRICT` |
| `audience` | text | no | `console` · `backoffice`: where it started, is read and notifies |
| `direction` | text | no | `export` · `import` |
| `resource` | text | no | Catalogue entry being moved (`DTR-2`) |
| `format` | text | no | `csv` · `json` · `jsonl`, among the resource's |
| `columns` | jsonb | no | Ordered column keys carried; an export keeps at least one |
| `mapping` | jsonb | yes | Import: `{ column: file header }` for every key of `columns`. Null: export |
| `filters` | jsonb | yes | Export's filter values, `{}` when none. Null: import |
| `file_name` | text | yes | Export: composed download name. Import: picked file. Null: unreported |
| `source_storage_key` | text | yes | Import's file, committed from the upload at submit. Null: export |
| `result_storage_key` | text | yes | Export's completed file. Null: import, or export not succeeded |
| `result_upload` | jsonb | yes | Export's multipart upload, the lib's `UploadState`. Null: import, or none opened |
| `resume_from` | integer | yes | Import: next row number to read. Null: no continuation pending |
| `resume_offset` | bigint | yes | Import, `csv`/`jsonl`: byte offset of `resume_from`. Null: none pending, or `json` |
| `requeue_count` | integer | no | Sweep requests in a row with no move between (`DTR-4`); starts at `0` |
| `row_count` | integer | yes | Import: rows read. Export: rows written. Null until `succeeded` |
| `failure_code` | text | yes | `file_too_large` · `processing_error`; null unless `failed` |
| `status` | text | no | `queued` · `running` · `succeeded` · `failed` (`DTR-6`) |
| `started_at` | timestamptz | yes | Worker pick-up; null while `queued` |
| `finished_at` | timestamptz | yes | Reached `succeeded` or `failed`; null before |
| `created_at` | timestamptz | no | The request |
| `updated_at` | timestamptz | no | Last write instant, and the job's version (below) |

Lifecycle: No audit trio, no `deleted_*` — owner is `user_id`; kept forever.

- `result_upload` is `UploadState` unchanged: `key`, `upload_id`, `parts`
  (`[{ part_number, etag }]`), `size_bytes`, `rows_written`, `last_row_number`,
  `completed`, `stalls`. Only the worker reads it.
- `result_upload` stays after the outcome. The download reads `result_storage_key`, set from
  its `key` when the upload completes.
- `updated_at` is written when the worker starts, stops for a continuation or closes the job,
  never per batch.
- An invocation writes its next position, or the outcome, only where `updated_at` is still the
  value it found. Otherwise it stops.
- An invocation runs 15 minutes at most. A job unwritten for longer has none alive (`DTR-4`).

- **Check** `(direction = 'export') = (filters is not null)`
- **Check** `(direction = 'import') = (mapping is not null)`
- **Check** `(direction = 'import') = (source_storage_key is not null)`
- **Check** `direction = 'export' or (result_storage_key is null and result_upload is null)`
- **Check** `direction = 'import' or (resume_from is null and resume_offset is null)`
- **Check** `resume_offset is null or resume_from is not null`
- **Check** `status = 'running' or resume_from is null`
- **Check** `requeue_count >= 0`
- **Check** `(status = 'failed') = (failure_code is not null)`
- **Check** `(status = 'succeeded') = (row_count is not null)`
- **Check** `direction = 'import' or (status = 'succeeded') = (result_storage_key is not null)`
- **Index** `(user_id, audience, organization_id, data_transfer_job_id desc)`: the person's jobs
- **Index** `(status, updated_at) where status in ('queued', 'running')`: the recovery sweep (`DTR-4`)

```json
{
  "data_transfer_job_id": "dtj_00VU7aJBwXrMVFs9fV4Zx5AO",
  "organization_id": "org_00VU8w5mSTsGAdMahK97lDkq",
  "workspace_id": null,
  "user_id": "usr_00VU9FUh6FXH2Ih9vP2d4iLm",
  "audience": "console",
  "direction": "export",
  "resource": "contact",
  "format": "csv",
  "columns": [
    "name",
    "email",
    "company"
  ],
  "mapping": null,
  "filters": {
    "stage": [
      "qualified"
    ]
  },
  "file_name": "contacts-2026-09-26.csv",
  "source_storage_key": null,
  "result_storage_key": "organizations/org_00VU8w5mSTsGAdMahK97lDkq/data-transfer-result/dtj_00VU7aJBwXrMVFs9fV4Zx5AO/7b1e…4d5e.csv",
  "result_upload": {
    "key": "organizations/org_00VU8w5mSTsGAdMahK97lDkq/data-transfer-result/dtj_00VU7aJBwXrMVFs9fV4Zx5AO/7b1e…4d5e.csv",
    "upload_id": "VXBsb2FkSWQ…dGVzdA",
    "parts": [
      {
        "part_number": 1,
        "etag": "\"9b2cf535f27731c974343645a3985328\""
      }
    ],
    "size_bytes": 96412,
    "rows_written": 1284,
    "last_row_number": 1286,
    "completed": true,
    "stalls": 0
  },
  "resume_from": null,
  "resume_offset": null,
  "requeue_count": 0,
  "row_count": 1284,
  "failure_code": null,
  "status": "succeeded",
  "started_at": "2026-09-26T10:14:03.000Z",
  "finished_at": "2026-09-26T10:14:41.000Z",
  "created_at": "2026-09-26T10:14:02.000Z",
  "updated_at": "2026-09-26T10:14:41.000Z"
}
```

### `data_transfer_record`

One row an import read or an export wrote, and its outcome.

| Column | Type | Null | Meaning |
| --- | --- | --- | --- |
| `data_transfer_record_id` | text | no | Prefixed id `dtr_…` |
| `organization_id` | text → `organization` | no | The job's. `ON DELETE RESTRICT` |
| `workspace_id` | text → `workspace` | yes | The job's; null = whole organization. `ON DELETE RESTRICT` |
| `data_transfer_job_id` | text → `data_transfer_job` | no | Owner (`REL-5`). `ON DELETE RESTRICT`: a job is never deleted |
| `row_number` | integer | no | Import: file row from 1 under the header. Export: source row from 1, port's order |
| `row_values` | jsonb | no | Cells by column (text, number, boolean or null). Import: as read. Export: as written |
| `errors` | jsonb | no | `[{ column, code }]`, never a message; null column = whole row; `[]` unless `failed` |
| `status` | text | no | `succeeded` · `failed`; `pending` is the contract's row not recorded yet |
| `created_at` | timestamptz | no | The worker recorded the row |
| `updated_at` | timestamptz | no | Last write instant; a rerun upserts the same row |

Lifecycle: No audit trio, no `deleted_*` — written by its job's worker, kept with it.

A row is recorded once its batch is applied, so a stored record is final. A screen shows
`pending` for a row the worker has not reached.

- **Unique** `(data_transfer_job_id, row_number)`: the trail's upsert key and the Records list order
- **Check** `status in ('succeeded', 'failed')`
- **Check** `(status = 'failed') = (jsonb_array_length(errors) > 0)`
- **Index** `(data_transfer_job_id, status, row_number)`: Records filtered by status, per-status counts

```json
{
  "data_transfer_record_id": "dtr_00VUAYFyiZhuyTfRNo0R8NCR",
  "organization_id": "org_00VU8w5mSTsGAdMahK97lDkq",
  "workspace_id": null,
  "data_transfer_job_id": "dtj_00VUAV2BcnjdnrGOZ6ED5lhn",
  "row_number": 14,
  "row_values": {
    "name": "Rafael Silva",
    "email": "rafael@northwind.example",
    "company": "Northwind"
  },
  "errors": [
    {
      "column": "email",
      "code": "contact_email_taken"
    }
  ],
  "status": "failed",
  "created_at": "2026-09-25T11:05:12.000Z",
  "updated_at": "2026-09-25T11:05:12.000Z"
}
```

## Variants

| The project | What changes |
| --- | --- |
| No workspaces | `workspace_id` leaves both tables; a job always covers the whole organization |
| No organizations | `organization_id` and `workspace_id` leave both tables. `user_id` is the scope (`DTR-1`), and the index is `(user_id, audience, data_transfer_job_id desc)`. An operator exports every person's rows only through the backoffice, under its own permission |

## Invariants

| ID | Law (one line) | Class | Gate |
| --- | --- | --- | --- |
| DTR-1 | A job is its requester's: `user_id`, `organization_id` and `workspace_id` come from the session, frozen (`ARC-SEC-1`). Only they read it, its records and file, in its audience (`SCP-7`). Download re-checks the permission. | constitutional | `manual` |
| DTR-2 | `resource` is a closed catalogue in code (`TAB-4`), and writes are validated against it. Each resource's domain declares its entry and implements `DataTransferResourcePort` (`ARC-LAY-4`). | constitutional | `manual` |
| DTR-3 | Starting is idempotent on the client's key (`ARC-IDM-6`). `@turystack/nestjs-idempotency` remembers it per person, so a retry answers with the open job. The job has no column for it (`TAB-14`). | constitutional | `manual` |
| DTR-4 | An import request writes only the job. The worker records every row it reads and applies the `succeeded` ones through the resource's create. A recovery sweep requests every stalled job again, so a lost message loses nothing. | constitutional | `manual` |
| DTR-5 | An export runs outside the request (`ARC-DEL-3`). The worker reads through the port in a stable order under the frozen scope, records every row and uploads the file in parts. | constitutional | `manual` |
| DTR-6 | `status` only moves forward: `queued → running → succeeded \| failed`, or `queued → failed` when the recovery sweep gives up (`DTR-4`). A job succeeds when its worker reaches the end of the source, whatever each row's outcome. | constitutional | `manual` |
| DTR-7 | Facts publish after commit (`ARC-CON-5`), to this domain's worker, the inbox and the audit trail. None carries a URL or key (`NTF-12`). | constitutional | `manual` |
| DTR-8 | Jobs, records and objects are kept indefinitely (`ARC-DAT-1`). Erasure runs here before IAM's (`ARC-DAT-3`) and puts placeholders in the person's records. Files are never rewritten. | constitutional | `manual` |

**How it applies**

- `DTR-2`: an entry declares columns, schemas, formats, `max_file_size` and one permission per
  direction (`ARC-SEC-12`). `max_file_size` is the only limit, never a row count.
- `DTR-4`: the request saves `mapping` and the `source_storage_key` committed from the upload.
  The preview runs in the browser.
- `DTR-4`: rows refused by the parser, the schema or the create are recorded too. Each row is
  applied once per `<data_transfer_job_id>:<row_number>`, remembered by
  `@turystack/nestjs-idempotency`, not by a column of the resource (`TAB-14`).
- `DTR-4`: at its deadline the worker stops between batches, keeps `resume_from` and
  `resume_offset`, and requests a continuation.
- `DTR-4`: a schedule the infrastructure owns runs the sweep. It takes every `queued` or
  `running` job whose `updated_at` is older than any invocation can run, plus a margin.
- `DTR-4`: the sweep claims a job by moving `updated_at` only where it is still that old. It adds
  1 to `requeue_count` and publishes `import_requested` or `export_requested` again.
- `DTR-4`: every move by an invocation resets `requeue_count`. Past 3 in a row, the sweep closes
  the job `failed` with `processing_error`, aborts an export's `result_upload`, and publishes
  `import_failed` or `export_failed`.
- `DTR-5`: a row is recorded as written, or as `failed` and left out of the file.
- `DTR-5`: one write sets `result_storage_key`, `row_count` and `succeeded`. At its deadline the
  worker keeps `result_upload` and requests a continuation.
- `DTR-5`: past `max_file_size` the job ends `failed` with `file_too_large`; with attempts
  exhausted, `processing_error`. A failed upload is aborted, never lost.
- `DTR-6`: continuations stay `running`. Records upsert on `(data_transfer_job_id, row_number)`.
  Per-status counts come from the records, never stored.
- `DTR-7`, worker: `import_requested`, `export_requested`, at start and per continuation, with ids
  only.
- `DTR-7`, inbox (`NTF-13`): `export_ready`, `export_failed`, `import_finished`, `import_failed`.
- `DTR-7`, audit (`ADT-3`): `export_started`, `import_started`, `export_downloaded`. The last comes
  from this domain's own download route, before the URL returns (`turystack-backend-pattern` ›
  `STG-7`).
- `DTR-8`: records naming the person by the resource's person key get placeholder personal values.
  Unchanged files are an `ARC-DAT-5` exception awaiting owner signature.

## Across domains

- **Declares** `DataTransferResourcePort`; each resource's domain implements it.
- **Offers** erasing a person's values from records (`DTR-8`, `IAM-21`).
- **Reads** IAM only for Identities, by a join (`IAM-18`).
- **Keeps files** in `DATA_TRANSFER_SOURCE_<RESOURCE>` and `DATA_TRANSFER_RESULT_<RESOURCE>`, one
  pair per resource, each with its permission and its `max_file_size` as ceiling
  (`turystack-backend-pattern` › `STG-2`).
- **Uploads:** the person sends the source; the worker sends the result by multipart, which storage
  only signs.
- **Runs on** `@turystack/nestjs-file-transfer`, which reads, validates and writes in stream and
  hands every row back as a record. The domain owns jobs, records, permissions and events.
- **Consumes** its own requests, one worker invocation per message (`DTR-7`).
- **Publishes** topics (`12-model-notification.md`) and audit actions (`15-model-audit-trail.md`),
  listed under `DTR-7`.
- Imported rows are audited by their resource (`contact_created`), requester as actor.
