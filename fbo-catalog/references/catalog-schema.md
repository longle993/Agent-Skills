# Đề xuất schema, tên và xác nhận

## Từ tài liệu mô tả đến schema

Nếu người dùng chưa cung cấp tên danh mục, hỏi tên trước khi đề xuất tên file và bảng. Xác định phân hệ từ yêu cầu hoặc dự án và chỉ hỏi nếu chưa rõ. Từ tên danh mục và quy ước hiện có, đề xuất tên controller, tên trang và tên từng bảng. Với tên bảng mới, dùng tiền tố `zc` cho Kế toán và `zhr` cho HR. Nếu người dùng chỉ định bảng có sẵn, dùng đúng tên đã chỉ định và đối chiếu schema.

Trích các trường, kiểu, độ dài, khóa, nullability, giá trị mặc định và quan hệ từ tài liệu hoặc schema liên quan. Xác định trường thuộc Thông tin chung hay Chi tiết. Dùng mặc định dưới đây cho cột mới chưa được chỉ định kiểu hoặc độ dài. Nếu người dùng đã chỉ định một phần, giữ phần đó và chỉ bổ sung phần còn thiếu khi tương thích. Cột tham chiếu phải tương thích với cột đích. Khi mặc định và schema tham chiếu khác nhau, nêu kiểu tương thích trong đề xuất. Với trường chưa có mặc định, dùng dữ liệu nghiệp vụ hoặc mẫu phù hợp để xác định kiểu.

| Ý nghĩa | Kiểu mặc định |
|---|---|
| Mã | `CHAR(16)` |
| Tên | `NVARCHAR(128)` |
| Ghi chú, diễn giải | `NVARCHAR(512)` |
| Trạng thái | `CHAR(1)` |

Danh mục một bảng luôn có `user_id0 INT`, `user_id2 INT`, `datetime0 DATETIME`, `datetime2 DATETIME`. Danh mục có chi tiết chỉ có bốn trường audit này trong bảng Thông tin chung. Nếu tài liệu đã liệt kê các trường audit, khai báo mỗi trường một lần. Xác định khóa chính thực tế của từng bảng, thứ tự cột của khóa ghép và liên kết chung–chi tiết. Giữ cột nối và kiểu tương thích để controller và truy vấn dùng được. Chỉ thêm giá trị mặc định hoặc cơ chế sinh khóa khi có căn cứ và phù hợp phạm vi.

Với Grid Detail, ghi riêng khóa chính SQL và trường nhận diện hoặc sắp thứ tự dòng của FBO, ví dụ `line_nbr`. Giữ khóa chính đã chỉ định. Đối chiếu module và SPEC để xác định trường kỹ thuật nào được lưu vào bảng, trường nào chỉ đi qua controller. Đối chiếu cột dữ liệu Grid trả về với đích ghi của SQL. Khi hai cấu trúc khác nhau, ánh xạ cột tường minh và dùng truy vấn Loading tương ứng. Hỏi khi dữ kiện còn thiếu khiến schema hoặc cách lưu chi tiết chưa thể xác định.

## Dạng script bàn giao

Với mỗi bảng mới dùng `CREATE TABLE`, sau đó `ALTER TABLE` để thêm `PRIMARY KEY CLUSTERED`. Không tạo khóa ngoại SQL, kể cả giữa bảng Thông tin chung và bảng Chi tiết. Bỏ cả `FOREIGN KEY` và `REFERENCES` nội tuyến khỏi DDL đề xuất. Quy tắc này áp dụng cho bảng mới. Thay toàn bộ định danh minh họa bằng tên đã đề xuất. Ghi rõ `NOT NULL` cho các cột thuộc khóa chính và dùng nullability phù hợp với yêu cầu cho các cột khác. Ví dụ một bảng HR đơn giản có khóa do người dùng nhập:

```sql
CREATE TABLE [dbo].[zhrvi_du] (
    [ma_vi_du] CHAR(16) NOT NULL,
    [ten_vi_du] NVARCHAR(128),
    [ghi_chu] NVARCHAR(512),
    [status] CHAR(1),
    [user_id0] INT,
    [user_id2] INT,
    [datetime0] DATETIME,
    [datetime2] DATETIME
)

ALTER TABLE [dbo].[zhrvi_du] ADD
    CONSTRAINT [PK_zhrvi_du] PRIMARY KEY CLUSTERED
    (
        [ma_vi_du]
    ) ON [PRIMARY]
GO
```

Tạo bảng theo thứ tự phụ thuộc khi có nhiều bảng. Định danh do người dùng cung cấp cần được kiểm tra và quote đúng theo SQL Server. Với executor không hiểu `GO`, thực thi các batch tương đương bằng cơ chế batch của công cụ. Giữ `GO` trong script bàn giao.

## Trình gói để người dùng duyệt

Trình tên danh mục, phân hệ, tên bảng, khóa, script SQL và bảng các đường dẫn file sẽ tạo hoặc chỉnh. Nêu nơi gắn từng bảng vào controller và các giả định ảnh hưởng đến thiết kế. Với bảng dùng lại, ghi rõ bảng và schema cần dùng. Chỉ đưa DDL mới vào gói nếu có bảng cần tạo. Nếu cần DDL, đưa hai lựa chọn là người dùng tự chạy hoặc skill chạy trên cơ sở dữ liệu đích do người dùng xác nhận.

Chờ xác nhận gói hiện hành trước khi tạo danh mục. Nếu người dùng sửa tên bảng hoặc file, cập nhật script, tên constraint, đường dẫn và các tham chiếu bị ảnh hưởng rồi gửi lại gói để xác nhận. Kiểm tên controller phải đồng bộ theo mẫu của dự án khi đổi tên một XML. Tên trang ASPX có thể đổi riêng nếu liên kết controller vẫn khớp. Xác nhận của gói cũ không áp dụng cho gói đã đổi.

Khi cần DDL, chốt cả xác nhận gói và cách chạy trước khi tạo file. Dùng cách chạy người dùng đã chỉ định nếu quyết định đó vẫn áp dụng. Nếu chỉ còn thiếu một trong hai thông tin, hỏi đúng phần thiếu. Người dùng có thể duyệt gói và chọn cách chạy trong cùng một câu, hoặc trả lời riêng từng phần. Khi dùng lại bảng hiện có và gói không có DDL, chỉ cần xác nhận gói.

## Sau khi duyệt

- **Người dùng tự chạy SQL.** Bàn giao script đã duyệt và tạo các file theo tên đã xác nhận. Để trạng thái SQL là bàn giao, chờ người dùng chạy nếu chưa có bằng chứng đã chạy. Xác nhận gói mà chưa chọn cách chạy SQL không cấp quyền chạy qua skill.
- **Skill chạy SQL.** Chỉ chạy khi người dùng đã xác nhận gói hiện hành, chọn skill chạy và xác nhận cơ sở dữ liệu đích qua kết nối xác định được máy chủ hoặc instance và database. Có thể xác nhận các nội dung này trong cùng một lượt. Dùng kết nối được phép. Trước khi chạy, kiểm đích, các đối tượng cần tạo và xung đột ở đường dẫn file đã duyệt. Nếu đối tượng đã tồn tại hoặc đích khác gói duyệt, đối chiếu hiện trạng trước khi thực hiện thêm. Chạy DDL trong một giao dịch nếu công cụ và script hỗ trợ, rồi xác minh bảng và khóa chính trước khi tạo file. Nếu thiếu kết nối, báo bước chạy SQL đang chờ. Nếu SQL lỗi hoặc kết quả chưa rõ, dừng trước khi tạo file và kiểm hiện trạng trước mọi lần thử lại. Nếu SQL thành công nhưng tạo file lỗi, báo trạng thái thực tế và tiếp tục từ bước tạo file khi có thể.
