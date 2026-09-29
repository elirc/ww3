# Worked change

The exact original file is [the snapshot](snapshots/src-repositories-prisma-complianceRepository.ts.before). Its method ended with a create call:

```ts
return db.countryRule.create({ data: { tenantId, ...data } });
```

That code matched a create-only API, although the method name and unique schema promised replacement. The current [complianceRepository.ts](../src/repositories/prisma/complianceRepository.ts) uses:

```ts
return db.countryRule.upsert({
  where: { tenantId_countryCode_ruleKey_effectiveFrom: { tenantId, countryCode: data.countryCode, ruleKey: data.ruleKey, effectiveFrom: data.effectiveFrom } },
  create: { tenantId, ...data },
  update: { ruleValue: data.ruleValue, effectiveTo: data.effectiveTo, isActive: data.isActive }
});
```

The update map intentionally omits identity fields. In [runtime-country-rule-upsert.test.mjs](../tests/runtime-country-rule-upsert.test.mjs), the first test checks selector and create data. The second changes amount, effective end, and active status, then verifies the same tenant and start date remain in the selector while mutable values appear in update. The database double captures the real repository call; no copied implementation is under test.

A reviewer should inspect generated Prisma naming against the schema after client regeneration. The composite selector name follows Prisma’s conventional concatenation. If the client uses a custom name, the source must use that generated name exactly.
