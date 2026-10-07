# Solutions and review

## Solutions

**1.** `tenantId`, `countryCode`, `ruleKey`, `effectiveFrom` (`schema.prisma:254`). `isActive` is
mutable: disabling a version should not create a second identity.

**2.**
`where: { tenantId_countryCode_ruleKey_effectiveFrom: { tenantId: 't1', countryCode: 'CA', ruleKey: 'overtime', effectiveFrom: 2026-04-01T00:00:00.000Z } }`,
`create: { tenantId: 't1', countryCode: 'CA', ruleKey: 'overtime', ruleValue: { multiplier: 1.5 }, effectiveFrom: <same date>, isActive: true }`
(the service strips the body's `tenantId` at `complianceService.ts:172` and the repository adds the
scoped one back; Zod does not add an absent optional `effectiveTo` key), and
`update: { ruleValue: { multiplier: 1.5 }, effectiveTo: undefined, isActive: true }`.
The update map is unused on insert but must be present for a complete upsert.

**3.** Reject. With `effectiveTo` in the key, posting the same rule with end date 2026-12-31 and then
2026-06-30 would create two rows for the same start date instead of correcting one.

**4.** Belongs in a service harness with the real guards. The repository lab cannot substitute for it.

**5.** The unique index guarantees at most one row for the identity. The attributes end as whichever
write committed last; the loser of an upsert race may also receive a unique-constraint error. Both
successful calls log `country_rule.created`.

**6.** It stays 2026-12-31. `effectiveTo: data.effectiveTo` (`complianceRepository.ts:94`) is `undefined`,
which Prisma ignores.

**7.** `x-user-id`, `x-user-email`, `x-user-name` (any values), `x-platform-role: PLATFORM_ADMIN`,
`x-tenant-id: tenant_victim01`; `x-tenant-memberships` can be omitted (`session.ts:17` returns `[]`).
`buildRequestContext` sees no membership but `platformOverride` is true (`request-context.ts:34-36`), and
`PLATFORM_ADMIN` holds every permission (`permissions.ts:37`). With a valid body (`tenantId:
"tenant_victim01"`), the route returns 201.

**8.** Two. The scan only looks for `OPEN` tasks with the same title (`jobService.ts:46-49`, check at
line 55); a `BLOCKED` task is invisible to it, so it creates another.

## Review rubric for the upsert patch

One point each: uses `upsert`; exact generated composite selector; tenant in create from the resolved
scope; update limited to mutable fields; limitations recorded (no live database, audit naming, cannot
clear `effectiveTo`). Compare with the snapshot to confirm no unrelated method changed.

A false-positive review praises the method name without reading the body. A false-negative review
demands route tests for a repository-only correction. The appropriate evidence is the four
actual-source tests plus a plan for a Prisma integration test.

## Senior-review findings

1. **Header-forged platform admin** — `src/lib/auth/session.ts:43-45` accepts `x-platform-role` from the
   client; `src/lib/auth/request-context.ts:34` grants cross-tenant access to `PLATFORM_ADMIN`/`SUPPORT`;
   `permissions.ts:37` gives `PLATFORM_ADMIN` everything. Any caller can read or write any tenant. The
   comment at `session.ts:44` acknowledges it; nothing enforces it.
2. **Client-asserted roles** — `x-tenant-memberships` is also client-supplied JSON
   (`session.ts:16-37`); a caller can claim `TENANT_ADMIN` in any tenant id it names.
3. **Audit says "created" for updates** — `complianceService.ts:179`; metadata omits the old and new
   `ruleValue` (lines 182-185).
4. **Read-then-update without a predicate** — `updateTaskStatus` reads with tenant scope
   (`complianceRepository.ts:55-60`) and updates by `id` only (lines 62-68). Two concurrent status changes
   both pass `assertTransitionAllowed` against the same old status; the second silently overwrites the
   first (for example, `DONE` then `WAIVED`). The same read-then-`where: { id }` shape appears in
   `compensationRepository.ts:71`, `contractRepository.ts:73`, `documentRepository.ts:60`,
   `onboardingRepository.ts:57`, and `workerRepository.ts:51` and `:119`.
5. **Scan dedupe misses non-`OPEN` tasks** — `jobService.ts:46-49`, `55`, `66`. Also, scan-created tasks
   are `OPEN` with a `blockedReason` set (`complianceRepository.ts:24` forces `OPEN`), an inconsistent pair.
6. **Job runs can be left `RUNNING`** — `startRun` at `jobService.ts:38` has no matching `finishRun` on the
   error path; any thrown error leaves the run record `RUNNING` (`backgroundJobRepository.ts` sets
   `RUNNING` in `startRun`).
7. **Stale blocked reason** — moving a task `BLOCKED -> OPEN` keeps `existing.blockedReason`
   (`complianceService.ts:128`), so an open task still displays why it was blocked.
8. **Active rules are not date-filtered** — `listActiveRules` (`complianceRepository.ts:100-113`) returns
   expired versions as long as `isActive` is true.
9. **Concurrent scans duplicate tasks** — the check-then-create in `jobService.ts:46-75` is not
   transactional and there is no unique key on `(tenantId, workerId, title, status)`.
10. **Test blind spots** — no tests for country rules, `updateTaskStatus`, the platform override, or
    header forgery.
11. **The viewer-403 route test likely cannot pass as written** — `src/app/api/workers/route.test.ts:8-15`
    replaces `createWorker` with `vi.fn()`, but the permission check lives inside the real `createWorker`
    (`workerService.ts:66`) and the route (`route.ts:32-40`) has none. By reading, the handler returns 201.
    Not run here; confirm with `npm test`.
12. **Contract activation bypasses the worker state machine** — `contractService.ts:136` calls
    `workerRepository.setStatus(..., "ACTIVE")` directly, so a `TERMINATED` worker (terminal per
    `workerService.ts:23`) can be reactivated.
