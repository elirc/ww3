# Verification

## Artifacts in this repository

- Changed source: [src/repositories/prisma/complianceRepository.ts](../src/repositories/prisma/complianceRepository.ts), method `upsertRule` (lines 71-98).
- Exact original bytes: [snapshots/src-repositories-prisma-complianceRepository.ts.before](snapshots/src-repositories-prisma-complianceRepository.ts.before).
- Runtime test: [tests/runtime-country-rule-upsert.test.mjs](../tests/runtime-country-rule-upsert.test.mjs), helper [tests/helpers/load-typescript.mjs](../tests/helpers/load-typescript.mjs).
- Recorded result summary: [evidence/results.json](evidence/results.json).

The earlier version of this page linked a TAP capture named `crud-b06-astra-runtime.log`. That file is
not present in this repository's `evidence/` folder; only `results.json` is.

## Recorded command and result (historical)

```text
node --experimental-vm-modules --test tests/runtime-country-rule-upsert.test.mjs
```

Recorded result: 4 tests passed, 0 failed, 0 skipped. Re-run it yourself before relying on it.

## What the four tests establish

The actual repository method sends a composite selector and a complete create payload; repeated writes
keep identity fields and send only mutable fields in `update`; a different tenant yields a different
selector and create tenant; a database rejection propagates unchanged after exactly one call. The double
captures calls; it does not implement Prisma storage, choose insert versus update, or persist rows.

## What is not verified

No live Prisma client, migration, route parser, authentication, audit repository, or concurrent
transaction ran. The selector's generated name is not checked against a regenerated client; a typecheck
after `prisma generate` would do that. An omitted `effectiveTo` stays `undefined` in `update` and does
not clear an existing end date. The patch does not make the audit action distinguish create from update,
and adds no version-conflict detection.

## Related risks found while verifying (not addressed by the patch)

- Header-forged `x-platform-role: PLATFORM_ADMIN` grants every permission in every tenant
  (`src/lib/auth/session.ts:43-45`, `src/lib/auth/request-context.ts:34`).
- Compliance task status updates are read-then-update by id with no status predicate
  (`complianceRepository.ts:55-68`).

See [06-SOLUTIONS-AND-REVIEW.md](06-SOLUTIONS-AND-REVIEW.md) for the full list.
