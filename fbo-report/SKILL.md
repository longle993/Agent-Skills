---
name: fbo-report
description: Create, modify, or review standalone FastBusiness/FBO reports (báo cáo độc lập), including ASPX, Report Filter Processing, Report Grid, SQL Server stored procedures, Report XML, and Excel or Crystal print templates. Route catalog CRUD, transactional vouchers, voucher printing, and generic reporting elsewhere.
---

# Báo cáo FastBusiness/FBO

Dùng cho luồng đọc dữ liệu qua Filter → Processing → Grid và mẫu in của báo cáo. Filter báo cáo dùng phần tử `<dir type="Report">` trong thư mục `Filter`. Báo cáo không có controller nhập liệu trong thư mục `Dir`. Phân biệt theo nghiệp vụ và nguồn dữ liệu, vì cả báo cáo lẫn chứng từ đều có thể có Grid hoặc mẫu in.

1. Xác định yêu cầu là tạo, sửa hay review. Đọc hướng dẫn checkout đích. Với báo cáo mới, làm rõ nguồn dữ liệu, điều kiện lọc, cột, công thức tổng hợp, quyền và đầu ra cần dùng. Với sửa hẹp, chỉ truy vết phần liên kết bị tác động, chẳng hạn cột đã có trong dataset hay cần chỉnh Store.
2. Mở [hướng dẫn ASPX, Filter và Grid](references/report-routing.md). Ưu tiên SPEC trong `spec/` hoặc `specs/` của checkout đích nếu áp dụng. Khi checkout thiếu tài liệu, dùng [index FBO dùng chung](../spec/00_INDEX.md) và SPEC tương ứng trong thư mục `spec/` của `FBO-Skills`. Đọc overview cho luồng mới hoặc chưa rõ, chọn SPEC theo phần cần sửa và đối chiếu một báo cáo gần nhất. Giải quyết khác biệt theo yêu cầu, hành vi FBO trong SPEC và cách áp dụng của dự án.
3. Khi sửa hoặc tạo Store, hoặc thay SQL trong `Processing`, dùng [quy tắc SQL và xác nhận](references/report-store.md). So khớp tham số, thứ tự result set và quyền dữ liệu. Có thể soạn script để người dùng tự chạy. Chỉ áp dụng DDL khi người dùng xác nhận script hiện hành, chọn skill chạy và xác nhận kết nối đến đúng cơ sở dữ liệu đích.
4. Với mẫu in và bước kiểm cuối, dùng [mẫu in và kiểm tra](references/report-print-validation.md). Sau khi hoàn tất thay đổi, format XML đã tạo hoặc sửa và SQL liên quan trước khi kiểm diff. Giữ phạm vi đã giao, nêu dependency cần chỉnh trước khi mở rộng.

Báo file, Store và mẫu in đã xử lý, SPEC hoặc báo cáo tham chiếu, trạng thái SQL, phần đã kiểm tĩnh và phần cần runtime FBO. Khi thiếu dự án đích hoặc schema, nêu dữ kiện còn thiếu. Store khung chỉ là bản nháp khi người dùng cần.
