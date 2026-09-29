# Verification

The changed baseline is [src/repositories/prisma/complianceRepository.ts](../src/repositories/prisma/complianceRepository.ts), with exact original bytes at [src-repositories-prisma-complianceRepository.ts.before](snapshots/src-repositories-prisma-complianceRepository.ts.before). Runtime coverage is [runtime-country-rule-upsert.test.mjs](../tests/runtime-country-rule-upsert.test.mjs), with helper [load-typescript.mjs](../tests/helpers/load-typescript.mjs) and captured TAP at [the evidence file](evidence/crud-b06-astra-runtime.log).

Executed command:

```text
node --experimental-vm-modules --test tests/runtime-country-rule-upsert.test.mjs
```

Result: 4 tests passed, 0 failed. The first test proves the actual repository sends a composite selector and complete create payload. The second proves repeated writes preserve identity fields and send mutable policy fields in update. The database double captures exact calls; it does not implement Prisma storage.

Limits are material. No live Prisma client, migration, route parser, authentication, audit repository, or concurrent transaction ran. The test cannot prove generated selector spelling against a regenerated client, so a follow-up typecheck or integration test should run after dependency installation. The bounded fix addresses duplicate unique-key failures for repeated same-version writes. It does not decide whether audit action should distinguish create from update, nor does it add version conflict detection.

Additional cases check different tenant arguments and identity-preserving propagation of a database rejection. Each test owns its fixture, so repeat-write assertions do not depend on a previous test running. The adapter does not choose insert versus update or persist rows. An omitted effectiveTo remains undefined in update; it does not explicitly clear an existing end date.

## Astra execution evidence

The captured focused production-source suite executed 4 tests: all passed, zero failed and zero skipped. Read the [captured output](evidence/crud-b06-astra-runtime.log) and [exact command and limits](evidence/results.json). Earlier check records remain preserved in the workspace.
