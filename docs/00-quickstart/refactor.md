---
id: refactor
title: Refactor Workflow - Restructure Without Behaviour Change
version: 1.0.0
last_updated: 2026-12-05

pattern: workflow
complexity: fundamental
framework: full-stack
category: quickstart
applies_to: [api, app]

tags:
  - workflow
  - refactoring
  - restructure
  - cleanup
  - data-layer
  - folder-structure
  - plan

keywords:
  - refactor
  - refactoring
  - refactor api
  - refactor slice
  - restructure
  - reorganize
  - clean up
  - move files
  - data folder
  - repositories folder
  - gateways folder
  - mappers folder
  - misplaced file
  - architecture audit
  - PLAN.md

deprecated: false
experimental: false
production_ready: true
---

# Refactor Workflow

> **A refactor changes where code lives and how it is shaped, never what it does.** Audit the slice against the canonical layout, write the move table into PLAN.md, move one slice at a time, and prove nothing changed with `check`, `typecheck` and tests. Any behaviour, schema or API-contract change discovered on the way is a separate task, not part of the refactor.

---

## 🛑 STEP 0: RUN CLEANSLICE MCP SEARCH FIRST (MANDATORY)

```
╔═════════════════════════════════════════════════════════════════╗
║                                                                 ║
║   BEFORE TOUCHING ANY FILE, SEARCH THE CLEANSLICE MCP:           ║
║                                                                 ║
║   search(query: "refactor")                                     ║
║   search(query: "slice structure")                              ║
║   search(query: "repository pattern")                           ║
║   search(query: "gateway pattern")                              ║
║   search(query: "nestjs standards")                             ║
║   search(query: "boundary check")                               ║
║                                                                 ║
║   READ THE RETURNED DOCS. Neighbouring code is NOT the rule —   ║
║   the slice you are refactoring is probably wrong, that is why  ║
║   you were asked to refactor it.                                ║
║                                                                 ║
╚═════════════════════════════════════════════════════════════════╝
```

---

## What a Refactor Is — and Is Not

| In scope (refactor) | Out of scope (separate task) |
|---------------------|------------------------------|
| Moving files to the canonical folder | Changing a Prisma model or a migration |
| Renaming a class/file to the standard name | Changing a route, `operationId`, DTO field or response shape |
| Splitting a God-gateway into gateway + repository + mapper | Adding or removing an endpoint |
| Moving a business rule from controller/gateway/mapper into the service | Changing what the rule does |
| Replacing `interface IXGateway` with `abstract class IXGateway` | Changing the gateway's method set |
| Deleting a `UserRepository` that only wraps Prisma | Switching `uuid()` ids to `formatId` (needs a migration plan, see [Identifier Standards](../02-standards/id-standards.md)) |
| Fixing import direction (`domain -> data`, `controller -> data`) | Replacing one provider SDK with another |

When the audit reveals something from the right column, write it into PLAN.md under **Found, not done** and continue. Do not fold it into the refactor commit.

---

## Canonical Backend Slice Layout

This is the target. Every file in the slice must map onto exactly one line of this tree.

```
api/src/slices/{group}/{slice}/
├── {slice}.prisma                    # Prisma model, slice root (if the slice owns a table)
├── {slice}.module.ts                 # { provide: I{Slice}Gateway, useClass: {Slice}Gateway }
├── {slice}.controller.ts             # HTTP only; injects the service or the abstract gateway
├── index.ts                          # Public contract of the slice (what other slices may import)
├── domain/
│   ├── index.ts                      # Barrel
│   ├── {slice}.types.ts              # I{Slice}Data, ICreate{Slice}Data, {Name}Types enums, ID prefix
│   ├── {slice}.gateway.ts            # abstract class I{Slice}Gateway — the DI token
│   ├── {slice}.service.ts            # Business rules (omit for pure pass-through CRUD)
│   └── {slice}.errors.ts             # Domain errors extending BaseError
├── data/
│   ├── {slice}.gateway.ts            # extends I{Slice}Gateway; Prisma and/or repositories + mapper
│   ├── {slice}.mapper.ts             # sync toData / toCreate / toUpdate; no I/O, no rules
│   ├── {slice}.gateway.spec.ts       # Specs sit next to the file, or under data/tests/
│   └── repositories/                 # ONLY self-contained adapters; never a Prisma wrapper
│       └── {name}/                   # One folder per repository
│           ├── {name}.repository.ts  # {Name}Repository, @Injectable, imports SDK only
│           ├── {name}.types.ts       # I{Name}Response etc. — the repository's OWN types
│           └── {name}.loader.ts      # Optional private helpers of this repository
└── dtos/
    ├── index.ts
    ├── {slice}.dto.ts                # Response DTO
    ├── create{Slice}.dto.ts          # camelCase file names
    ├── update{Slice}.dto.ts
    └── filter{Slice}.dto.ts
```

### The `data/` folder, precisely

`data/` is **flat for the slice's own gateway and mapper** and has **one subfolder**: `repositories/`. Inside `repositories/` every repository gets **its own folder** holding the repository class, its types file and any private helpers.

```
data/
├── mail.gateway.ts                   # the slice's gateway (flat)
├── mail.mapper.ts                    # the slice's mapper (flat)
└── repositories/
    └── smtp/
        ├── smtp.repository.ts        # wraps nodemailer; imports nothing from ../../domain
        └── smtp.types.ts             # ISmtpSendResult, ISmtpConfig — its own types
```

| You find | It means | Do |
|----------|----------|----|
| `data/gateways/`, `data/mappers/` | Legacy layout | Move files up: `data/{slice}.gateway.ts`, `data/{slice}.mapper.ts`; delete the folders and their barrels |
| Two or more `*.gateway.ts` in one `data/` | Two slices glued together, or a registry | Split into two slices, or keep one gateway over `repositories/*` ([Gateway Over a Registry](../03-patterns/gateway.md)) |
| `data/{slice}.repository.ts` that calls Prisma | A second repository over Prisma | Merge its queries into `data/{slice}.gateway.ts`, delete the file. Prisma IS the repository |
| `data/repositories/stripe.repository.ts` (flat file) | Repository without its folder | `data/repositories/stripe/stripe.repository.ts` + `stripe.types.ts` |
| `data/driver/x.repository.ts`, `data/clients/`, `data/adapters/` | Repository hidden under another name | Move to `data/repositories/x/`; the class is `XRepository` |
| Repository returns SDK types or `any` and the gateway passes them on | Types leak into domain | Add `{name}.types.ts`; the mapper converts them to `I{Slice}Data` |
| Repository imports `../domain/*` or `../{slice}.mapper` | The repository became a second gateway | Move the domain-facing code into the gateway; the repository keeps only SDK calls and its own types |
| Repository reads `ConfigService`, feature flags, tenant context | Application knowledge inside a black box | Pass values in from the gateway; the repository takes plain arguments (`process.env` for its own credentials is fine) |
| `data/index.ts` re-exporting the concrete gateway | Invites `controller -> data` imports | Export the mapper only if another slice composes it; otherwise delete the barrel |

---

## Phase 1: Audit

**Inventory before moving anything.** For every file in the slice, write one line: path → what it actually is → canonical path. Run the automated check first; it finds the import-direction violations for free.

```bash
cd api
bun run check          # cleanslice-check.cjs: group direction, cycles, data/ imported from controller or domain
bun run typecheck      # the baseline must be green before you start
bun run test
```

Then audit by hand what the check cannot see ([Boundary Check -> What It Does NOT Catch](../02-standards/boundary-check.md)):

### Audit Checklist

**Slice shape**
- [ ] Slice folder is SINGULAR (`user/`, not `users/`); routes are plural (`/users`)
- [ ] One `{slice}.module.ts`, one `{slice}.controller.ts` at the root; `index.ts` exports the public contract only
- [ ] No `features/`, `services/`, `repositories/` at the slice root

**Controller**
- [ ] Injects `{Slice}Service`, or the abstract `I{Slice}Gateway` for pure pass-through CRUD
- [ ] Imports nothing from `data/`; never injects `PrismaService`
- [ ] No `if`/`try`/business rule inside a handler; every route has `operationId`

**Domain**
- [ ] `I{Slice}Gateway` is an `abstract class` (a DI token), not an `interface`
- [ ] Service depends on the abstract gateway, never on `data/`, Prisma or an SDK
- [ ] No `{Provider}Service` (`StripeService`, `AiService`) — those are gateway + repository
- [ ] Domain types are plain TypeScript: no Prisma types, no DTO classes, no `@nestjs` imports besides `Injectable`/`Inject`
- [ ] Domain errors extend `BaseError`; no `HttpException` in domain

**Data**
- [ ] Exactly the layout in [The `data/` folder, precisely](#the-data-folder-precisely)
- [ ] Gateway: Prisma queries and repository calls, raw errors converted to domain errors, ids minted with `formatId(prefix)` inside `withIdRetry`
- [ ] Mapper: synchronous, no I/O, no rules; `toData` / `toCreate` / `toUpdate`
- [ ] Each repository: own folder, own `.types.ts`, imports only its SDK and `@nestjs/common`
- [ ] No `{slice}.repository.ts` over Prisma anywhere

**DTOs**
- [ ] camelCase file names (`createUser.dto.ts`, not `create-user.dto.ts`)
- [ ] DTOs implement domain interfaces (`CreateUserDto implements ICreateUserData`); the domain never imports DTOs

**Wiring**
- [ ] `{ provide: I{Slice}Gateway, useClass: {Slice}Gateway }`; repositories and mapper listed as plain providers
- [ ] Module exports the service (and the abstract gateway if a neighbour needs it), never the concrete gateway or a repository
- [ ] File headers (`// @scope`, `// @slice`, `// @layer`, `// @type`) match the new location

### Audit Output

```markdown
## Audit: api/src/slices/billing/payment

| File | Is actually | Canonical location | Action |
|------|-------------|--------------------|--------|
| data/gateways/payment.gateway.ts | slice gateway | data/payment.gateway.ts | move |
| data/mappers/payment.mapper.ts | slice mapper | data/payment.mapper.ts | move |
| data/repositories/paypal.repository.ts | PayPal SDK wrapper | data/repositories/paypal/paypal.repository.ts | move + add paypal.types.ts |
| data/payment.repository.ts | Prisma wrapper | — | merge into data/payment.gateway.ts, delete |
| domain/paypal.service.ts | provider adapter | — | split: calls → paypal repository, mapping → mapper, rules → payment.service.ts |
| payment.controller.ts | injects PaymentGateway from data/ | — | inject PaymentService |

Check baseline: `bun run check` 2 violations (no-data-layer-in-controller ×1, no-circular ×1); typecheck green; 14 tests green.
```

---

## Phase 2: Plan

Write **PLAN.md** before the first `git mv`. It is the reviewable artefact; an approved refactor task already authorizes the moves, so do not stop for approval between phases unless the plan changes scope ([Workflow](./phases.md)).

```markdown
# PLAN.md — refactor(api/payment)

## Goal
Bring `billing/payment` to the canonical slice layout. No behaviour change.

## Move table
| From | To |
|------|----|
| data/gateways/payment.gateway.ts | data/payment.gateway.ts |
| data/mappers/payment.mapper.ts | data/payment.mapper.ts |
| data/repositories/paypal.repository.ts | data/repositories/paypal/paypal.repository.ts |

## New files
- data/repositories/paypal/paypal.types.ts — IPayPalOrderResponse, IPayPalCaptureResponse (moved out of the repository file)

## Deleted
- data/payment.repository.ts (Prisma wrapper; 4 queries moved into the gateway)
- data/gateways/index.ts, data/mappers/index.ts

## Code moves (same logic, new home)
- `paypal.service.ts#createOrder` → PayPalRepository.createOrder (SDK call) + PaymentMapper.toOrder (shape) + PaymentService.startPayment (the rule: amount > 0, currency allowed)
- controller `if (!dto.amount)` → already covered by `@IsPositive()` on the DTO; delete

## Import rewrites
- `#billing/payment/data/gateways` → `#billing/payment/data` (3 files)
- module providers: + PayPalRepository, PaymentMapper; `provide: IPaymentGateway`

## Order
1. setup/* slices first (lowest group), then billing/payment — one commit per slice.

## Verification
bun run check · bun run typecheck · bun run test · bun run build · `git diff --stat` shows moves and deletions only, no `.prisma`, no `dtos/` changes.

## Found, not done
- `Payment.id` still `@default(uuid())` — needs the id migration (separate task)
- `PaymentController.refund` has no `operationId` — API contract, separate commit
```

**Rules for the plan**
- One slice per commit; lowest dependency group first (`setup` → `user` → …). A slice that nothing depends on yet can move at any time.
- Pure file moves and the code moves that go with them belong in the same commit; do not interleave with feature work.
- Public contracts (`index.ts` of the slice, `operationId`s, DTO fields) stay byte-for-byte unless the task says otherwise.

---

## Phase 3: Execute

Work mechanically, in this order, running `bun run typecheck` after each step:

1. **Moves** — `git mv` so history follows the file. Fix the `// @layer` / `// @type` header of every moved file.
2. **Repository folders** — create `data/repositories/{name}/`, move the class in, pull its types into `{name}.types.ts`. Strip every `../domain` and `../{slice}.mapper` import from the repository; whatever needed them moves to the gateway.
3. **Delete the Prisma repository** — paste its queries into the gateway methods that called it, keep the method bodies otherwise identical, delete the file.
4. **Interface → abstract class** — `export abstract class IXGateway { abstract …; }`; concrete gateway `extends IXGateway` with `super()`; module `provide: IXGateway`.
5. **Rules up, I/O down** — a business rule found in a controller, gateway or mapper moves to the service unchanged; an SDK/Prisma call found in a service moves to the gateway unchanged.
6. **Imports** — rewrite paths; remove barrels that only existed for the old folders; make sure no `controller -> data` or `domain -> data` edge remains.
7. **Module** — update providers/exports to the canonical wiring.
8. **Tests** — move specs with their subjects; update import paths only. A test that now fails is a signal that behaviour changed: stop, find the move that caused it, fix the move — do not "fix" the test.

Do **not**, while refactoring:
- Rename public methods, DTO fields or routes "while you are here"
- Add validation, logging, error handling or null checks that were not there
- Touch `*.prisma` or `prisma/migrations`
- Reformat files you did not move (keeps the diff reviewable)
- Delete a test because it no longer compiles — re-point it

---

## Phase 4: Verify & Report

```bash
cd api
bun run check          # 0 violations (was N)
bun run typecheck
bun run test
bun run build
git diff --stat        # moves/deletes in the slice only
git diff -- '*.prisma' 'prisma/' 'dtos/'   # must be empty for a pure refactor
```

For slices with Swagger: regenerate the SDK or diff the OpenAPI JSON — `operationId`s and schemas must be unchanged.

### Report Template

```markdown
## Refactor report: api/billing/payment

**Moved:** 3 files (see move table). **Deleted:** payment.repository.ts, 2 barrels. **New:** paypal.types.ts.
**Code moves:** PayPal SDK calls → PayPalRepository; order mapping → PaymentMapper.toOrder; amount/currency rule → PaymentService.startPayment.
**Checks:** check 2 → 0 violations · typecheck green · 14/14 tests · build green · OpenAPI unchanged.
**Not verified:** PayPal sandbox call not exercised (no credentials in CI).
**Found, not done:** uuid ids on Payment; missing operationId on refund.
```

Report **designed / tested / integration-verified** separately. A green `check` means the three boundary rules hold — it does not mean the slice is CleanSlice; the hand audit above is what covers the rest.

### Commit

```
refactor(api/payment): move slice to canonical data/ layout

Flat gateway and mapper in data/, PayPal adapter in data/repositories/paypal/
with its own types, Prisma wrapper merged into the gateway. No behaviour change.
```

Type is always `refactor`; scope is `api/{slice}` or `app/{slice}`. Never mix with `feat`/`fix` in one commit.

---

## Frontend Note

The same workflow applies to `app/slices/{slice}`: state in `stores/{slice}.ts` (not composables), `components/{name}/Provider.vue` as the entry, generated SDK under `data/repositories/api/` untouched. See [Nuxt.js Standards](../02-standards/nuxtjs-standards.md) and [Component Logic](../02-standards/component-logic.md) for what to extract and what to leave inline.

---

## Quick Reference

| Phase | Action | Output |
|-------|--------|--------|
| 0. Search | MCP docs for the patterns involved | — |
| 1. Audit | `check` + hand checklist, file-by-file table | Audit table + baseline numbers |
| 2. Plan | PLAN.md: move table, deletions, code moves, order, "found, not done" | Reviewable plan |
| 3. Execute | `git mv`, repository folders, delete Prisma wrappers, fix imports and module | One commit per slice |
| 4. Verify | `check` 0 · typecheck · test · build · diff limited to the slice | Report |

| Smell | One-line fix |
|-------|--------------|
| `data/gateways/`, `data/mappers/` | Flatten into `data/` |
| `data/repositories/x.repository.ts` | `data/repositories/x/x.repository.ts` + `x.types.ts` |
| `UserRepository` over Prisma | Merge into `UserGateway`, delete |
| Repository imports `domain/` | Move that code to the gateway |
| `StripeService` | `StripeRepository` + mapping in the gateway |
| `interface IUserGateway` | `abstract class IUserGateway` |
| Controller injects `PrismaService` or `data/*` | Inject the service / abstract gateway |
| Rule in gateway or mapper | Move to the service, unchanged |

---

## Related Documentation

- [Workflow](./phases.md) — authorization and the four stages
- [Bug Fix Workflow](./fix-bug.md) — when the task is a fix, not a restructure
- [Clean Architecture Layers](../03-patterns/layers.md) — what each layer may import
- [Gateway Pattern](../03-patterns/gateway.md) · [Repository Pattern](../03-patterns/repository.md) · [Mapper Pattern](../03-patterns/mapper.md) · [Service Pattern](../03-patterns/service.md)
- [NestJS Standards](../02-standards/nestjs-standards.md) · [Boundary Check](../02-standards/boundary-check.md)
- [Git Commit Standards](../02-standards/git-commit.md)
