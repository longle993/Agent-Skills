---
name: csharp-api-template
description: Use when adding, changing, planning, or reviewing a C# ASP.NET Core API endpoint in QuanLyThieuNhi, including HTTP contracts, MediatR use cases, authorization, and EF Core persistence.
---

# QuanLyThieuNhi API template

Use the local API conventions and preserve the contract existing callers depend on. Read [the stage rules](references/stages.md) before planning, editing, or reviewing an endpoint. Use the current working tree as evidence and distinguish reference patterns from incomplete code.

## Choose the path

- **New business endpoint** — Follow `BaseController → IApiRequest.ToRequest() → MediatR → Application handler`. When data access is needed, follow `Application interface → Persistence implementation → AppDbContext`. Keep business decisions in the use case and HTTP mapping at the API boundary.
- **Existing endpoint** — Trace the current route, binding, policy, and response first. Keep the local style and caller-visible behavior unless the task requires a change. `LopController` illustrates direct `SendAsync` and action-local error mapping.
- **Identity flow** — Match the existing authentication flow. For example, `AuthController` delegates sign-in to `SignInManager` with its own endpoint contract.

## Implement with TDD

Use Red-Green-Refactor for new API code and behavior changes. First write a focused test for the behavior and run it to confirm it fails for the expected reason. Make the smallest implementation that passes the test, then refactor if needed and rerun the relevant checks.

## Work through the stages

| Stage | Evidence to establish |
|---|---|
| 1. Contract | HTTP verb/path, input sources, caller-visible outcomes, caller and resource scope, and any retry semantics. |
| 2. API | Binding and request mapping line up with MediatR types. Status, body, error envelope, and OpenAPI agree. A create location resolves to the GET route when the response is `201 Created`. |
| 3. Authorization | The selected auth scheme and policy enforce who can act on which resource. Verify relevant allowed and denied outcomes. |
| 4. Application | Handler and applicable validator are discoverable and typed consistently. The use case enforces the right rules and forwards cancellation. |
| 5. Domain | The change respects allowed fields, state transitions, and invariants. Each successful update refreshes `UpdatedAt` for the affected record with that column. |
| 6. Persistence and wiring | The save owner, effective EF model, service registration, and any required storage guarantees match the use case. |
| 7. Verification | Check the affected execution path and report results and limits. Attribute pre-existing failures separately. |

Apply every relevant stage. Use the observable change to decide when additional work applies. A read can reuse an existing interface and needs no save. A model change that affects SQL schema calls for migration review. A new permission calls for checking the matching policy and data.

Before handoff, trace the successful request and each changed failure path from HTTP through the affected layers and back. Record the verification performed and any blocker or unchecked path.
