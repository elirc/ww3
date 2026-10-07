# Auth and Permissions

Session parsing starts in `src/lib/auth/session.ts` in `verifySessionFromHeaders()`. That function reads the demo headers, converts the membership JSON into a typed session object, and throws `UnauthorizedError` if identity data is missing or malformed.

Tenant selection is resolved in `src/lib/auth/request-context.ts` in `buildRequestContext()`. When a route says `requireTenant: true`, the function requires `x-tenant-id`, matches it against the active memberships, and only allows platform overrides for `PLATFORM_ADMIN` or `SUPPORT`.

Role checks are centralized in `src/lib/auth/permissions.ts` and `src/lib/auth/guards.ts`. `hasPermission()` maps `PlatformRole` and `TenantRole` to the action list, while `assertPermission()` throws `ForbiddenError` before the request reaches business logic. `requireTenantContext()` makes tenant scope a first-class value, not an optional afterthought.

Examples from the route layer:
- `src/app/api/workers/route.ts` calls `buildRequestContext()` and then `workerService.listWorkers()` or `workerService.createWorker()`.
- `src/app/api/contracts/[contractId]/route.ts` uses the same context flow before `contractService.changeContractStatus()`.
- `src/app/api/jobs/compliance-scan/route.ts` still requires tenant context even though it is a background-style workflow.

Tenant isolation is enforced twice:
- Repository methods in `src/repositories/prisma/workerRepository.ts`, `src/repositories/prisma/contractRepository.ts`, `src/repositories/prisma/complianceRepository.ts`, and the other Prisma repositories always include `tenantId` in their `where` clauses.
- Services in `src/services/workerService.ts`, `src/services/contractService.ts`, `src/services/complianceService.ts`, and related files call `requireTenantContext()` before they ask the repository to read or write.

What would need to change to add a second isolation layer:
- The session would need a real auth provider instead of demo headers.
- `buildRequestContext()` would need to read tenant membership from the auth provider and possibly an active-tenant session claim.
- Every tenant-owned Prisma query would still need the `tenantId` filter, so the repository contract would stay the same.

Senior concern:
- `src/lib/auth/request-context.ts` is the last place to stop a tenant mismatch before the repository layer sees it. If this file drifts, the rest of the code can become technically “correct” and still unsafe.

## The trust boundary is the request headers — and the client controls them

Everything above depends on values the client sends:

- `src/lib/auth/session.ts:40-45` reads `x-user-id`, `x-user-email`, `x-user-name` and
  `x-platform-role` directly from headers. The only check on the role is that it is one of the known
  values.
- `session.ts:16-37` parses `x-tenant-memberships` as JSON supplied by the client. A caller can list any
  tenant id with any tenant role.
- `request-context.ts:34` treats `PLATFORM_ADMIN` and `SUPPORT` as cross-tenant overrides, and
  `permissions.ts:37` gives `PLATFORM_ADMIN` every permission.

So a request with `x-platform-role: PLATFORM_ADMIN` and any `x-tenant-id` can read and write that tenant.
The comment at `session.ts:44` says this parser is only safe because the learning UI controls the
headers; in practice the browser UI sends fixed values from `src/lib/demo-session.ts:8-21`
(`TENANT_ADMIN` in `tenant_demo_001`), but any HTTP client can send others.

"Tenant isolation is enforced twice" is accurate for **honest** callers: services call
`requireTenantContext()` and repositories filter by `tenantId`. Neither layer can detect a forged context.

## Role matrix (from `src/lib/auth/permissions.ts:36-85`)

| Permission | TENANT_ADMIN | HR_ADMIN | PAYROLL_MANAGER | COMPLIANCE_MANAGER | VIEWER | SUPPORT (platform) |
|---|---|---|---|---|---|---|
| worker:write | yes | yes | no | no | no | no |
| contract:activate | yes | yes | yes | no | no | no |
| compensation:approve | yes | yes | yes | no | no | no |
| compliance:resolve | yes | no | no | yes | no | no |
| rule:write | yes | no | no | yes | no | no |
| job:run | **no** | no | no | yes | no | no |
| audit:read | yes | no | no | yes | yes | yes |

`TENANT_ADMIN` deliberately lacks `job:run` (line 43). `PLATFORM_ADMIN` has everything (line 37).
`hasPermission` checks the platform role first (lines 93-96), so a platform permission cannot be
narrowed by a tenant role.

## Where tenant scoping is weaker than it looks

Several repositories read with `{ id, tenantId }` and then write with `where: { id }` alone:
`complianceRepository.ts:55-68`, `contractRepository.ts:73`, `compensationRepository.ts:71`,
`documentRepository.ts:60`, `onboardingRepository.ts:57`, `workerRepository.ts:51` and `:119`. The
tenant check is correct (the read would have failed for another tenant), but the write itself carries no
tenant or status predicate, so it relies on nothing changing between the two statements.

**Exercise — Goal:** verify the header trust issue from code. **Check:** list the exact headers needed to
pass `buildRequestContext` for an arbitrary tenant without a membership, citing the lines above, and state
which permissions that context then holds.
