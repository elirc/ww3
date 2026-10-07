# Concepts: composite identity

## Identity versus attributes

A country rule's identity is not its `id` (a cuid). The schema (`prisma/schema.prisma:241-256`) says
one tenant may have one rule key for one country at one effective start. `tenantId`, `countryCode`,
`ruleKey` and `effectiveFrom` form a **version identity**; `ruleValue`, `effectiveTo` and `isActive`
are mutable attributes of that version.

| Input facet | In selector | In update |
|---|---|---|
| tenant | yes | no |
| country, rule key, effective start | yes | no |
| value, effective end, active flag | no | yes |

The repository must encode this split or repeated configuration writes become accidental failures.

## Why `create` was wrong and `upsert` is right here

The old `create` always asked for a new row. First write: fine. Second write with the same four
identity fields: Prisma raises a unique-constraint error, which `routeErrorResponse` turns into a 500
because it is not an `AppError` (`src/lib/http/route-error.ts:23-31`). The caller had no way to
"correct" a rule.

`upsert` finds the row by the composite selector and applies only the update map. Tenant is part of
both the selector and the create payload; the service, not the repository, still decides whether
the caller may write (`complianceService.ts:165-169`).

## What `undefined` means in the update map

Prisma ignores fields whose value is `undefined`. `effectiveTo` is optional in the schema
(`complianceSchemas.ts:39`), so a repeat write that omits it sends `effectiveTo: undefined` and leaves
the stored end date unchanged. There is no way through this API to **clear** an end date once set.
Tests 2's fixture always supplies `effectiveTo`, so this case is not exercised.

## Versioned configuration needs more than a unique key

The unique key prevents two rows with the same start date. It does not prevent:

- two active versions with different start dates whose ranges overlap;
- a new version without closing the previous one (no code sets `effectiveTo` on the old row);
- reading the wrong version: `listActiveRules` (`complianceRepository.ts:100-113`) returns every
  active row and leaves "which version applies on date D" to the caller. No code in this clone calls
  it with a date.

## Date identity is exact

`effectiveFrom` is coerced with `z.coerce.date()` (`src/lib/validation/common.ts:30`). The strings
`"2026-01-01"` and `"2026-01-01T00:00:00Z"` coerce to the same instant, but
`"2026-01-01T00:00:00+02:00"` does not. Two clients that disagree about time zones create two versions.

## Concurrency

Two concurrent requests for the same identity both reach the database's upsert. The unique index
guarantees at most one row; under Prisma, an upsert race can still surface as a unique-constraint error
for the loser. Last-writer-wins applies to the attributes. The patch does not claim more than that.

## Audit naming

The service logs `country_rule.created` for every call (`complianceService.ts:179`). After this change
some of those events are updates. An auditor reading the log cannot tell which, and the metadata
(lines 182-185) omits `ruleValue`, so the previous value is not recoverable from the audit trail.

## Exercise

**Goal:** Separate identity from attributes for a scenario.
**Check:** For each change, say "same row" or "new row": (a) change `ruleValue` from `{amount:20}` to
`{amount:22}`; (b) change `effectiveFrom` from 2026-01-01 to 2026-02-01; (c) change `countryCode` from
`us` to `US`; (d) set `isActive: false`. Expected: (a) same; (b) new; (c) same — `countryCodeSchema`
upper-cases (`common.ts:18-22`); (d) same.
