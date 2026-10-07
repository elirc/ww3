# Request Lifecycle

Request: Create a worker profile
1. `src/app/api/workers/route.ts` — `POST()` reads the request body, calls `buildRequestContext()`, validates with `createWorkerInputSchema.parse()`, and delegates to `container.workerService.createWorker()`.
2. `src/lib/auth/request-context.ts` — `buildRequestContext()` verifies the demo headers, resolves the active tenant, and rejects requests without tenant scope.
3. `src/lib/validation/workerSchemas.ts` — `createWorkerInputSchema` rejects malformed worker payloads before business logic sees them.
4. `src/services/workerService.ts` — `createWorker()` checks `worker:write`, enforces tenant match, rejects duplicate email or employee number, and appends an audit event.
5. `src/repositories/prisma/workerRepository.ts` — `create()` writes the worker row using the tenant-scoped Prisma client payload.
6. `src/repositories/prisma/auditRepository.ts` — `append()` records the creation event for the tenant timeline.
7. Returns `201` with `{ data: worker }`.

Request: Activate a contract after onboarding is approved
1. `src/app/api/contracts/[contractId]/route.ts` — `PATCH()` parses `contractLifecycleSchema` and calls `container.contractService.changeContractStatus()`.
2. `src/lib/auth/request-context.ts` — `buildRequestContext()` resolves the active tenant and membership.
3. `src/lib/validation/contractSchemas.ts` — `contractLifecycleSchema` ensures the status payload is one of the known contract states.
4. `src/services/contractService.ts` — `changeContractStatus()` checks `contract:activate`, asserts the transition is legal, and verifies onboarding approval before activation.
5. `src/repositories/prisma/onboardingRepository.ts` — `findByWorkerId()` loads the most recent onboarding case for the worker inside the tenant boundary.
6. `src/repositories/prisma/contractRepository.ts` — `updateStatus()` persists the new contract state.
7. `src/repositories/prisma/workerRepository.ts` — `setStatus()` marks the worker active when the contract becomes active.
8. Returns `200` with `{ data: contract }`.

Request: Trigger the compliance scan job
1. `src/app/api/jobs/compliance-scan/route.ts` — `POST()` builds tenant context and calls `container.jobService.runComplianceScan()`.
2. `src/lib/auth/request-context.ts` — `buildRequestContext()` requires tenant membership even for the job route.
3. `src/services/jobService.ts` — `runComplianceScan()` starts a background run record, scans active workers, and creates missing compliance tasks.
4. `src/repositories/prisma/workerRepository.ts` — `list()` returns only active workers in the tenant.
5. `src/repositories/prisma/onboardingRepository.ts` — `findByWorkerId()` checks onboarding status for each worker.
6. `src/repositories/prisma/contractRepository.ts` — `listByWorkerId()` checks whether the worker already has an active contract.
7. `src/repositories/prisma/complianceRepository.ts` — `createTask()` persists the missing follow-up task and `finishRun()` closes the job record.
8. `src/repositories/prisma/auditRepository.ts` — `append()` records the job completion event.
9. Returns `202` with `{ data: { scannedWorkers, createdTasks } }`.

Request: Viewer tries to create a worker and gets rejected
1. `src/app/api/workers/route.ts` — `POST()` builds tenant context and forwards the body to `workerService.createWorker()`.
2. `src/lib/auth/request-context.ts` — `buildRequestContext()` accepts the tenant because the user is a tenant member.
3. `src/services/workerService.ts` — `createWorker()` calls `assertPermission(context, "worker:write")`.
4. `src/lib/auth/guards.ts` — `assertPermission()` delegates to `hasPermission()` and throws `ForbiddenError` for the `VIEWER` role.
5. `src/lib/http/route-error.ts` — `routeErrorResponse()` converts the error into the JSON error shape.
6. Returns `403` with `{ error: { code: "FORBIDDEN" } }`.

## Corrections and line references

- **Create worker, step 4.** Order inside `createWorker` (`src/services/workerService.ts:66-90`):
  permission (66), tenant scope (67), body-vs-header tenant check (68-70), parallel duplicate lookups
  (72-75), duplicate errors (77-83), strip `tenantId` (86), write (87), audit (88 onward). The duplicate
  checks are reads, not constraints, so concurrent creates can race.
- **Activate contract, step 4-7.** `changeContractStatus` checks `contract:activate` only when the next
  status is `ACTIVE` (`src/services/contractService.ts:102`), runs the transition guard (109-114), and
  checks the **most recent** onboarding case only (`latestOnboarding[0]`, line 118; ordering is
  `createdAt desc` in `onboardingRepository.ts:42-44`). The rejection for missing approval is a
  `ValidationAppError` (400, line 120), not 409 or 422. The contract update (124-127) and worker update (136) are
  separate statements; if the worker update fails, the contract stays `ACTIVE`.
- **Compliance scan, step 7.** `finishRun()` lives in `backgroundJobRepository.ts`, not the compliance
  repository. Steps actually run in this order (`src/services/jobService.ts:33-99`): `startRun` (38),
  list active workers (42), per worker list open tasks, onboarding, contracts (46-53), create tasks
  (55-75), audit (78-89), `finishRun` (91). If anything throws, `finishRun` never runs.

## Request: Create or update a country rule

1. `src/app/api/country-rules/route.ts:29-40` — context, JSON, `countryRuleSchema.parse()`.
2. `src/services/complianceService.ts:153-188` — `rule:write`, tenant scope and match, strip `tenantId`.
3. `src/repositories/prisma/complianceRepository.ts:71-98` — `upsert` on the composite key.
4. `auditRepository.append()` with action `country_rule.created` (on insert **and** update).
5. Returns `201` with `{ data: rule }`.

**Exercise — Goal:** predict status codes. **Check:** for `PATCH /api/compliance/tasks/<id>` with body
`{ "nextStatus": "OPEN" }` on a task that is already `DONE`, predict 422 `INVALID_TRANSITION` from
`assertTransitionAllowed` (`src/lib/domain/statusTransition.ts:17-20`, mapped by `src/lib/errors.ts:50-54`).
