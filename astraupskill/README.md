# Country rule upsert course

This course follows country-policy writes in a small employer-of-record (EOR) operations app
(`package.json` name `eor-operations-platform`; Next.js 14, Prisma 5, Zod 3, React Query). The path is
`POST /api/country-rules` -> `complianceService.createCountryRule` -> `complianceRepository.upsertRule`
-> Prisma `countryRule.upsert`.

## The change

`prisma/schema.prisma:254` declares `@@unique([tenantId, countryCode, ruleKey, effectiveFrom])` on
`CountryRule`. The repository method was already named `upsertRule`, but it called
`db.countryRule.create(...)`, so a second write for the same identity hit the unique constraint and
surfaced as a generic 500. It now calls `db.countryRule.upsert` with the generated composite selector
`tenantId_countryCode_ruleKey_effectiveFrom`
([src/repositories/prisma/complianceRepository.ts:79-97](../src/repositories/prisma/complianceRepository.ts)).
`create` carries every field; `update` carries only `ruleValue`, `effectiveTo` and `isActive`.

The exact before-state is in
[snapshots/src-repositories-prisma-complianceRepository.ts.before](snapshots/src-repositories-prisma-complianceRepository.ts.before)
(only the body of `upsertRule` differs; use `diff --strip-trailing-cr` because of line endings).

## The runtime check

[tests/runtime-country-rule-upsert.test.mjs](../tests/runtime-country-rule-upsert.test.mjs) loads the
real repository through [tests/helpers/load-typescript.mjs](../tests/helpers/load-typescript.mjs) and
passes a database double that exposes only `countryRule.upsert` and records its arguments. Four tests:
selector and create payload (lines 10-14), identity-preserving repeat write (15-20), tenant isolation
of the selector (21-25), and propagation of a database rejection (26-30). It is a persistence-contract
check, not a live Prisma, route, or audit test.

## Course map

| File | What it teaches |
|---|---|
| [01-CODEBASE-MAP.md](01-CODEBASE-MAP.md) | The layers and a line-level walk of the rule write |
| [02-CONCEPTS.md](02-CONCEPTS.md) | Composite identity, versioned config, and what upsert does and does not give you |
| [03-WORKED-CHANGE.md](03-WORKED-CHANGE.md) | Before/after and the exact update-map semantics |
| [04-TESTING-AND-DEBUGGING.md](04-TESTING-AND-DEBUGGING.md) | Both test harnesses and a debugging ladder |
| [05-PRACTICE.md](05-PRACTICE.md) | Exercises with Goal and Check |
| [06-SOLUTIONS-AND-REVIEW.md](06-SOLUTIONS-AND-REVIEW.md) | Answers and senior-review findings with file:line |
| [07-TRACE-LAB.md](07-TRACE-LAB.md) | Call-by-call trace tables |
| [VERIFICATION.md](VERIFICATION.md) | What the recorded evidence supports |

## The most important thing this course found outside its own path

Identity in this app comes entirely from request headers. `verifySessionFromHeaders`
(`src/lib/auth/session.ts:39-56`) trusts `x-platform-role`, and `buildRequestContext`
(`src/lib/auth/request-context.ts:33-36`) lets `PLATFORM_ADMIN` or `SUPPORT` into any tenant without a
membership. Any client that sends `x-platform-role: PLATFORM_ADMIN` holds every permission in every
tenant (`src/lib/auth/permissions.ts:37`). The code's own comment at `session.ts:44` says this is only
acceptable for the demo. Every "tenant isolation" claim in these docs is conditional on replacing that
parser with real authentication.

## Semantics to keep in mind

Updating a rule is different from changing its `effectiveFrom`. The selector keeps that date stable;
a different date creates a different row. If policy needs replacement, callers must supply a new
effective date — and nothing in the code closes the previous version or checks for overlapping
active ranges.
