# Ngữ cảnh kỹ thuật EYMManagement

Ghi stack, ranh giới kiến trúc, lệnh chạy và kiểm thử tại máy, cùng các ràng buộc của dự án. Khi có bộ test ứng dụng, điền `testCommand` và `testPaths` trong [workflow.project.json](../../../workflow.project.json). Xem [bản kỹ thuật tiếng Anh](README.md).

## Graphify

Ở Analyze, dùng Graphify nếu đã có đồ thị khớp mã nguồn hiện tại. Đối chiếu các đường dẫn quan trọng với mã nguồn và ghi kết quả vào `analysis.md`. Khi chưa có đồ thị hoặc đồ thị đã cũ, đọc mã nguồn trực tiếp. Xem [hướng dẫn cài đặt và cập nhật](README.md#graphify).

Ở Converge, dùng tiêu chí đã duyệt và kết quả chạy test cho đúng phiên bản. Dự án có Git dùng diff theo danh sách đường dẫn. Hard dùng quy định Git của từng vòng. Fast và Standard có thể dùng bản chụp có SHA-256 cho bằng chứng trạng thái. Xem [quy tắc Converge](../../../workflow/modes/HARD.en.md#converge-review-rules).
