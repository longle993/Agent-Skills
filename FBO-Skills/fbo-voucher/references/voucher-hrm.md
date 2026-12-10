# Bảng và luồng duyệt chứng từ HRM

## Ánh xạ bảng

Với chứng từ HRM, `c$` và `m$` là cùng một bảng vật lý. Trong `<partition>` của Dir và các Grid đọc dữ liệu master như Grid Browse hoặc Grid duyệt, đặt `table` và `prime` cùng tên bảng master, giữ `inquiry` trỏ bảng tra cứu riêng. Với cấu hình bảng cố định, dùng biểu thức kỳ rỗng theo module mẫu. Grid Detail có ánh xạ riêng, chẳng hạn phiếu nghỉ dùng `table=prime=hrssd01` còn phiếu đánh giá dùng `table=hrssm07`, `prime=hrssd07`. Lấy ánh xạ detail từ controller mẫu, với `prime` trỏ bảng chi tiết. Nếu cần script tạo bảng, chỉ tạo một lần cho bảng master dùng chung. Đối chiếu bảng và khóa thực tế của detail, inquiry và lịch sử theo tính năng được duyệt.

| Mẫu đối chiếu | Mã chứng từ / loại duyệt / nhóm notify | Master chung `table` = `prime` | Detail / Inquiry / Lịch sử | Controller duyệt |
|---|---|---|---|---|
| `hrSSEmployeeLeave` | `H21` / `04801` / `61` | `hrssm01` | `hrssd01` / `hrssi01` / `hrssa01` | `hrEmployeeLeaveApproval` |
| `hrIrregularAppraisal` | `ZA3` / `04807` / `67` | `hrssm07` | `hrssd07` / `hrssi07` / `hrssa07` | `hrIAFApproval` |

Các giá trị trên dùng để tìm mẫu trong checkout. Khi làm chứng từ mới, đề xuất mã chứng từ, tên bảng, tên controller và định danh riêng theo quy ước dự án. Với flow duyệt, kiểm xung đột của loại duyệt và nhóm notify nếu có. Nếu thiếu dữ liệu cấu hình để kiểm trùng, nêu bước cần xác minh trước khi triển khai.

## Chọn các tính năng theo nghiệp vụ

Xác định có duyệt, notify trong ứng dụng, email, nhập lý do hay màn đóng riêng. Chỉ mở các phần phù hợp. Khi cần tìm mẫu trong SP24S, đọc `Dir/<Controller>.xml`, `Grid/<Approval>.xml`, Filter và các Grid Item/Files liên quan. Dùng ASPX để truy vết trang nhập, duyệt và đóng. Luồng được tham chiếu gồm `hrss001.aspx`, `hrEmployeeLeaveApproval.aspx`, `hrEmployeeLeaveClose.aspx` và `hrssiaf.aspx`, `hrssiafapproval.aspx`, `hrssiarclose.aspx`.

- **Duyệt.** Đối chiếu `APVController`, controller cha, `APVControllerIDMail`, `APVApprovalType` và `APVHisTable` theo vai trò từng file. Kiểm hợp đồng `stt_rec`, `status`, `u_status`, `u_status0`, `kieu_duyet`, `user_id3` và trạng thái theo dự án. `APVCheckCategory` lấy đúng dữ liệu nghiệp vụ và thứ tự ghép của chứng từ. Gắn `APVCheckApprove` trước khi ghi theo event mẫu, `APVApprove` rồi mail/notify sau khi ghi nếu có, và `APVDelete` theo trình tự dọn dữ liệu của mẫu. Kiểm quyền người duyệt, lịch sử, chặn duyệt lặp và thao tác duyệt, hủy, bỏ duyệt có trong phạm vi.
- **Notify và email.** Kiểm `Notify/<Controller>.xml`, `Options/Config/Actions/Message/<Controller>.xml` và đăng ký entity trong `Options/Message.xml`. Đối chiếu `NotifyID` và tham số `idMail` với action thực tế, cùng `APVControllerIDMail` trên Grid duyệt. Đối chiếu `PostNotifyGroup` với nhóm đang bật trong DB hệ thống và `PostNotifyCreate` với câu gọi Store tương ứng trên Grid duyệt. Kiểm bảng đầu vào, schema và cột đích `#notifyContent`, `ref_code`, người nhận, đường dẫn mở phiếu và dữ liệu placeholder. Khi entity mail đã gọi `PostNotify`, giữ một điểm phát notify trên mỗi luồng. Với duyệt từ notify, giữ cơ chế kiểm mã nhận/mã hủy và quyền của framework; không suy ra trạng thái phiếu từ mã thao tác trên nút.
- **Lý do, đóng và trao đổi.** Khi cần lý do, đối chiếu action Comment và đăng ký trong `Options/Comment.xml`. Khi cần đóng, dùng Filter/Grid Close và Store nghiệp vụ của luồng đóng, kiểm quyền và các điều kiện khóa. Đăng ký từng vai trò cần dùng trong `HRMControllerFields.xml` qua luồng khởi tạo hiện hữu, ví dụ SP24S nạp từ `Filter/Config/Initialize.xml` qua `Include/HRMInitialize.ent`. Chỉnh `Post/Post.xml` hoặc registry có liên quan khi tính năng thực sự dùng tường, bình luận hoặc mở rộng. Menu và quyền nằm ở cấu hình đích, nên ghi các mục cần khai báo nếu chưa có bằng chứng.

Với yêu cầu notify trong chương trình nhưng không gửi email, kiểm cả `APVMailApproveInsert`, `APVMailApproveUpdate` và `PostNotify` theo đường nạp entity. Ở hai mẫu SP24S, các đoạn này dùng chung danh sách người nhận `#mail` và còn có đường gửi qua `SendPrivate` hoặc nhắc duyệt. Giữ nguồn người nhận, mã duyệt/hủy và điểm phát notify. Dùng cấu hình hoặc pattern của dự án đã xác minh để chặn các đường gửi email ở cả lúc lưu và lúc thao tác trên Grid duyệt. Nếu chưa xác định được cách tách trong phạm vi XML, ghi dependency còn thiếu trước khi triển khai luồng đó.

Khi kiểm thử được phép, đối chiếu trạng thái sau lưu, người nhận, chuyển duyệt từ Grid và notify, lý do khi bật, hành vi chặn yêu cầu lặp hoặc mã hết hiệu lực và dọn lịch sử/thông báo khi xóa theo mẫu đích. Thông tin lấy từ điểm gọi XML không thay thế định nghĩa Store hoặc bản ghi cấu hình chưa đọc được.
