# Kế hoạch triển khai skill `csharp-api-template`

> Agent triển khai dùng `superpowers:subagent-driven-development` hoặc `superpowers:executing-plans`. Dùng các ô kiểm để theo dõi từng bước.

**Mục tiêu** — Chuyển skill hiện tại thành hướng dẫn dùng chung để thiết kế, triển khai và review API C# theo Clean Architecture.

**Kiến trúc** — `SKILL.md` dẫn tới bốn spec cho `API`, `Application`, `Domain` và `Infrastructure`. Một ví dụ Orders–Customers minh họa luồng HTTP, giao tiếp qua contract, truy cập EF Core và phân quyền theo action. `PLAN.md` giữ quy trình áp dụng khi khởi tạo dự án, thêm chức năng, chỉnh sửa hoặc refactor.

**Stack** — ASP.NET Core Minimal API, Serilog, FluentValidation, EF Core, MediatR, JWT Bearer và ASP.NET Core Identity.

**Thiết kế** — [Thiết kế lại skill `csharp-api-template`](../specs/2026-12-08-csharp-api-template-design.md).

**Trạng thái** — Đã duyệt và triển khai ngày 09/12/2026.

## Ràng buộc chung

- Dùng phiên bản .NET, package, EF Core provider và thành phần OAuth 2.0/OpenID Connect theo cấu hình từng dự án. Ghi cấu hình dùng để kiểm chứng ví dụ.
- Tất cả đầu vào HTTP thuộc `*Request.cs`. Thân route handler gọi `handler.Handler(request, ct)`. Đăng ký DI, quản lý status, `ProblemDetails` và authorization policy thuộc API.
- Điều phối và quyết định truy vấn thuộc Application. Domain bảo vệ bất biến. Infrastructure thực thi thao tác qua interface của Application. Module khác chỉ truy cập qua `Contracts`.
- Command nghiệp vụ gọi `IUnitOfWork.SaveChangesAsync(ct)` tường minh sau khi hoàn tất. Ví dụ chuẩn dùng một `DbContext` theo scope cho repository và unit of work.
- Mọi entity do dự án quản lý và lưu thành bản ghi riêng có `Status`, `CreatedAt`, `UpdatedAt`, `CreatedBy` và `UpdatedBy`. Lưu ngày giờ theo UTC và lấy định danh người thực hiện từ server.
- Tài liệu kèm ví dụ xuyên tầng là nội dung phát hành của skill. Dùng project tạm để kiểm chứng các đoạn C# và giữ ví dụ phù hợp với bốn spec.

## File thực hiện

| File trong `CSharp-Api-Template/csharp-api-template/` | Trách nhiệm |
| --- | --- |
| `SKILL.md` | Điều kiện kích hoạt, lộ trình đọc và kiểm tra bắt buộc |
| `PLAN.md` | Quy trình khởi tạo, thêm mới, chỉnh sửa, refactor và review |
| `references/api.md` | Endpoint, request binding, handler, `ProblemDetails`, Serilog, JWT và permission attribute |
| `references/application.md` | Module, MediatR, FluentValidation, contract, interface và nơi quyết định lưu |
| `references/domain.md` | Bất biến, entity, trạng thái và các trường theo dõi tạo, sửa |
| `references/infrastructure.md` | EF Core, triển khai interface, Identity, phiên, schema phân quyền và thiết lập thông tin tạo, sửa khi lưu |
| `references/stages.md` | Chuyển nội dung dùng chung vào bốn spec và cập nhật các liên kết đến file cũ |

## Các trường hợp cần kiểm tra khi review

- Lỗi binding xảy ra trước handler, gồm JSON sai hoặc sai `Content-Type`. API vẫn giữ đúng `400` hoặc `415` và mã lỗi tương ứng. Kiểm tra trong bước 3.
- Lời gọi lồng qua module khác có thể dẫn đến lưu sớm hoặc đọc entity của module khác. Chỉ command ngoài cùng lưu và qua contract để giao tiếp. Kiểm tra trong bước 2.
- Nếu tạo tài khoản thành công nhưng gán role thất bại, giao dịch tạo tài khoản mặc định được rollback. Kiểm tra trong bước 4.
- Thu hồi role hoặc logout sau lúc phát JWT phải có hiệu lực khi nhận request tiếp theo. Kiểm tra trong bước 4.
- Admin chỉ bỏ qua quyền được cấp riêng khi thuộc role Admin hiện hành, tài khoản hoạt động và endpoint bật `allowAdmin`. Một cặp chức năng–thao tác chưa được đăng ký bị từ chối. Kiểm tra trong bước 4.
- Luồng Identity tự lưu, seed và lệnh cập nhật hàng loạt có thể đi qua điểm ghi khác command nghiệp vụ. Các đường ghi được hỗ trợ đều điền đúng người và thời điểm tạo, sửa. Kiểm tra trong bước 2 và bước 4.

## Bước 1 · Cập nhật điểm vào và quy trình skill

- [x] Chạy ba tình huống đối chiếu với skill cũ bằng `writing-skills`. Dùng tình huống dựng dự án Minimal API mới, thêm endpoint vào repo đã có và refactor một endpoint giữ nguyên hợp đồng. Ghi lại phần hướng dẫn cũ khiến agent chọn `BaseController`, `Persistence` riêng hoặc tên dự án cụ thể.
- [x] Sửa frontmatter và nội dung `SKILL.md` theo hướng dẫn discovery của `writing-skills`. Giữ tên `csharp-api-template`. Đưa vai trò và chiều phụ thuộc của bốn project vào mục lục và dẫn tới bốn spec.
- [x] Sửa `PLAN.md` để xác định repo đích, phiên bản, mẫu gần nhất, hợp đồng HTTP, quyền và kiểm chứng. Với dự án mới, hướng dẫn thứ tự tạo bốn project, thêm project reference, cấu hình DI trong `Program.cs` và áp dụng migration ban đầu. Giữ TDD cho thay đổi hành vi, mốc xác nhận cho refactor và yêu cầu đọc `.csproj` trước khi dùng API phụ thuộc phiên bản.
- [x] Sau khi hoàn thành bốn spec, tìm toàn workspace bằng `rg -n --hidden -g '!**/.git/**' 'references/stages\.md' .`. Chuyển các liên kết còn dùng trong phạm vi skill, xử lý `stages.md` sau khi nội dung đã có chỗ mới và kiểm tra lại các đường dẫn Markdown.

## Bước 2 · Viết spec Application, Domain và phần EF Core

- [x] Trong `references/application.md`, định nghĩa sơ đồ `Modules/Orders` và `Modules/Customers/Contracts`, với `ICustomerQueries.GetOrderEligibilityAsync(customerId, ct)` trả DTO công khai. `UpdateOrderCommandHandler` gọi contract, điều phối hành vi trên `Order` và gọi `IUnitOfWork.SaveChangesAsync(ct)` một lần. Mô tả FluentValidation qua MediatR pipeline và chuyển tiếp token hủy.
- [x] Trong `references/domain.md`, minh họa `Order.ChangeShippingAddress(...)` bảo vệ trạng thái đơn hàng. Dùng cùng quy tắc trong toàn bộ ví dụ, chẳng hạn đơn đã hủy từ chối đổi địa chỉ.
- [x] Quy định năm trường bắt buộc trong spec Domain, gồm trạng thái khởi tạo và chuyển trạng thái theo entity. Trong spec Application, định nghĩa interface lấy định danh người thực hiện và thời gian UTC. Mô tả ánh xạ từ ngữ cảnh xác thực và định danh hệ thống cho seed, migration hoặc job.
- [x] Trong `references/application.md` và `references/infrastructure.md`, thống nhất `FirstOrDefaultAsync(predicate, ct)`, `AnyAsync(predicate, ct)` và một thao tác đọc trang nhận predicate, sort, projection, offset và limit. Dùng expression tree cho điều kiện và projection. Ví dụ đọc trang sắp xếp theo khóa duy nhất để kết quả ổn định. Infrastructure thực thi trên server, materialize kết quả và giữ `DbContext` cùng `IQueryable` trong lớp này.
- [x] Ghi rõ cách đọc entity có tracking để cập nhật, đọc projection chỉ đọc và dùng chung scoped context với `IUnitOfWork`. Bắt đầu kiểm chứng với một command bị Domain từ chối và một truy vấn phân trang. Sau khi viết ví dụ, xác nhận command bị từ chối giữ nguyên dữ liệu, command hợp lệ chỉ lưu một lần và truy vấn chạy trên EF Core provider đã chọn.
- [x] Trong spec Infrastructure, thiết lập thông tin tạo, sửa tại điểm lưu EF Core dùng chung. Lúc tạo, lưu cả hai cặp với cùng giá trị. Lúc cập nhật, chỉ đổi `UpdatedAt` và `UpdatedBy` cùng thay đổi nghiệp vụ. Với lệnh ghi hàng loạt hoặc SQL trực tiếp đã được sử dụng, điền trường sửa trong chính câu lệnh ghi. Với dữ liệu cũ, chọn nguồn để điền giá trị trước khi áp ràng buộc bắt buộc.
- [x] Đọc lại dữ liệu đã lưu và kiểm tra `Status` ban đầu, UTC, người tạo và người sửa. Dùng tác nhân và mốc thời gian khác nhau cho ca tạo và sửa. Kiểm tra ca bị từ chối giữ nguyên năm trường và ca seed dùng định danh hệ thống.

## Bước 3 · Viết spec API và quy chuẩn lỗi

- [x] Trong `references/api.md`, định nghĩa `UpdateOrderRequest.cs` với `[FromRoute]` cho ID, `[FromQuery]` cho phiên bản mong đợi và `[FromBody]` cho DTO địa chỉ. Route handler dùng `[AsParameters]`, nhận lớp handler qua DI và gọi `handler.Handler(request, ct)`. Handler ánh xạ sang command, chuyển qua MediatR và trả `204` body rỗng cho ca thành công.
- [x] Nối định danh người thực hiện với ngữ cảnh xác thực tại API. Kiểm chứng thông tin tạo, sửa được tính từ ngữ cảnh server ngay cả khi client gửi thêm trường cùng tên trong JSON.
- [x] Viết mẫu `IExceptionHandler` hoặc middleware tương đương theo phiên bản đích. Cấu hình binding sao cho giữ được status gốc, và dùng status code pages cho response lỗi chưa có body. Chốt các mã mẫu `binding_failed`, `validation_failed`, `resource_not_found`, `route_not_found`, `conflict`, `unsupported_media_type`, `server_error`, `unauthenticated` và `forbidden`. Đăng ký Serilog và request logging tại host, rồi ghép `traceId` trong `ProblemDetails` với log. Response `500` dùng thông báo chung. Giữ header xác thực và hợp đồng chuẩn của endpoint giao thức OAuth/OIDC.
- [x] Ghi OpenAPI khai báo nguồn đầu vào, status và body tương ứng. Kiểm chứng request hợp lệ, JSON sai, FluentValidation thất bại, sai `Content-Type`, route thiếu, entity thiếu, phiên bản xung đột và lỗi bất ngờ. Với mỗi response lỗi, kiểm tra cả status HTTP, content type và `code`.

## Bước 4 · Viết spec đăng nhập, tài khoản, logout và phân quyền

- [x] Trong spec API và Application, mô tả tạo tài khoản bằng quyền quản lý tài khoản. Role ban đầu do server chọn hoặc người có thẩm quyền chỉ định. Nếu dự án mở tự đăng ký, giới hạn luồng đó tới role mặc định do server quyết định. Dùng Identity để đăng nhập và thành phần OAuth 2.0/OpenID Connect của dự án để phát hành JWT.
- [x] Trong spec Infrastructure, mô tả lưu tài khoản và role bằng Identity. Ghi ranh giới transaction khi lời gọi tạo user và gán role của Identity tự lưu nhiều lần. Use case tạo tài khoản có gán role hoàn tất cùng nhau trên provider hỗ trợ transaction.
- [x] Ghi cách xác thực chữ ký, issuer, audience, thời hạn và trạng thái phiên của JWT. Logout thu hồi phiên hiện tại cùng refresh token. Kiểm tra trên host tạm rằng access token còn hạn của phiên đã logout trả `401` và phiên khác của cùng user vẫn dùng được.
- [ ] Khi áp dụng vào dự án đích, kiểm tra trực tiếp issuer OAuth 2.0/OpenID Connect cấp JWT và từ chối refresh token sau khi logout. Ví dụ kiểm chứng hiện tại dùng JWT thử nghiệm.
- [x] Trong spec Infrastructure, định nghĩa schema mẫu `Function(Id, Code)`, `SystemAction(Id, Code)`, `ActionInFuction(Id, FunctionId, SystemActionId)`, `Roles(Id, ...)` và `Permission(RoleId, ActionInFuctionId)`. Mã chức năng, mã thao tác, cặp chức năng–thao tác và cặp cấp quyền có ràng buộc duy nhất tương ứng. `Roles` và bảng user–role dùng mô hình Identity. `Permission` là bảng nối cấp quyền. Khởi tạo các mã mẫu bằng migration hoặc seed có thể chạy lại.
- [x] Áp dụng năm trường bắt buộc cho năm entity phân quyền, tài khoản Identity tùy chỉnh và entity phiên. Đăng ký cùng cơ chế gán thông tin tạo, sửa cho context Identity. Kiểm tra bản ghi sau khi tạo tài khoản, đổi role và seed lại.
- [x] Trong spec API, viết `[Permission(FunctionCodes.Orders, SystemActionCodes.Update, allowAdmin: true)]` trên Minimal API delegate. Tùy phiên bản, dùng `IAuthorizationRequirementData` hoặc custom policy provider. Authorization handler kiểm tra cặp mã và tài khoản đang hoạt động, role hiện hành và `Permission` hoạt động qua interface của Application. `allowAdmin` mặc định `false`. Khi `true`, role Admin hiện hành và hoạt động có thể bỏ qua yêu cầu có grant cho cặp mã đang hoạt động.
- [x] Kiểm chứng `401` cho token thiếu, hết hạn hoặc bị thu hồi, `403` cho JWT hợp lệ nhưng thiếu quyền, cho phép role có `Permission`, và Admin với `allowAdmin` lần lượt bật và tắt. Kiểm tra thu hồi quyền và role Admin sau khi phát token, cặp mã chưa đăng ký hoặc bị tắt, tạo tài khoản thiếu quyền và rollback nếu bước gán role thất bại.

## Bước 5 · Kiểm chứng tài liệu và ví dụ xuyên tầng

- [x] Ghép ví dụ Orders–Customers vào bốn project tạm với thứ tự tham chiếu trong thiết kế. Từ thư mục ví dụ, chạy `dotnet build` và xác nhận exit code `0`. Kiểm chứng HTTP và dữ liệu theo các ca ở bước 2–4 bằng test host hoặc client HTTP với database thử nghiệm của provider đã chọn. Ghi phiên bản, provider và kết quả kiểm chứng cạnh ví dụ.
- [x] Chạy lại ba tình huống từ bước 1 với skill mới. Với tình huống thêm endpoint, yêu cầu cả Account và Orders để kiểm tra agent dùng attribute, `Permission`, contract và một lần lưu. Với refactor, kiểm tra đầu ra vẫn đề xuất giữ route, status, schema JSON và policy đang dùng.
- [x] Đọc lại thiết kế và đánh dấu bằng chứng cho từng tiêu chí. Kiểm tra các link từ `SKILL.md` và `PLAN.md`, cả bốn file spec và sự nhất quán của `ActionInFuction`, `Permission`, mã lỗi và chữ ký `Handler(request, ct)`. Kiểm tra `git status --short` theo phạm vi làm việc để chỉ báo cáo thay đổi thuộc skill và tài liệu kế hoạch.
