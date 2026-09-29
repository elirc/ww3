# Testing and debugging

Run `node --experimental-vm-modules --test tests/runtime-country-rule-upsert.test.mjs`. The test imports the actual TypeScript repository with [load-typescript.mjs](../tests/helpers/load-typescript.mjs). Its database double exposes only `countryRule.upsert`, so reverting the source to `create` produces an immediate method error. The TAP capture is [5c252a248ab8-runtime-country-rule-upsert.tap.txt](evidence/crud-b06-astra-runtime.log).

A useful debugging ladder starts with the selector. Log the four fields and confirm tenant, country, key, and effective start are all present. Next inspect `create`: tenant must be supplied by the service boundary, not accepted from arbitrary request data. Finally inspect `update`: an update that includes `effectiveFrom` would change the version identity and blur audit history.

The four tests deliberately inspect arguments rather than pretending the double is Prisma. They verify first-write shape and repeat-write shape. They do not prove a row was physically created, because no database exists in this harness. A live test should seed one unique row, call the service twice, and assert one row with changed mutable values plus the expected audit behavior.

If a test fails only on selector property naming, compare the Prisma generated client and schema’s `@@unique` declaration. If it fails on date equality, compare ISO timestamps or database precision. Avoid weakening the test to `truthy`; identity fields deserve exact assertions.
