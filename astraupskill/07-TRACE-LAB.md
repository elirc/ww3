# Trace lab

## Table A — the four lab tests

| Test | Input | `where` | `create` | `update` | Observed |
|---|---|---|---|---|---|
| 1 (lines 10-14) | tenant-a, US minimum_wage, 2026-01-01, `{amount:20}` | composite identity | tenant-a + all fields | (present, unused on insert) | adapter return passed through |
| 2 (15-20), call 2 | same identity, `{amount:22}`, end 2026-12-31, inactive | identical to call 1 | fallback | `ruleValue`, `effectiveTo`, `isActive` only | adapter return |
| 3 (21-25) | same payload, tenant-a then tenant-b | differs by tenant | tenant-b on second call | — | — |
| 4 (26-30) | upsert throws | — | — | — | same error object rejected; one call |

Identity stays stable while policy attributes change — that is the core behaviour.

## Table B — the full HTTP path (derived from code, not exercised by the lab)

| Step | Location | Possible outcome |
|---|---|---|
| Session headers | `session.ts:39-56` | 401 if any of four headers missing or role unknown |
| Tenant header | `request-context.ts:28-30` | 401 "Missing tenant selection" |
| Membership / override | `request-context.ts:33-38` | 403 unless member or platform admin/support |
| JSON body | `route.ts:32` | malformed JSON -> 500 (a `SyntaxError` is neither Zod nor `AppError`) |
| Zod | `complianceSchemas.ts:32-45` | 400 `VALIDATION_FAILED` with `issues` |
| Permission | `complianceService.ts:165` | 403 "Missing permission: rule:write" |
| Tenant match | `complianceService.ts:167-169` | 409 "Tenant mismatch" |
| Upsert | `complianceRepository.ts:79-97` | row inserted or updated |
| Audit | `complianceService.ts:174-186` | event `country_rule.created` |
| Response | `route.ts:36` | 201 `{ data: rule }` — even when the row was updated |

## Table C — role matrix for this path (`permissions.ts`)

| Role | `rule:read` | `rule:write` |
|---|---|---|
| PLATFORM_ADMIN | yes | yes |
| SUPPORT (platform) | no | no |
| TENANT_ADMIN | yes | yes |
| COMPLIANCE_MANAGER | yes | yes |
| HR_ADMIN, PAYROLL_MANAGER | no | no |
| VIEWER | no | no |

Note that SUPPORT can enter any tenant (`request-context.ts:34`) but holds no rule permission
(`permissions.ts:38`), so it gets 403 at the service.

## Debugger exercises

**Goal:** Prove which fields locate the row.
**Check:** In test 2, change `ruleKey` on the second input; `f.calls[1].where` must now differ from
`f.calls[0].where`. Change only `ruleValue`; the selectors must be identical. Either result tells you
whether a patch accidentally uses mutable data to locate rows.

The harness cannot show SQL or transaction timing, so do not claim those observations.
