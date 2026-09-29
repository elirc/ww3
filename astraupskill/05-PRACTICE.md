# Practice

Exercise one: using [schema.prisma](../prisma/schema.prisma), list the four fields that identify a country-rule version. Explain why `isActive` is absent from the selector. Answer: tenantId, countryCode, ruleKey, and effectiveFrom; active status is mutable policy state.

Exercise two: predict the database arguments for a new rule in tenant `t1`, country `CA`, key `overtime`, effective start 2026-04-01. The selector carries all four identity fields; create carries tenant plus input data. The update map is irrelevant on insert but must still be present for a complete upsert contract.

Exercise three: a reviewer proposes putting `effectiveTo` into the selector because it appears in policy records. Reject the proposal. A closing date can change without creating a new version; including it would turn a correction into an insert and defeat repeated writes.

Exercise four: write a service-level test for a tenant mismatch. It should prove permission and tenant checks reject before `upsertRule` and before audit. This project’s runtime repository test does not claim that case; it intentionally stays at the persistence boundary.

Exercise five: two callers race to write the same identity with different values. State what this patch gives you and what it does not. The database upsert/unique contract prevents duplicate identity rows, but last-writer policy, transaction isolation, and audit ordering need live database tests and product decisions.
