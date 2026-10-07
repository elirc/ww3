# Testing Rationale

## `src/app/api/workers/route.test.ts`
This test matters because permission failures should be blocked at the route boundary, not after a write attempt. If a `VIEWER` can create workers, the rest of the app is no longer trustworthy.
More thorough production coverage would add: a success-path route test with a mocked service response, and a tenant-mismatch test for the platform/admin override path.

## `src/lib/validation/workerSchemas.test.ts`
This test matters because malformed worker payloads are exactly the kind of thing a browser form can accidentally send under pressure. The schema is the first line of defense against bad email, country, or employment-type values.
More thorough production coverage would add: edge cases for whitespace trimming, optional fields, and the update schema.

## `src/services/onboardingService.test.ts`
This test matters because onboarding is a state machine, and illegal jumps are a silent corruption risk. If the workflow can move from `APPROVED` back to `NOT_STARTED`, downstream activation logic becomes meaningless.
More thorough production coverage would add: a happy-path transition test, a completion test, and a tenant-mismatch test.

## `src/repositories/prisma/workerRepository.test.ts`
This test matters because repository-level tenant scoping is the last meaningful backstop against cross-customer data leaks. If `tenantId` disappears from the query, the leak happens regardless of how careful the service was.
More thorough production coverage would add: equivalent scoping assertions for contract, compliance, and document repositories.

## `src/services/contractService.test.ts`
This test matters because contract activation is tied to legal readiness, not just a status enum. If activation is allowed before onboarding approval, payroll and legal records can diverge from the actual hiring process.
More thorough production coverage would add: a happy-path activation test and a cancellation path.

## `src/services/compensationService.test.ts`
This test matters because effective-date logic is the kind of detail that can quietly break payroll. Applying a change before its effective date is the sort of defect that survives code review and shows up later in finance.
More thorough production coverage would add: a successful approval-to-schedule-to-apply chain and a rejection path.

## `src/services/complianceService.test.ts`
This test matters because waived compliance items without reasons are audit failures waiting to happen. The reason field is part of the control, not a nice-to-have comment.
More thorough production coverage would add: the blocked-state flow, resolution timestamps, and rule creation validation.

## `src/services/jobService.test.ts`
This test matters because background jobs often look correct while doing nothing or repeatedly doing the same work. The test proves the job persists a run record and creates actionable follow-up tasks.
More thorough production coverage would add: a dedupe test, a retry test, and failure handling when one worker scan fails mid-run.

## `tests/runtime-country-rule-upsert.test.mjs`
Added with the `astraupskill/` course. It runs under `node --experimental-vm-modules --test`, not Vitest,
and loads the real `complianceRepository.ts` with a database double that only has `countryRule.upsert`.
It pins the composite selector, the create payload, the update map, tenant separation, and error
propagation (four tests). It does not touch the service, the route, or a real database.

## Precision notes on the tests above

- `route.test.ts` probably does not test what its name says. It mocks the container so that
  `workerService.createWorker` is a bare `vi.fn()` (lines 8-15), then posts as a `VIEWER` with a valid
  membership (lines 26-38) and expects 403 (line 53). But the permission check lives **inside** the real
  `createWorker` (`src/services/workerService.ts:66`), which the mock replaces, and the route itself
  (`src/app/api/workers/route.ts:32-40`) performs no permission check. Reading the code, nothing on that
  path throws, so the handler should return 201 with `{}` as the body (`data: undefined` is dropped by
  JSON serialization). This has not been run here; run `npm test` and confirm before relying on this
  test. If it does fail, the fix is either to stop mocking `createWorker` (mock the repositories instead) or
  to move the assertion to a service test.
- `workerRepository.test.ts` asserts the Prisma call shape, not database behaviour.

## Highest-value missing tests, with the defect each would catch

| Test | Defect it would expose | Location |
|---|---|---|
| Forged `x-platform-role: PLATFORM_ADMIN` without membership reaches tenant data | Header-trusted identity | `src/lib/auth/session.ts:43-45`, `request-context.ts:34` |
| Two concurrent `changeComplianceTaskStatus` calls | Read-then-update without status predicate | `src/repositories/prisma/complianceRepository.ts:55-68` |
| Scan twice after blocking a generated task | Dedupe only sees `OPEN` tasks | `src/services/jobService.ts:46-49` |
| Scan with a repository that throws | Run left `RUNNING` | `src/services/jobService.ts:38`, `:91` |
| Activate a contract for a `TERMINATED` worker | Worker transition map bypassed | `src/services/contractService.ts:136` |
| Post the same country rule twice | Audit action says `created` both times | `src/services/complianceService.ts:179` |

**Exercise — Goal:** pick the cheapest test. **Check:** the scan-dedupe test needs only mocked repositories,
like `jobService.test.ts`: make `listTasks` return `[]` for `status: "OPEN"` while a `BLOCKED` task exists, and
assert `createTask` is called again.
