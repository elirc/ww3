# Testing and debugging

## Two harnesses

| Harness | Files | Command |
|---|---|---|
| Vitest | Eight `*.test.ts` files next to the code (`src/app/api/workers/route.test.ts`, `src/lib/validation/workerSchemas.test.ts`, `src/repositories/prisma/workerRepository.test.ts`, and five `src/services/*Service.test.ts`) | `npm test` -> `vitest run` |
| `node:test` VM lab | `tests/runtime-country-rule-upsert.test.mjs` | `node --experimental-vm-modules --test tests/runtime-country-rule-upsert.test.mjs` |

The VM lab loads the TypeScript source with type annotations stripped, in a `vm` context, so it needs
no build and no Prisma client. Its database double is a plain object.

## What the four lab tests check

1. **Selector and create** (lines 10-14). Return value is passed through unchanged; `where` and
   `create` match exactly after JSON round-tripping (`plain`, line 8), which turns `Date` into ISO strings.
2. **Repeat write** (15-20). Same `where` as the first call; `update` equals
   `{ ruleValue: {amount:22}, effectiveTo: <ISO>, isActive: false }`.
3. **Tenant in selector** (21-25). Different tenants yield different selectors and different create
   tenants.
4. **Error propagation** (26-30). A rejection from `upsert` reaches the caller unchanged, and `upsert`
   is called exactly once — no retry and no fallback to `create`.

Each test builds its own fixture, so they do not depend on order.

## Debugging ladder for upsert problems

1. **Selector.** Print the four fields. All must be present; `effectiveFrom` must be a `Date`.
2. **Create.** Confirm `tenantId` comes from `tenantScope`, never from the request body.
3. **Update.** Confirm no identity field is present. An `effectiveFrom` in `update` would blur versions.
4. **Undefined fields.** If an end date "won't clear", remember Prisma ignores `undefined`.
5. **Dates.** If a repeat write creates a second row, compare the two `effectiveFrom` instants in UTC.
6. **Generated name.** If the code fails to compile after a schema change, regenerate the Prisma client and
   compare the compound-unique input name with `@@unique` at `schema.prisma:254`.

Do not weaken identity assertions to `truthy`; they deserve exact comparison.

## What the Vitest suite proves about the surrounding code

- `complianceService.test.ts:31` — waiving a task without a reason is rejected. It uses mocked
  repositories.
- `workerRepository.test.ts:10` — worker queries include `tenantId`.
- `route.test.ts:22` — a `VIEWER` posting to `/api/workers` gets 403. The container is mocked with
  `vi.mock("@/server/container", ...)` (line 8), and the request supplies the full set of demo headers
  including `x-platform-role: NONE` (lines 27-32).

No test covers `createCountryRule`, `listActiveRules`, `updateTaskStatus`, the platform-role override
in `buildRequestContext`, or a request that sets `x-platform-role: PLATFORM_ADMIN` without membership.

## A live test worth writing

Seed one rule, call `createCountryRule` twice for the same identity with different `ruleValue`, then
assert one row with the second value and two audit events. **Check:** both audit events carry action
`country_rule.created`, which shows the audit-naming gap described in
[02-CONCEPTS.md](02-CONCEPTS.md).
