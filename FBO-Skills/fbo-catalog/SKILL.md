---
name: fbo-catalog
description: Create, modify, or review FastBusiness/FBO catalogs (danh mục dữ liệu nền or cấu hình), including ASPX, Dir, Browse Grid, Filter, Grid Detail, Lookup, Excel import, and proposed SQL Server schemas for new catalogs. Use for catalog work in FBO Web Forms projects. Route business vouchers, standalone reports, and generic MCP or SQL tasks elsewhere.
---

# Danh mục FastBusiness/FBO

Nhận diện danh mục theo nghiệp vụ quản lý dữ liệu nền hoặc cấu hình và module tương tự. Danh mục có thể có nhiều dòng chi tiết. Từ `Grid`, `Filter`, `Detail`, `Excel` hoặc tên thư mục controller riêng lẻ chưa đủ để phân loại.

## Chọn công việc và tài liệu

1. Xác định yêu cầu là tra cứu, review, sửa phần hiện có hay tạo danh mục. Đọc hướng dẫn của checkout đích, giữ phạm vi người dùng giao và bảo toàn thay đổi có sẵn. Với review, trả phát hiện và bằng chứng theo yêu cầu. Với sửa hẹp, vào đúng thành phần và dùng schema, định danh, pattern hiện hữu.
2. Mở [cách chọn SPEC và dựng file](references/catalog-routing.md). Ưu tiên SPEC trong `spec/` hoặc `specs/` của checkout đích nếu áp dụng. Khi checkout thiếu tài liệu, dùng [index FBO dùng chung](../spec/00_INDEX.md) và SPEC tương ứng trong thư mục `spec/` của `FBO-Skills`. Chỉ đọc SPEC liên quan và tìm một module gần nhất. SPEC mô tả hành vi FBO, module mẫu cho biết cách áp dụng tại dự án. Nếu hai nguồn khác nhau, đối chiếu yêu cầu và module cùng ngữ cảnh trước khi hỏi về khác biệt ảnh hưởng đến hành vi.
3. Khi tạo danh mục mới hoặc lập đề xuất SQL cho danh mục, dùng [quy trình schema, tên và xác nhận](references/catalog-schema.md). Với danh mục mới, trình gói tên, đường dẫn và phương án SQL trước khi tạo file. Dùng bảng hiện có nếu yêu cầu đã chỉ định dùng lại. Chỉ chạy DDL khi người dùng xác nhận gói hiện hành, chọn cách chạy qua skill và xác nhận đúng cơ sở dữ liệu đích.
4. Sau khi đủ dữ liệu và qua bước xác nhận nếu áp dụng, dựng hoặc chỉnh đúng thành phần. Format XML đã tạo hoặc sửa sau khi hoàn tất thay đổi, rồi chạy [kiểm tra theo phạm vi](references/catalog-validation.md) và checklist của SPEC liên quan. Dependency bắt buộc ngoài phạm vi cần được nêu trước khi chỉnh.

Khi thiếu SPEC hoặc checkout có mã ứng dụng, ghi rõ phần có thể đề xuất và phần còn thiếu bằng chứng. Kết quả nêu file và bảng liên quan, SPEC và module đã dùng, trạng thái SQL, kiểm tra đã chạy và phần còn cần xác minh.
