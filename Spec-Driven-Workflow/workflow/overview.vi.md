# Adaptive Spec-Driven Workflow

[Hướng dẫn bắt đầu](README.vi.md) · [Quy trình chính thức](WORKFLOW.en.md) · [Quy tắc chọn mode](ROUTING.en.md) · [Hồ sơ runtime](PROFILES.md)

| Mode | Khi áp dụng | Các bước |
|---|---|---|
| Fast | Thay đổi cục bộ, rõ hành vi, ít rủi ro và dễ hoàn tác | Inspect → Implement → Verify |
| Standard | Mặc định cho tính năng hoặc thay đổi ứng dụng thông thường | Specify → Plan → Build → Verify |
| Hard | Rủi ro cao như phân quyền, thay nhà cung cấp dữ liệu, thay đổi giao dịch hoặc thay đổi cơ chế kiểm soát workflow | Specify → Clarify → Plan → Analyze → Tasks → Checklist → Test → Implement → Converge |

Điều phối viên kiểm tra phạm vi và rủi ro trước khi chọn mode. Khi xuất hiện rủi ro mới, dừng phần việc bị ảnh hưởng, ghi lý do nâng mode và hoàn thành các bước bổ sung. Feature đã có hồ sơ nhưng chưa có metadata tiếp tục theo Hard. Hỏi đáp và bảo trì workflow theo phạm vi được yêu cầu.

## Các bước Hard

| Bước | Kết quả |
|---|---|
| 1 · Specify | Hai bản đặc tả nghiệp vụ thống nhất phạm vi, hành vi và tiêu chí nghiệm thu. |
| 2 · Clarify | Giải quyết điểm chưa rõ và ghi phê duyệt thực tế cho đặc tả nghiệp vụ. |
| 3 · Plan | Tech Lead độc lập duyệt đặc tả kỹ thuật và kế hoạch tiếng Anh. |
| 4 · Analyze | Đối chiếu tiêu chí với mã nguồn, phụ thuộc và bộ test. |
| 5 · Tasks | Chia việc theo thứ tự, gắn tiêu chí, đường dẫn và cách xác minh. |
| 6 · Checklist | QA nhận bàn giao có SHA-256 trong chat dự án riêng. |
| 7 · Test | Chạy test, lưu bằng chứng và khóa bộ test đã được QA duyệt. |
| 8 · Implement | Kiểm tra khóa trước và sau khi sửa, lưu kết quả chạy test đúng phiên bản. |
| 9 · Converge | Reviewer vào một chat dự án riêng khác, tối đa ba vòng. Vòng đầu dùng thay đổi chưa commit. Vòng sau dùng đúng commit sửa lỗi. |

Fast và Standard vẫn tuân theo các phê duyệt, khóa và kiểm tra hiện hành. Có thể dùng bản chụp có SHA-256 làm bằng chứng trạng thái đã test khi chạy Fast hoặc Standard trong dự án không có Git. Chỉ ghi PASS khi đủ bằng chứng hiện hành và mọi kiểm tra bắt buộc đều đạt.
