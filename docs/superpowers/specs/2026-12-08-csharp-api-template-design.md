# Thiết kế lại skill `csharp-api-template`

## Mục tiêu và phạm vi

Chuyển skill dành riêng cho QuanLyThieuNhi thành hướng dẫn xây dựng, sửa và review API C# theo Clean Architecture ở nhiều dự án. Stack gồm ASP.NET Core Minimal API, Serilog, FluentValidation, EF Core, MediatR, JWT Bearer và ASP.NET Core Identity. Từng dự án cố định phiên bản .NET, package và EF Core provider trong cấu hình của dự án.

Hai phương án đã thảo luận là tài liệu có ví dụ xuyên tầng và bộ khởi tạo dự án có thể chạy. Chọn tài liệu kèm ví dụ kiểm chứng được để dùng cùng một skill khi bắt đầu dự án hoặc làm việc trong repo đã có.

## Cấu trúc skill

`SKILL.md` nêu điều kiện sử dụng và dẫn tới bốn spec trong `references/`. `PLAN.md` hướng dẫn ba luồng thêm mới, chỉnh sửa và refactor, gồm cách xác định hợp đồng HTTP và kiểm chứng thay đổi. Chuyển các quy tắc dùng chung trong `references/stages.md` vào spec của lớp sở hữu quy tắc. Tên chức năng nghiệp vụ và danh mục quyền được khởi tạo theo từng dự án.

Mẫu solution có bốn project `API`, `Application`, `Domain` và `Infrastructure`. `Application` tham chiếu `Domain`. `Infrastructure` triển khai interface của `Application` và dùng kiểu `Domain` khi cần. `API` sử dụng `Application` và tham chiếu `Infrastructure` tại nơi cấu hình DI. `Domain` giữ các quy tắc nghiệp vụ độc lập với framework.

## API

- Gom toàn bộ đầu vào HTTP vào `*Request.cs`. Endpoint dùng `[AsParameters]` và request khai báo rõ `[FromRoute]`, `[FromQuery]`, `[FromBody]` hoặc nguồn tương ứng. Handler nhận từ DI và `CancellationToken` là tham số của endpoint. Thân endpoint chỉ gọi `handler.Handler(request, ct)`.
- API chuyển request thành command hoặc query, gửi qua MediatR và ánh xạ kết quả thành DTO cùng status phù hợp. `204` có body rỗng. Route, phân quyền và metadata OpenAPI thuộc API.
- Lấy định danh người thực hiện từ ngữ cảnh đã xác thực hoặc ngữ cảnh hệ thống do server thiết lập. Request đầu vào chỉ nhận dữ liệu nghiệp vụ. Trả các trường theo dõi tạo và sửa khi hợp đồng response yêu cầu.
- Middleware xử lý exception dùng chung tạo `ProblemDetails` với status HTTP tương ứng, `code` ổn định, `traceId` và `errors` khi validation thất bại. Mẫu chuẩn bao gồm `400` cho lỗi binding và lỗi validation với mã riêng, `404` cho tài nguyên thiếu hoặc route không khớp, `409` cho xung đột, `415` cho sai `Content-Type` và `500` với thông báo chung. Khi bật xác thực, chuẩn hóa `401` và `403` cùng các header xác thực cần thiết.
- Cấu hình để lỗi binding đi qua cơ chế tạo lỗi chung và giữ status gốc. Dùng cơ chế xử lý response rỗng cho các lỗi framework như route không khớp. Cấu hình Serilog tại host và gắn `traceId` vào log để đối chiếu với response.
- Cấu hình JWT Bearer để xác thực access token, gồm chữ ký, issuer, audience, thời hạn và trạng thái phiên. Khai báo quyền cho delegate của Minimal API bằng attribute, ví dụ `[Permission(FunctionCodes.Orders, SystemActionCodes.Update, allowAdmin: true)]`. Authorization handler kiểm tra role và quyền hiện hành trước khi gọi endpoint. `allowAdmin` mặc định là `false`. Khi bật, tài khoản Admin đã xác thực và còn hoạt động được truy cập mà không cần quyền được cấp riêng cho cặp chức năng và thao tác. Khi tắt, Admin dùng cùng quy tắc cấp quyền với các role khác.

## Application

- Tổ chức theo module và use case, với command, query, handler và validator tương ứng. FluentValidation chạy qua MediatR pipeline. Handler thực hiện điều phối nghiệp vụ, kiểm tra cần truy cập dữ liệu và truyền `CancellationToken` xuyên suốt.
- Module cung cấp sở hữu `Contracts`, gồm interface và DTO công khai. Module gọi đi qua contract ngay cả khi dùng chung database. Có thể dùng contract nhận danh sách ID khi cần đọc theo lô. MediatR dùng để điều phối use case trong module.
- Application sở hữu các interface truy cập dữ liệu và truyền `Expression<Func<TEntity, bool>>` để chỉ định điều kiện. Với truy vấn danh sách, Application chỉ định lọc, sắp xếp, phân trang và projection.
- Command handler sở hữu lần lưu qua `IUnitOfWork.SaveChangesAsync(ct)` sau khi hoàn tất các bước nghiệp vụ. Repository và các thao tác được điều phối cùng use case chuẩn bị thay đổi cho lần lưu này. Chọn lưu tường minh để đọc được thời điểm lưu trong use case. MediatR pipeline tự lưu là phương án đã xem xét. Transaction tường minh dành cho use case cần nhiều lần lưu trong cùng transaction.
- Cung cấp interface cho định danh người thực hiện và thời gian UTC. Dùng định danh tài khoản cho thao tác đã xác thực và định danh hệ thống được cấu hình cho seed, migration hoặc job chạy tự động.
- Đặt use case tạo tài khoản, đăng nhập và đăng xuất trong module tài khoản. Mặc định, người có quyền quản lý tài khoản mới được tạo user và gán role. Nếu dự án mở tự đăng ký, server quyết định role ban đầu. Logout mặc định chỉ thu hồi phiên hiện tại, gồm refresh token và quyền sử dụng các JWT gắn với phiên đó. Application sở hữu chính sách và dùng interface cho tích hợp với Identity và lưu trữ phiên.

## Domain

- Chứa entity, value object, trạng thái và quy tắc chuyển trạng thái. Ví dụ, entity đơn hàng kiểm tra điều kiện trước khi đổi địa chỉ giao hàng. Application gọi thao tác trên entity và điều phối việc đọc, ghi hoặc giao tiếp với module khác.
- Mọi entity do dự án quản lý và lưu thành bản ghi riêng phải có `Status`, `CreatedAt`, `UpdatedAt`, `CreatedBy` và `UpdatedBy`. Quy tắc bao gồm entity nghiệp vụ, tài khoản và role tùy chỉnh của Identity, bản ghi phiên và các entity phân quyền. Giá trị khởi tạo, trạng thái hợp lệ và các chuyển trạng thái do nghiệp vụ của từng entity quy định.

## Infrastructure

- Triển khai các thao tác dữ liệu dùng chung như `FirstOrDefaultAsync`, `AnyAsync` và đọc danh sách theo đầu vào Application cung cấp. Thực thi truy vấn trong Infrastructure và trả kết quả đã materialize. `DbContext`, `IQueryable`, cấu hình EF và migrations thuộc Infrastructure.
- Repository và `IUnitOfWork` dùng chung `DbContext` theo scope trong ví dụ chuẩn. Dùng khả năng tracking của EF Core khi command cần sửa entity và kiểm tra khả năng dịch biểu thức trên provider thực tế. Application quyết định điều kiện truy vấn và thời điểm lưu.
- Ánh xạ năm trường bắt buộc cho các entity thuộc phạm vi trên. Khi tạo, cặp trường tạo và sửa nhận cùng thời điểm UTC và cùng định danh người thực hiện. Khi ghi cập nhật, giữ `CreatedAt` và `CreatedBy`, cập nhật `UpdatedAt` và `UpdatedBy` trong cùng lần ghi. Dùng chung cơ chế gán các trường ở điểm lưu EF Core cho cả luồng qua `IUnitOfWork` và luồng Identity tự lưu. Khi ghi hàng loạt hoặc dùng SQL trực tiếp, gán tường minh các trường tương ứng trong câu lệnh ghi. Với bản ghi cũ, migration điền dữ liệu theo quy tắc có thể đối chiếu rồi áp ràng buộc bắt buộc. [EF Core interceptors](https://learn.microsoft.com/en-us/ef/core/logging-events-diagnostics/interceptors) · [EF Core ExecuteUpdate](https://learn.microsoft.com/en-us/ef/core/saving/execute-insert-update-delete)
- Dùng ASP.NET Core Identity để lưu tài khoản và role. Thành phần OAuth 2.0/OpenID Connect do dự án chọn phát hành JWT và có thể chạy cùng host. Kiểm tra trạng thái phiên từ kho lưu trữ dùng chung để logout có hiệu lực với JWT còn hạn và refresh token của phiên đó.
- Mô hình phân quyền có `SystemAction`, `Function`, `ActionInFuction`, `Roles` và `Permission`. `ActionInFuction` biểu diễn một cặp chức năng và thao tác. `Roles` là bảng role của Identity. `Permission` biểu diễn việc cấp cặp đó cho một role, với khóa duy nhất `(RoleId, ActionInFuctionId)`. Dùng bảng user–role của Identity để xác định role hiện hành. Khi xét quyền, kiểm tra các bản ghi danh mục, role và grant ở trạng thái hoạt động. `allowAdmin` chỉ bỏ qua yêu cầu có grant. Spec Infrastructure mô tả mapping EF Core và dữ liệu khởi tạo cho các mã dùng trong attribute.

## Ví dụ và tiêu chí nghiệm thu

Đề xuất dùng Orders và Customers xuyên suốt. Một endpoint cập nhật địa chỉ giao hàng minh họa binding route, query và body, gọi một contract của Customers, kiểm tra quy tắc trên entity và lưu một lần. Một đoạn truy vấn danh sách trong cùng module minh họa predicate, projection và phân trang. Ghi phiên bản .NET, package và provider dùng để kiểm chứng ví dụ.

- Agent áp dụng được skill để lập kế hoạch cho dự án mới, thêm endpoint trong repo đang có và refactor giữ hợp đồng HTTP.
- Ví dụ chạy qua luồng thành công, lỗi JSON sai, lỗi validation, không tìm thấy tài nguyên, route không khớp, conflict và lỗi bất ngờ. Kiểm tra `401` và `403` khi có cấu hình xác thực.
- Kiểm chứng query lọc và phân trang thực thi trên provider đã chọn. Kiểm chứng command hợp lệ lưu một lần, ca bị từ chối giữ nguyên dữ liệu và module gọi chỉ dùng contract của module cung cấp.
- Kiểm chứng năm trường sau khi đọc lại bản ghi mới, cập nhật thành công hoặc thất bại, và ghi bằng tác nhân hệ thống. Kiểm tra cập nhật giữ nguyên thông tin tạo. Áp dụng kiểm chứng cho luồng lưu nghiệp vụ, Identity và các cách ghi hàng loạt mà ví dụ sử dụng.
- Kiểm tra liên kết nội bộ và chiều tham chiếu giữa bốn project trong ví dụ. Từng spec xác định rõ lớp sở hữu mỗi quyết định.
- Kiểm chứng tạo tài khoản, đăng nhập và đăng xuất. Với endpoint dùng attribute, kiểm tra JWT hợp lệ, role có quyền, role thiếu quyền và Admin ở cả hai giá trị `allowAdmin`.
