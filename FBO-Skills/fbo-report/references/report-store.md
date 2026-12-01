# Store, T-SQL và xác nhận chạy

## Thiết kế hợp đồng dữ liệu

- Chọn Store hiện có nếu schema và nghiệp vụ phù hợp. Khi cần Store mới, dùng quy ước checkout, ví dụ `rs_rpt...`, `hs_rpt...` hoặc `zc_...` theo loại báo cáo. Làm rõ nguồn bảng/view, kỳ, công thức, nhóm dữ liệu và quyền đơn vị, kho hoặc bộ phận theo nghiệp vụ. Báo cáo đọc dữ liệu nghiệp vụ. Các bảng tạm phục vụ tính toán trong Store được dùng theo pattern tương ứng.
- Ánh xạ từng tham số từ Filter `Processing` sang Store theo tên, thứ tự, kiểu, độ dài và cách xử lý giá trị trống. So khớp `@@language`, `@@userID`, `@@admin` và tham số framework tùy chọn với chữ ký thực tế. Nếu dùng entity `&DynamicReportFields;`, đặt ngay sau tham số `EXEC` cuối theo SPEC.
- Liệt kê thứ tự result set từ toàn bộ `Processing`: phần thông tin lọc nếu có, kết quả từ `EXEC` và result set phụ của framework nếu có. Một số mẫu có result set thông tin lọc trong Store, một số tạo tại `Processing`. Xác định nơi tạo từ module thực tế và tránh thêm một bản lặp làm lệch chỉ số. Đối chiếu khóa, alias, kiểu, `systotal`, `sysprint` và `sysorder` theo dòng chi tiết, dòng tổng và mẫu in đang dùng.
- Giữ kiểm tra quyền phía Store theo pattern dự án. Nếu truy vấn dùng SQL động hoặc bảng phân kỳ, mở đúng mục của SPEC, xác minh helper và tên bảng từ checkout, giữ điều kiện phân quyền và cơ chế kiểm khóa của framework. Không suy ra logic báo cáo tồn, dư hoặc công thức nghiệp vụ từ tên báo cáo.

[SPEC Filter](../../spec/SPEC_report-filter.md) · [SPEC Store](../../spec/SPEC_report-store.md)

## Format và tương thích SQL Server

Format T-SQL gọn và dễ rà soát. Theo quy ước dự án về từ khóa, alias và thụt lề. Mỗi mệnh đề dài hoặc khối logic có dòng riêng. Áp dụng cho script Store và SQL nhúng trong `Processing` được tạo hoặc sửa, với diff theo phạm vi của tác vụ.

Không dùng dấu chấm phẩy làm dấu kết thúc câu lệnh trong SQL mới hoặc đoạn đang sửa. Chọn cấu trúc tương đương hợp lệ không cần dấu này, ví dụ derived table thay cho CTE giữa batch nếu giữ được kết quả. Nếu cấu trúc bắt buộc dấu phân cách và chưa có cách thay thế tương đương, nêu chỗ vướng để chốt cách xử lý. Giữ SQL hợp lệ và giữ nội dung chuỗi, dữ liệu, cú pháp ENTITY XML, macro FBO và SQL động dùng bởi framework. Giữ logic và quy ước lỗi của Store khi chỉ format. [Quy tắc cú pháp CTE](https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql)

Xác định phiên bản/build SQL Server và compatibility level của database từ cấu hình, tài liệu đáng tin cậy hoặc metadata chỉ đọc của kết nối được phép. Nếu chưa xác định mà lựa chọn cú pháp phụ thuộc phiên bản, hỏi về đích hoặc bàn giao bản nháp ghi rõ giả định. Dùng `CREATE PROCEDURE` cho Store mới, `ALTER PROCEDURE` cho Store đã có. Chỉ dùng `CREATE OR ALTER` khi xác định được hỗ trợ, từ SQL Server 2016 SP1. Với Store cũ, giữ các `SET` option và semantics đã xác minh. SQL Server 2017 trở lên luôn dùng `ANSI_NULLS ON`, nên dùng `IS NULL` hoặc `IS NOT NULL` khi kiểm `NULL` thay vì dựa vào `SET ANSI_NULLS OFF` trong ví dụ legacy. Kiểm cú pháp và tính năng theo đích, bao gồm hàm hoặc cú pháp cần compatibility level cụ thể. [CREATE PROCEDURE](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-procedure-transact-sql) · [Compatibility level](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-compatibility-level) · [ANSI_NULLS](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-ansi-nulls-transact-sql)

Khi sửa Store hiện có, đối chiếu các option của định nghĩa như `EXECUTE AS`, `WITH RECOMPILE` hoặc `WITH ENCRYPTION` nếu có. Trên kết nối được phép, kiểm `uses_ansi_nulls` và `uses_quoted_identifier` trong `sys.sql_modules`. Bảo toàn setting đã xác minh trong giới hạn phiên bản đích. Khi script có `SET` cho định nghĩa procedure, áp dụng các batch `SET` và `CREATE` hoặc `ALTER` trong cùng session và database đích. [ALTER PROCEDURE](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-procedure-transact-sql#general-remarks)

Tách batch định nghĩa procedure khỏi câu lệnh khác. Dùng `GO` trong script bàn giao cho công cụ hỗ trợ. Khi chạy qua API hoặc driver, gửi từng batch theo cơ chế của công cụ. Giữ `GO` bên ngoài phần thân Store và SQL nhúng trong `Processing`.

## Duyệt và bàn giao

Trình script dự kiến, Store bị tác động, thay đổi hợp đồng dữ liệu và giả định phiên bản. Ghi đích chạy nếu đã biết. Khi người dùng sửa script hoặc đổi đích, trình lại nội dung hoặc đích thay đổi để xác nhận trước khi chạy.

- **Bàn giao để tự chạy.** Cung cấp script và trạng thái SQL đang chờ người dùng chạy. Có thể hoàn tất phần file đã được yêu cầu và ghi rõ dependency Store chưa triển khai.
- **Skill chạy.** Xác nhận phải bao gồm script hiện hành, lựa chọn cho skill chạy và đúng máy chủ/instance cùng database. Người dùng có thể xác nhận trong cùng một lượt. Chỉ duyệt nội dung script chưa cấp quyền chạy. Kiểm metadata và đối tượng Store tại đích trước khi áp dụng, dùng kết nối được phép. Khi lỗi hoặc chưa rõ kết quả, kiểm trạng thái đối tượng trước khi thử lại và báo phần file phụ thuộc. Sau khi chạy, xác minh Store đã được tạo hoặc cập nhật. Chỉ gọi thử Store với tham số và dữ liệu kiểm thử được phép.
