# Codebase map

## Layers

| Layer | Location | Notes |
|---|---|---|
| Pages | `src/app/(app)/*/page.tsx` | Client pages that pass `demoHeaders` (`src/lib/demo-session.ts:8-21`) to hooks |
| Hooks | `src/hooks/*.ts` | React Query wrappers over `src/lib/http/client.ts` |
| Routes | `src/app/api/**/route.ts` | Each module calls `createAppContainer()` at load and wraps handlers in try/catch |
| Request context | `src/lib/auth/session.ts`, `request-context.ts` | Headers -> `SessionUser` -> `RequestContext` with `tenantScope` |
| Permissions | `src/lib/auth/permissions.ts`, `guards.ts` | Platform-role and tenant-role matrices; `assertPermission`, `requireTenantContext` |
| Validation | `src/lib/validation/*.ts` | Zod 3 schemas; `common.ts` holds shared primitives |
| Services | `src/services/*.ts` | Factory functions taking repository dependencies |
| Repositories | `src/repositories/prisma/*.ts` | Factory functions over a `PrismaClient` |
| Wiring | `src/server/container.ts:26-84` | Builds every repository and service from one `db` |
| Errors | `src/lib/errors.ts`, `src/lib/http/route-error.ts`, `src/lib/http/validation.ts` | `AppError` subclasses with status codes; Zod errors become 400 |

## Walkthrough: `POST /api/country-rules`

`src/app/api/country-rules/route.ts`:

1. Line 31 `buildRequestContext(request.headers, { requireTenant: true })`.
   - `verifySessionFromHeaders` (`session.ts:39-56`) requires `x-user-id`, `x-user-email`,
     `x-user-name` and a valid `x-platform-role`, and parses `x-tenant-memberships` JSON
     (lines 16-37). Missing or malformed -> `UnauthorizedError` (401).
   - `request-context.ts:28-30` requires `x-tenant-id`; lines 33-38 require an active membership for
     it unless the platform role is `PLATFORM_ADMIN` or `SUPPORT`; otherwise 403.
2. Line 32 `request.json()`; line 34 `countryRuleSchema.parse(body)`
   (`src/lib/validation/complianceSchemas.ts:32-45`): `tenantId` (min 8 chars), two-letter
   `countryCode` upper-cased, `ruleKey` (min 2), `ruleValue` as any object, `effectiveFrom` and optional
   `effectiveTo` coerced to `Date`, `isActive` defaulting to `true`, and a refine that
   `effectiveTo >= effectiveFrom`.
3. Line 35 `complianceService.createCountryRule(context, input)`
   (`src/services/complianceService.ts:153-188`):
   - line 165 `assertPermission(context, "rule:write")` — held by `TENANT_ADMIN`,
     `COMPLIANCE_MANAGER` and `PLATFORM_ADMIN` (`permissions.ts:37, 43, 78`);
   - lines 166-169 require tenant scope and reject a body `tenantId` that differs from `x-tenant-id`
     with `ConflictError` (409);
   - line 172 strips `tenantId` from the payload;
   - line 173 calls `upsertRule(tenantScope.tenantId, ruleData)`;
   - lines 174-186 append an audit event with action `country_rule.created` — on both inserts and
     updates.
4. `complianceRepository.upsertRule` (`complianceRepository.ts:71-98`) issues the upsert.
5. Line 36 returns 201 with `{ data: rule }`. Errors go through `validationErrorResponse` (Zod -> 400)
   and then `routeErrorResponse` (`AppError` -> its status; anything else -> 500).

## Neighbouring paths you will compare against

- `GET /api/country-rules` (route lines 16-27) -> `listCountryRules` (service 47-56) ->
  `listActiveRules` (repository 100-113): active rules only, ordered by country, key, newest
  `effectiveFrom` first. It does not filter by date, so expired-but-active rules are returned.
- `PATCH /api/compliance/tasks/[id]` -> `changeComplianceTaskStatus` (service 101-151) ->
  `updateTaskStatus` (repository 54-69): read-then-update by id.
- `POST /api/jobs/compliance-scan` -> `jobService.runComplianceScan` (`src/services/jobService.ts:33-100`).

## Exercise

**Goal:** Locate every tenant boundary on the rule-write path.
**Check:** You can name four places that involve the tenant id, with lines: header check
(`request-context.ts:28-30`), membership check (`:33-38`), body-vs-header comparison
(`complianceService.ts:167-169`), and the selector plus create payload
(`complianceRepository.ts:81-90`). Then explain why the first two are only as strong as the header
parser (see the README).
