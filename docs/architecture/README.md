# Architecture Overview

This project is a Next.js + React + TypeScript learning build for employer-of-record operations. The backend is organized around `prisma/schema.prisma`, `src/repositories/prisma/*.ts`, and `src/services/*.ts`, with `src/app/api/*/route.ts` acting as the thin HTTP boundary. The UI lives in `src/app/(app)/*` and uses React Query hooks from `src/hooks/*.ts` to talk to the API.

Top-level structure:
- `prisma/schema.prisma` defines the tenant-owned data model and workflow enums.
- `src/lib/auth/*` holds session parsing, tenant context, and permission guards.
- `src/lib/validation/*` holds the Zod schemas that reject bad input before service logic runs.
- `src/repositories/prisma/*` owns database access and tenant-scoped query shapes.
- `src/services/*` owns business logic, transition rules, duplicate checks, and audit writes.
- `src/app/api/*/route.ts` authenticates, validates, and delegates to services.
- `src/hooks/*` owns the browser-side request flow with React Query.
- `src/app/(app)/*` owns the visible screens that exercise the routes.

Why this layout matters:
- A junior engineer can follow one request from page to hook to route to service to repository without guessing where logic lives.
- A mid-level engineer should notice that write rules are not hidden in the UI.
- A senior engineer should notice that tenant scoping is repeated at the service and repository boundaries, which is deliberate defense in depth.
- A senior engineer should also notice that both layers trust a tenant context built from client-supplied
  headers (`src/lib/auth/session.ts:39-56`); see `auth-and-permissions.md`.

## How the pieces are wired

- Every route module calls `createAppContainer()` once at module load (for example
  `src/app/api/country-rules/route.ts:14`). `src/server/container.ts:26-84` builds eight repositories
  over one `PrismaClient` and eight services from them.
- `src/lib/db/prisma.ts:12-22` caches the client on `globalThis` outside production so hot reload does
  not open new connection pools.
- Services are factory functions that take repositories as arguments, which is what lets the Vitest
  service tests pass hand-made mocks.
- Error mapping is split across two helpers: `validationErrorResponse` turns a `ZodError` into 400
  (`src/lib/http/validation.ts:10-25`), and `routeErrorResponse` turns an `AppError` into its status code
  and everything else into 500 (`src/lib/http/route-error.ts:10-32`). `TransitionError` maps to 422
  (`src/lib/errors.ts:50-54`).
- There is no transaction anywhere in the service layer. Multi-write operations such as contract activation
  (contract update, then worker status, then audit — `src/services/contractService.ts:124-150`) are
  separate statements.

## Exercise

**Goal:** Confirm the "thin route" claim.
**Check:** Open `src/app/api/compliance/tasks/[complianceTaskId]/route.ts`. Lines 18-26 should be the
entire handler body: build context, read JSON, parse with Zod, call one service method, return JSON.
Note one inconsistency: `src/app/api/jobs/compliance-scan/route.ts:21` calls only `routeErrorResponse`,
because that route parses no body.
