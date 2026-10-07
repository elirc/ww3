# Worked change

## Before

The exact original file is
[snapshots/src-repositories-prisma-complianceRepository.ts.before](snapshots/src-repositories-prisma-complianceRepository.ts.before).
At lines 79-83 of that file, `upsertRule` ended with:

```ts
return db.countryRule.create({
  data: {
    tenantId,
    ...data
  }
});
```

That matched a create-only API, although the method name and the unique schema promised replacement.

## After

`src/repositories/prisma/complianceRepository.ts:79-97`:

```ts
return db.countryRule.upsert({
  where: {
    tenantId_countryCode_ruleKey_effectiveFrom: {
      tenantId,
      countryCode: data.countryCode,
      ruleKey: data.ruleKey,
      effectiveFrom: data.effectiveFrom
    }
  },
  create: {
    tenantId,
    ...data
  },
  update: {
    ruleValue: data.ruleValue,
    effectiveTo: data.effectiveTo,
    isActive: data.isActive
  }
});
```

No other method in the file changed.

## Line-by-line reasoning

- **Selector name.** Prisma names a compound unique input by joining the field names with `_`, in
  the order of the `@@unique` list (`schema.prisma:254`). If anyone reorders that list or gives the
  constraint a custom `name`, the generated name changes and this code stops compiling.
- **`create: { tenantId, ...data }`.** `tenantId` comes from the service's resolved scope, not the
  request body; the service strips the body's `tenantId` at `complianceService.ts:172`.
- **Update map omits identity fields.** Putting `effectiveFrom` in `update` would be meaningless (the
  row was found by it) and putting `countryCode` there would let a "correction" move a row to a different
  identity.
- **`ruleValue` is typed `unknown`** in the repository signature (line 74). Prisma's `Json` input type
  accepts it at runtime; the schema restricts it to an object (`complianceSchemas.ts:37`).

## What the change does not do

- It does not change the service's audit action name (`country_rule.created`).
- It does not add optimistic concurrency (no version column or `updatedAt` check).
- It does not let callers clear `effectiveTo` (undefined is ignored by Prisma).
- It does not migrate data; there could not have been duplicates before, because `create` failed.

## How the test pins it

`tests/runtime-country-rule-upsert.test.mjs`:

- line 9 builds a double whose only method is `countryRule.upsert`, so a revert to `create` fails
  with a "not a function" error;
- line 12 compares the serialized selector, including `effectiveFrom` as an ISO string;
- line 13 compares the create payload with `{ tenantId: 'tenant-a', ...base }`;
- line 19 asserts the update map contains exactly the three mutable fields.

## Exercise

**Goal:** Predict the revert failure.
**Check:** If `upsertRule` were reverted to the snapshot, state which assertion in test 1 fails first.
Expected: none of the assertions — the `await f.repo.upsertRule(...)` on line 11 rejects with a
`TypeError` because the double has no `create` method, so the test fails before any `assert` runs.
