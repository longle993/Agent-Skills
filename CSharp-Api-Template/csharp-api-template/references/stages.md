# Stage rules for QuanLyThieuNhi APIs

Paths in source references are relative to the repository root. **Required** rules guard correctness. **Flexible** choices follow the endpoint and nearby code. **Conditional** rules apply when their stated trigger is present.

## 1. Contract and reference endpoint

- **Required:** Identify the route, verb, parameter names and sources, response shape, success status, expected errors, and authorization. Check the method and route against existing actions for overlap. For an existing endpoint, look at callers, metadata, and the implementation before changing any of these.
- **Flexible:** Choose the request and response DTO names and granularity for a new contract. Expose only fields the caller needs.
- **Conditional:** For repeatable writes, define the outcome of a second identical request and identify side effects that could repeat. For schema changes, consider existing rows and compatibility with callers.
- **Read:** `QuanLyThieuNhi/Controllers/GiaoLyVienController.cs` for business actions, `LopController.cs` in the same directory for local response mapping, and `AuthController.cs` for Identity.

## 2. API and HTTP

- **Required:** In a new standard business endpoint, use `BaseController` and `IApiRequest` for a no-result request or `IApiRequest<T>` for a result. Place HTTP request types in the API project. `ToRequest()` maps input to the matching Application command/query. Verify that the route token, `[FromRoute]` name, body shape, and query source match the action. For mixed inputs, check actual model binding and confirm a body ID cannot override the target selected by the route.
- **Required:** Make the declared and actual status and body agree. Verify binding failures from `Program.cs`, and domain or application exception mapping in `ApiExceptionHandler`. Keep the error schema consistent with the selected path. Handle malformed route values separately from well-formed values that fail validation or match no resource.
- **Flexible:** Use the appropriate `Handler` overload for `200` with data, `201` with an ID and location, or `204` with an empty body. Use explicit mapping for a typed outcome when the HTTP contract needs multiple branches. Existing endpoints may use direct `SendAsync` or Identity services.
- **Conditional:** For `201`, check the target action and route-values object against the GET route and verify the returned URL resolves to the created record for an authorized caller.
- **Read:** `QuanLyThieuNhi/Controllers/BaseController.cs`, `QuanLyThieuNhi/Models/Interfaces/IApiRequest.cs`, `QuanLyThieuNhi/Models/Requests/`, `QuanLyThieuNhi/Program.cs`, and `QuanLyThieuNhi/Middleware/ApiExceptionHandler.cs`.

## 3. Authentication and authorization

- **Required:** Derive the action policy from the use case. Check both authentication and permission to act, including target-record scope if ownership or another relationship limits access. Check the actual challenge and forbid responses for the configured scheme. Only expect an `ApiResult` envelope where that path produces one.
- **Flexible:** Use the applicable existing mechanism, such as authenticated access, the active admin policy, or `[Permission]`. Explicit anonymous access and `allowActiveAdmin` require a corresponding contract.
- **Conditional:** When introducing a permission, verify that the function and action IDs, association, policy requirement, grant, and active state align. Add seed changes only when the application must provision new permission data.
- **Read:** `QuanLyThieuNhi/Authorization/`, `QuanLyThieuNhi.Infrastructure/Authorization/`, `QuanLyThieuNhi.Persistence/Services/PermissionService.cs`, and `QuanLyThieuNhi.Persistence/Seed/AuthorizationSeeder.cs`.

## 4. Application and validation

- **Required:** Trace the type chain from `IApiRequest<T>` or `IApiRequest` to `IRequest<T>` or `IRequest`, the handler, and the response. Use an Application interface for persistence dependencies. Keep queries read-only and forward `CancellationToken` to supported async operations.
- **Required:** Place reusable input rules in the appropriate FluentValidation validator when they must apply to all MediatR callers. Check the validator target type and assembly discovery. Distinguish conversion and required-body checks from validly parsed but inadmissible values, such as `Guid.Empty`, an unsupported enum value, an overlong field, or an invalid field combination.
- **Flexible:** Match nearby commands and queries for file placement and handler visibility. Use the handler/service for checks that depend on current data. Align validation limits with the effective storage schema.
- **Conditional:** `ValidationBehaviors` currently calls synchronous `Validate()`. Use the handler/service for a required async data check with the current pipeline. A task that intentionally adopts async validator rules must update and verify that pipeline.
- **Read:** `QuanLyThieuNhi.Application/DependencyInjection.cs`, `QuanLyThieuNhi.Application/Common/Behaviors/ValidationBehaviors.cs`, `QuanLyThieuNhi.Application/Commands/GiaoLyVienCommand/`, and `QuanLyThieuNhi.Application/Queries/GiaoLyVien/`.

## 5. Domain

- **Required:** Check which values the caller can set and which are controlled by the application. Verify any invariant or allowed state transition before writing. Preserve fields outside the use case and retain creation metadata on updates.
- **Required:** Every successful update of a record with an `UpdatedAt` column must persist a fresh server-side UTC timestamp. Apply this to full, partial, and bulk updates, including requests that submit the same business values. Keep `CreatedAt` unchanged. A rejected update must leave the stored timestamp unchanged.
- **Flexible:** Keep simple orchestration in the handler and use the existing domain model. Place invariants shared by multiple use cases where callers cannot accidentally bypass them. Reuse domain base types when their semantics fit.
- **Conditional:** Add a new entity, enum, or state transition when required by the use case. Check how existing data and callers interpret the change.
- **Read:** `QuanLyThieuNhi.Domain/Entities/`, `QuanLyThieuNhi.Domain/Enums/`, and `QuanLyThieuNhi.Domain/Exceptions/`.

## 6. Persistence and infrastructure

- **Required:** Trace the actual save boundary. The standard business write coordinates changes through the service and commits via `IUnitOfWork`; flows using existing Identity APIs may have their own save path. Verify the entity is tracked for an update that relies on tracking and that the service and unit of work share the intended scoped context.
- **Required:** Write `UpdatedAt` in the same persistence operation as the update. Include it explicitly in any bulk or direct SQL update that bypasses tracked entities.
- **Required:** When touching mapping, check `AppDbContext.OnModelCreating` and the effective EF model. A configuration class alone does not apply the mapping. When adding service wiring, verify registrations through the API installer and the Application, Infrastructure, and Persistence registrations.
- **Flexible:** Reuse service and query shapes that meet the use case. Project read-only results or use no tracking where it helps and preserves behavior.
- **Conditional:** When uniqueness is required under concurrent requests, define the real business key and enforce it in SQL Server. Check how collation, normalization, and null values affect equality on existing rows. A preliminary `AnyAsync` check only improves the early response. Translate the specific expected constraint failure to conflict, while other storage failures retain their normal path.
- **Conditional:** For multistep or competing writes, verify all-or-nothing behavior, retry semantics, and how the use case reports concurrency conflicts. When schema changes, check the migration and snapshot, the behavior for existing rows, and any backfill or duplicate resolution needed before enforcing constraints.
- **Read:** `QuanLyThieuNhi.Persistence/AppDbContext.cs`, `QuanLyThieuNhi.Persistence/DependencyInjection.cs`, `QuanLyThieuNhi.Persistence/Configurations/`, `QuanLyThieuNhi.Persistence/Migrations/`, and `QuanLyThieuNhi.Infrastructure/DependencyInjection.cs`.

## 7. Cross-layer verification

- **Required:** Review the diff and trace binding, policy, validation, handler, any DB operation, and response. Run the relevant build and available checks. Distinguish compile evidence from runtime evidence and report existing failures or unavailable infrastructure.
- **Required:** For an update to a record with `UpdatedAt`, write the regression test before implementation. Start from a known prior timestamp and reload from storage after the operation. Assert that a successful update refreshes `UpdatedAt` and preserves `CreatedAt`. Cover a repeated same-value request and verify that a rejected update leaves stored data and timestamps unchanged. Use a controlled clock when available and account for storage precision.
- **Flexible:** Choose representative cases based on the changed feature. Check HTTP behavior through an endpoint when the change is in binding, authorization, or the response.
- **Conditional:** When correctness depends on SQL constraints, concurrency, or migration of existing rows, verify against SQL Server in an appropriate test environment. Report any remaining unverified behavior.

| Scenario | Observable checks |
|---|---|
| GET by ID | Correct route binding, DTO on success, `404` when absent, no writes, relevant auth outcomes. |
| POST create | Valid body, missing or invalid body, `201` with working `Location`, conflict if the use case defines one. |
| PUT with route and body | Route selects the target, body changes only allowed fields, denied callers cannot write, success `204` has no body, and a repeated valid update still persists a fresh `UpdatedAt`. |
| Assign account | Existing association, missing account or target, conflicting link, relevant permission, and concurrent writes where applicable. |
| Identity login or existing API | Existing auth/response behavior and caller compatibility. |

## Reference example caveats

Use the `GiaoLyVien` flow as a pattern and recheck source before copying it. At authoring time, the controller's GET action referenced a different request name than the declaration, the update request referenced a DTO missing from the working tree, and the `GiaoLyVien` and `Lop` EF configuration classes were not applied by `AppDbContext`. Treat these as baseline observations to recheck, never as additional fixes in an unrelated task.
