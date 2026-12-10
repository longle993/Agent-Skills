---
name: fbo-voucher
description: Create, modify, or review FastBusiness/FBO voucher XML for accounting or HRM (chứng từ kế toán hoặc nhân sự), including master-detail, partition routing, voucher printing, and optional approval or notifications. Prepare and review supporting SQL separately. Use for transactional voucher controllers rather than catalog CRUD or standalone reports.
---

# Chứng từ FastBusiness/FBO

1. Xác định tác vụ tạo, sửa hay review. Chọn nhánh Kế toán hoặc HRM theo nghiệp vụ và controller mẫu. Xác định cách lưu theo kỳ, vòng đời và tính năng tùy chọn theo yêu cầu và dự án đích. Chỉ hỏi khi dữ kiện còn thiếu làm thay đổi thiết kế.
2. Đọc quy ước checkout và [khai báo Voucher](references/voucher-xml.md). Ưu tiên SPEC áp dụng trong checkout, rồi tra [kho SPEC dùng chung](../spec/00_INDEX.md) của `FBO-Skills`. Đối chiếu ASPX, controller và một mẫu tương tự. Với HRM, dùng [quy tắc bảng chung và luồng duyệt](references/voucher-hrm.md).
3. Trước khi tạo chứng từ mới, trình người dùng bộ tên và mã, sơ đồ bảng, file XML cần tạo hoặc sửa, điểm vào và phụ thuộc, cùng script SQL nếu có. Chờ xác nhận gói hiện hành. Khi sửa hẹp, dùng lại tên, mã và schema hiện hữu. Nếu dependency bắt buộc nằm ngoài phạm vi, nêu mục cần sửa, lý do và ảnh hưởng nếu giữ nguyên. Chờ người dùng xác nhận phần mở rộng trước khi sửa dependency. Theo [quy trình bàn giao SQL](references/voucher-sql.md) cho mọi thay đổi DB.
4. Trong mã ứng dụng, chỉ tạo hoặc chỉnh XML theo phạm vi đã duyệt. Dùng ASPX, Excel, RPT và `.f` để đối chiếu. Nếu thiếu điểm vào, mẫu in hoặc dependency ngoài XML, ghi vào gói bàn giao và chốt phạm vi riêng nếu cần thực hiện. Format XML sau khi chỉnh, rồi kiểm các điểm nối và diff theo [checklist XML](references/voucher-xml.md#kiểm-cuối).

Báo module mẫu, file và bảng liên quan, kết quả kiểm tĩnh, trạng thái SQL và các bước còn cần runtime FBO. Review chỉ đọc và báo phát hiện. Các ví dụ mã, bảng và Store trong SPEC là nguồn đối chiếu cho module phù hợp.
