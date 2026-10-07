# Domain Model

```mermaid
erDiagram
  Tenant ||--o{ Membership : has
  User ||--o{ Membership : joins
  Tenant ||--o{ WorkerProfile : owns
  WorkerProfile ||--o{ OnboardingCase : has
  WorkerProfile ||--o{ Contract : has
  WorkerProfile ||--o{ CompensationChange : has
  WorkerProfile ||--o{ ComplianceTask : has
  WorkerProfile ||--o{ Document : has
  Tenant ||--o{ CountryRule : owns
  Tenant ||--o{ AuditEvent : records
  Tenant ||--o{ BackgroundJobRun : records
```

Entity ownership:
- `Tenant`
  - Schema: `prisma/schema.prisma` (`model Tenant`)
  - Primary service owner: `src/services/dashboardService.ts` for tenant-scoped reporting and `src/server/container.ts` for wiring tenant-aware services
- `User` and `Membership`
  - Schema: `prisma/schema.prisma` (`model User`, `model Membership`)
  - Primary service owner: `src/lib/auth/session.ts` and `src/lib/auth/request-context.ts` for session and membership interpretation
- `WorkerProfile`
  - Schema: `prisma/schema.prisma` (`model WorkerProfile`)
  - Primary service owner: `src/services/workerService.ts`
- `OnboardingCase`
  - Schema: `prisma/schema.prisma` (`model OnboardingCase`)
  - Primary service owner: `src/services/onboardingService.ts`
- `Contract`
  - Schema: `prisma/schema.prisma` (`model Contract`)
  - Primary service owner: `src/services/contractService.ts`
- `CompensationChange`
  - Schema: `prisma/schema.prisma` (`model CompensationChange`)
  - Primary service owner: `src/services/compensationService.ts`
- `ComplianceTask`
  - Schema: `prisma/schema.prisma` (`model ComplianceTask`)
  - Primary service owner: `src/services/complianceService.ts`
- `CountryRule`
  - Schema: `prisma/schema.prisma` (`model CountryRule`)
  - Primary service owner: `src/services/complianceService.ts`
- `Document`
  - Schema: `prisma/schema.prisma` (`model Document`)
  - Primary service owner: `src/services/documentService.ts`
- `AuditEvent`
  - Schema: `prisma/schema.prisma` (`model AuditEvent`)
  - Primary service owner: `src/repositories/prisma/auditRepository.ts`
- `BackgroundJobRun`
  - Schema: `prisma/schema.prisma` (`model BackgroundJobRun`)
  - Primary service owner: `src/services/jobService.ts`

Why the model is shaped this way:
- Tenant-owned operational tables all carry `tenantId`, which makes every repository query explicitly scannable for isolation.
- Workflow entities use status enums so the service layer can enforce state transitions instead of treating state as free-form text.
- Audit and background-job tables are separate because they need different retention and retrieval patterns from operational records.

## Status machines and where they are enforced

| Entity | Transition map | Enforced in |
|---|---|---|
| WorkerProfile | DRAFT -> ACTIVE/TERMINATED; ACTIVE <-> ON_LEAVE; any -> TERMINATED; TERMINATED terminal | `src/services/workerService.ts:19-24`, checked at `:158-163` |
| OnboardingCase | NOT_STARTED -> IN_PROGRESS -> READY_FOR_REVIEW -> APPROVED -> COMPLETED; REJECTED from the first three | `src/services/onboardingService.ts:21-28` |
| Contract | DRAFT -> PENDING_SIGNATURE -> ACTIVE -> ENDED; CANCELLED from the first two | `src/services/contractService.ts:23-29` |
| ComplianceTask | OPEN <-> BLOCKED; OPEN/BLOCKED -> DONE/WAIVED (terminal) | `src/services/complianceService.ts:21-26` |
| BackgroundJobRun | free-form string (`RUNNING`, `SUCCEEDED`) | `schema.prisma:301` declares `status String`, not an enum |

One cross-entity write bypasses a map: contract activation calls
`workerRepository.setStatus(..., "ACTIVE")` directly (`contractService.ts:136`), not
`workerService.changeWorkerStatus`. A `TERMINATED` worker (terminal in `workerService.ts:23`) becomes
`ACTIVE` again if one of their contracts is activated.

## Uniqueness

- `Membership @@unique([tenantId, userId])` (`schema.prisma:123`).
- `WorkerProfile @@unique([tenantId, employeeNumber])` (`:153`). Work email has **no** unique constraint;
  `createWorker` checks it with a read before insert (`workerService.ts:72-79`), which two concurrent
  requests can both pass.
- `CountryRule @@unique([tenantId, countryCode, ruleKey, effectiveFrom])` (`:254`) — the key behind
  the upsert taught in `astraupskill/`.
- Nothing prevents two `ACTIVE` contracts for one worker, or duplicate compliance tasks with the same title.

**Exercise — Goal:** find a bypassed invariant. **Check:** starting from a `TERMINATED` worker with a
`PENDING_SIGNATURE` contract and an `APPROVED` onboarding case, list each line executed by
`changeContractStatus(..., "ACTIVE")` and state the worker's final status (`ACTIVE`).
