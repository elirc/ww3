# Practice

Write your answer first, then compare with [06-SOLUTIONS-AND-REVIEW.md](06-SOLUTIONS-AND-REVIEW.md).

## Exercise 1 — identity fields

**Goal:** Read the schema as a contract.
List the fields that identify a country-rule version and explain why `isActive` is absent.
**Check:** Your list matches `prisma/schema.prisma:254` exactly, in order.

## Exercise 2 — predict the arguments

**Goal:** Build an upsert by hand.
Predict the Prisma arguments for a new rule in tenant `t1` (assume a membership), country `ca`, key
`overtime`, effective start `2026-04-01`, value `{ multiplier: 1.5 }`.
**Check:** Your selector has `countryCode: 'CA'` (not `'ca'`), and your `create` contains `tenantId: 't1'`
plus the five supplied data fields including `isActive: true` from the schema default.

## Exercise 3 — reject a bad proposal

**Goal:** Defend the selector.
A reviewer proposes adding `effectiveTo` to the unique key.
**Check:** You explain, with a concrete before/after pair of requests, how that would turn a correction of
the end date into a second row.

## Exercise 4 — service-level guard test

**Goal:** Test the layer the lab skips.
Write a test that calls `createCountryRule` with `tenantScope.tenantId = 'tenant_aaaaaaaa'` and
`input.tenantId = 'tenant_bbbbbbbb'`.
**Check:** It expects `ConflictError` (status 409, code `CONFLICT`) from `complianceService.ts:168`, and
asserts that neither `upsertRule` nor `auditRepository.append` was called.

## Exercise 5 — races

**Goal:** State the guarantees honestly.
Two callers write the same identity with different values at the same moment.
**Check:** You name what the unique index guarantees, what last-writer-wins means for `ruleValue`, and why
two audit events will both say `country_rule.created`.

## Exercise 6 — clearing an end date

**Goal:** Find the undefined trap.
A rule has `effectiveTo` 2026-12-31. A client re-posts the same identity without `effectiveTo`.
**Check:** You state the stored `effectiveTo` afterwards and cite the line where it is passed through.

## Exercise 7 — header trust

**Goal:** See the real tenant boundary.
Construct the minimal header set that lets a caller create a country rule in tenant `tenant_victim01`
with no membership there.
**Check:** You cite `session.ts:43-45`, `request-context.ts:33-36` and `permissions.ts:37`, and you state the
HTTP status the request receives (201).

## Exercise 8 — the scan job

**Goal:** Trace dedupe logic.
An active worker has no approved onboarding. An operator moves the generated "Onboarding approval missing"
task to `BLOCKED`. The scan runs again.
**Check:** You state how many tasks with that title exist afterwards, citing `jobService.ts:46-49` and `:55`.
