# Trace lab

Trace the first call in [runtime-country-rule-upsert.test.mjs](../tests/runtime-country-rule-upsert.test.mjs). The repository receives tenant-a and a US minimum-wage payload. It builds a composite `where`, then a `create` containing tenant plus data, and sends both to the real stubbed Prisma boundary. The return value flows unchanged to the test.

Trace the second call with amount 22, an end date, and `isActive: false`. The selector keeps the same tenant, country, key, and start date. The update object contains only `ruleValue`, `effectiveTo`, and `isActive`. That difference is the core behavior: identity remains stable while policy attributes change.

| stage | first write | repeat write |
|---|---|---|
| selector | composite identity | same composite identity |
| create | tenant plus fields | available fallback |
| update | unused on insert | mutable fields |
| observed result | adapter return | adapter return |

A debugger exercise is to change `ruleKey` on the second input. The selector should change, because it is a new version identity, even if the adapter return is independent of the selector. Then change only `ruleValue`; selector should remain identical. This exposes whether a patch accidentally uses mutable policy data to locate rows. The harness cannot show SQL or transaction timing, so do not claim those observations.
