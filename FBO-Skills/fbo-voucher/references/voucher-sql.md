# SQL hỗ trợ và xác nhận chạy

## Soạn script

Tách script hỗ trợ khỏi thay đổi controller. Đối chiếu khóa và cột, bảng dùng chung và bảng theo kỳ, điều kiện quyền, loại duyệt, đăng ký nhóm notify và tên Store với gói XML. Phân biệt database nghiệp vụ và database hệ thống khi các đối tượng nằm ở nhiều đích. Nếu thiếu schema hoặc logic nghiệp vụ, đánh dấu phần dự thảo và hỏi thông tin ảnh hưởng đến kết quả. Khi dự án có quy ước `sql/patch` hoặc backup định nghĩa Store, dùng quy ước đó khi tác vụ bao gồm file SQL hoặc sửa Store. Việc chuẩn bị file `.sql` bàn giao không mở rộng phạm vi chỉnh mã ứng dụng ngoài XML.

Format T-SQL gọn. Chọn cú pháp theo phiên bản/build SQL Server và compatibility level ở database đích. Với Store mới/đã có, chọn `CREATE`/`ALTER` tương ứng, chỉ dùng `CREATE OR ALTER` khi xác nhận phiên bản hỗ trợ. Giữ các option và thiết lập session có ý nghĩa của Store hiện có. Tránh dấu chấm phẩy kết thúc câu lệnh trong SQL tạo mới hoặc đoạn sửa khi có cú pháp tương đương. Không xóa dấu phân cách đang cần cho cú pháp hoặc nằm trong literal, SQL động hay ENTITY. Khi chưa có cú pháp thay thế giữ đúng hành vi, nêu chỗ vướng trước khi chốt script. Tách batch procedure đúng cách. `GO` thuộc script bàn giao cho công cụ hỗ trợ, không nằm trong câu SQL nhúng XML hoặc lệnh gửi thẳng tới driver.

## Bàn giao và xác nhận

Gửi người dùng phiên bản script hiện hành, bảng/Store/cấu hình bị tác động, đích dự kiến và liên kết với XML. Người dùng có thể nhận script tự chạy hoặc chọn skill chạy. Chỉ chạy khi đã xác nhận nội dung hiện hành, cho phép skill chạy và xác nhận máy chủ hoặc instance cùng database đích. Nếu đổi nội dung hoặc đích, trình lại phần thay đổi trước khi chạy. Khi dùng cách tự chạy, ghi SQL đã bàn giao và tình trạng triển khai theo bằng chứng thực tế.

Khi được phép chạy, xác minh kết nối, version, đối tượng hiện hữu và quyền tại đúng đích. Dùng giao dịch nếu phù hợp với thao tác và công cụ. Nếu lỗi hoặc mất kết nối khiến kết quả chưa rõ, kiểm trạng thái trước khi thử lại. Báo thao tác đã thực hiện và phần XML phụ thuộc vào SQL đang chờ.

## Sinh bảng phân kỳ là bước riêng

Phân biệt việc khai báo partition ở XML, chuẩn bị bảng cấu trúc `$000000` và thông tin `sysgendata`, với việc chạy `FastBusiness$App$Dynamic$GenData` để sinh bảng thật. Kiểm mẫu, đối tượng cần sinh, phạm vi năm/kỳ và cấu hình liên quan. Với HRM bảng cố định, `table = prime` không phát sinh nhu cầu sinh bảng theo kỳ.

Chỉ chạy `GenData` sau khi người dùng xác nhận riêng script, đích, khoảng kỳ được phép và cách hoàn nguyên cấu hình. Nếu quy trình đích cần thay đổi tạm `dmstt` hoặc `M_USE_SYSTEM_FUNCTION`, ghi nhận giá trị ban đầu, phạm vi dòng chịu tác động và cách khôi phục ở cả nhánh thành công lẫn lỗi. Xác minh bảng sinh ra và giá trị cấu hình sau khi chạy. Nếu thiếu bằng chứng về khả năng hoàn nguyên hoặc trạng thái đích, bàn giao script/checklist với phần còn chờ xác minh. [SPEC phân kỳ](../../spec/SPEC_voucher-overview.md)
