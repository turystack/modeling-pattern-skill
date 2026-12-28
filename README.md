<div align="center">
  <a href="https://tury.dev"><img src="https://tury.dev/logo.svg" alt="Turystack" width="88" height="88" /></a>
  <h1>@turystack/modeling-pattern</h1>
  <p>An agent skill for data modelling: tables, relationships, tenancy and how a model changes once it has rows.</p>
  <p>
    <a href="https://www.npmjs.com/package/@turystack/modeling-pattern"><img src="https://img.shields.io/npm/v/@turystack/modeling-pattern" alt="npm version" /></a>
    <a href="https://github.com/turystack/modeling-pattern-skill/actions/workflows/validate.yml"><img src="https://github.com/turystack/modeling-pattern-skill/actions/workflows/validate.yml/badge.svg?branch=main" alt="Validate" /></a>
    <a href="https://github.com/turystack/modeling-pattern-skill/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license" /></a>
  </p>
  <p>
    <a href="https://tury.dev/libs/modeling-pattern">Documentation</a> ·
    <a href="https://www.npmjs.com/package/@turystack/modeling-pattern">npm</a> ·
    <a href="https://github.com/turystack/modeling-pattern-skill/issues">Issues</a>
  </p>
</div>

## What it solves

- **One set of rules** for tables, relationships, tenancy and evolution.
- **Five domain models:** IAM, billing, notification, data transfer and audit trail. Variants cover no workspaces, no organizations, another contact and organizations that sell.
- **Rule ids** (`TAB`, `REL`, `SCP`, `EVO`) that a schema and a review can cite.

## Installation

```bash
pnpm add -D @turystack/modeling-pattern
```

## Usage

The Turystack CLI copies the skill into the project, where the agent finds it:

```bash
npx @turystack/cli skills --skills modeling --claude --yes   # .claude/skills
npx @turystack/cli skills --skills modeling --codex --yes    # .codex/skills
```

It lands as `turystack-modeling-pattern`. Every install rewrites it, so never edit it in a project. `turystack create` installs it into `.claude/skills` by itself.

## Overview

| File | Owns |
| --- | --- |
| [`SKILL.md`](SKILL.md) | Where to start |
| [`01-pattern.md`](01-pattern.md) | `TAB` tables and naming, `REL` relationships, `SCP` tenancy, `EVO` evolution, and the model template |
| [`10-model-iam.md`](10-model-iam.md) | `IAM` — organization, workspace, user, membership, role, permission |
| [`11-model-billing.md`](11-model-billing.md) | `BIL` — catalogue, checkout, subscriptions, invoices, payments |
| [`12-model-notification.md`](12-model-notification.md) | `NTF` — inbox, topics, e-mail deliveries, preferences |
| [`14-model-data-transfer.md`](14-model-data-transfer.md) | `DTR` — export and import jobs, a record per row |
| [`15-model-audit-trail.md`](15-model-audit-trail.md) | `ADT` — append-only audit events, action catalogue |

Models are numbered from `10`. A new model takes the next number and its own `<NAME>` namespace.

## Documentation

Options, API reference and examples:

**https://tury.dev/libs/modeling-pattern**

## Development

```bash
npx @turystack/proof-mode-gates skill .
```

## License

[MIT](https://github.com/turystack/modeling-pattern-skill/blob/main/LICENSE) © Turystack
