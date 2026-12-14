# Roslyn analyzers

Dùng analyzer tích hợp trong .NET SDK cho project SDK-style. Các rule chất lượng mã `CAxxxx` đã được bật theo mặc định khi target .NET 5 trở lên. `Microsoft.NET.Sdk.Web` cung cấp thêm analyzer cho ASP.NET Core ở project API. [Phân tích mã .NET](https://learn.microsoft.com/dotnet/fundamentals/code-analysis/overview) · [ASP.NET Core Web SDK](https://learn.microsoft.com/aspnet/core/razor-pages/web-sdk)

## Thiết lập cho solution

Kiểm tra `global.json`, `.editorconfig`, `Directory.Build.props` và các `.csproj` của repo đích. Chạy `dotnet --version` từ thư mục solution và dùng cùng phiên bản SDK ở máy phát triển và CI. Với solution mới, có thể tạo `global.json` để chọn SDK. [Chọn SDK bằng `global.json`](https://learn.microsoft.com/dotnet/core/tools/global-json)

Thêm hoặc hợp nhất các thuộc tính sau vào `Directory.Build.props` tại thư mục cha chung của API, Application, Domain và Infrastructure. MSBuild tìm file gần nhất theo thư mục của từng `.csproj`. Nếu có `Directory.Build.props` ở thư mục con, kiểm tra cách file đó import cấu hình cha. [MSBuild theo thư mục](https://learn.microsoft.com/visualstudio/msbuild/customize-by-directory)

```xml
<Project>
  <PropertyGroup>
    <EnableNETAnalyzers>true</EnableNETAnalyzers>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
  </PropertyGroup>
</Project>
```

`EnableNETAnalyzers` bật rõ analyzer tích hợp của SDK. `EnforceCodeStyleInBuild` bật kiểm tra các rule `IDExxxx` có hỗ trợ build. Khi chỉ cần rule chất lượng mã, có thể bỏ `EnforceCodeStyleInBuild`. [Thuộc tính phân tích mã của .NET SDK](https://learn.microsoft.com/dotnet/core/project-sdk/msbuild-props#code-analysis-properties)

Thêm mức độ cho từng rule vào `.editorconfig`. Với file mới ở thư mục gốc, dùng `root = true` để EditorConfig dừng tìm cấu hình ở thư mục cha. Với file có sẵn, hợp nhất vào section C# phù hợp.

```ini
root = true

[*.cs]
dotnet_diagnostic.CA2016.severity = warning
dotnet_diagnostic.CA2254.severity = warning
```

- `CA2016` nhắc chuyển tiếp `CancellationToken` khi phương thức được gọi có thể nhận token. Áp dụng cho luồng từ endpoint qua handler tới thao tác dữ liệu. [CA2016](https://learn.microsoft.com/dotnet/fundamentals/code-analysis/quality-rules/ca2016)
- `CA2254` kiểm tra message template ở lời gọi `Microsoft.Extensions.Logging`. Với `ILogger` dùng Serilog làm provider, viết `logger.LogWarning("Order {OrderId} was rejected", orderId)` để giữ trường `OrderId` riêng. [CA2254](https://learn.microsoft.com/dotnet/fundamentals/code-analysis/quality-rules/ca2254)

## Kiểm tra ở máy phát triển và CI

Chạy từ thư mục solution, thay `MyApi.slnx` bằng tên file `.slnx` hoặc `.sln` thực tế.

```powershell
dotnet build ./MyApi.slnx --configuration Release --no-incremental
```

Để kiểm tra cấu hình mới, tạm thêm phương thức sau vào một class trong project chịu cấu hình. Build phải báo `CA2016`. Sau đó xóa phương thức và build lại. Giữ bước `dotnet build` cho solution trong CI.

```csharp
static System.Threading.Tasks.Task CheckAnalyzer(System.Threading.CancellationToken ct)
    => System.Threading.Tasks.Task.Delay(1);
```

Với repo đang có code, xem diagnostic hiện tại trước khi tăng mức độ. Khi đã xử lý các vi phạm của một rule cần chặn merge, đổi riêng `dotnet_diagnostic.<ID>.severity` thành `error`. Mức `error` làm cả build local và CI thất bại khi có vi phạm. Kiểm tra chính sách warning hiện có của repo khi thêm rule. [Cấu hình mức độ diagnostic](https://learn.microsoft.com/dotnet/fundamentals/code-analysis/configuration-options#severity-level)

## Quy ước riêng của skill

Dùng project references để kiểm soát chiều phụ thuộc giữa các project. Nếu cần bắt một quy ước riêng ngay khi build, ví dụ truy cập `IQueryable<T>` từ Application, tạo project analyzer riêng dựa trên `DiagnosticAnalyzer`. Phân tích symbol hoặc operation và kiểm thử cả mã vi phạm lẫn mã hợp lệ. [Viết Roslyn analyzer](https://learn.microsoft.com/dotnet/csharp/roslyn-sdk/tutorials/how-to-write-csharp-analyzer-code-fix)

Gắn project analyzer vào `.csproj` cần kiểm tra. Sửa đường dẫn `Include` theo vị trí thực tế của hai project. MSBuild chuyển DLL analyzer cho compiler mà không thêm DLL này làm reference của ứng dụng. [Cấu hình project analyzer](https://github.com/dotnet/runtime/blob/main/docs/coding-guidelines/project-guidelines.md)

```xml
<ItemGroup>
  <ProjectReference Include="../MyApi.Analyzers/MyApi.Analyzers.csproj"
                    OutputItemType="Analyzer"
                    ReferenceOutputAssembly="false" />
</ItemGroup>
```

Kiểm chứng luồng lưu dữ liệu và hành vi endpoint theo [quy trình](../PLAN.md).
