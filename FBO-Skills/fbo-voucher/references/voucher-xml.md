# Khai báo XML chứng từ

## Chọn luồng và module mẫu

- **Kế toán.** Phân biệt theo bảng thật và `<partition>`. Mẫu phân kỳ tháng dùng `cXX$000000` cho bảng chung, `mXX$` và `iXX$` cho bảng nghiệp vụ theo kỳ, cùng detail theo kỳ tương ứng. Mẫu bảng cố định vẫn có thể có `<partition>` với biểu thức rỗng. Kiểm quy tắc đánh số, ngày khóa sổ, đổi kỳ và post/unpost theo mẫu cùng nghiệp vụ. Phần hạch toán, tồn kho hoặc lệnh post chưa thấy trong source cần được ghi là chưa xác minh. `.f` có thể cho thấy metadata tên bảng và partition, nhưng phần logic đã mã hóa cần nguồn XML hoặc tài liệu nghiệp vụ khác. [Tổng quan Voucher](../../spec/SPEC_voucher-overview.md)
- **HRM.** Áp dụng quy tắc `c$` và `m$` cùng bảng vật lý, cùng các nhánh khả năng tùy chọn trong [Voucher HRM](voucher-hrm.md).

## Điểm nối cần khai báo

| Phần | Cách thực hiện |
|---|---|
| Điểm vào và tra cứu mẫu | Đọc ASPX hiện có để xác định `Controller` trong ReportExtender và Flow nếu có. Tên trang, tên controller và `ma_ct` là các định danh riêng. Kiểm nơi menu hoặc đường dẫn thực tế mở màn hình. Ghi thiếu trang hay menu trong gói bàn giao nếu chưa có. [SPEC ASPX](../../spec/SPEC_aspx-main.md) |
| `Dir/{Controller}.xml` | Kiểm `type="Voucher"`, `id`, khóa `stt_rec`, bảng, partition, đánh số, field master và Grid Detail nhúng nếu có. Map entity và biến framework vào `Loading`, `Scattering`, `InitExternalFields`, `Checking` và các event thêm, sửa, xóa theo mẫu gần nhất. Kiểm điều kiện còn hiệu lực, quyền, khóa sổ, bộ số và đồng bộ master/detail/inquiry. Ở luồng phân kỳ, kiểm cả đổi ngày chứng từ sang kỳ khác, tính nhất quán khi chuyển bảng và post/unpost theo nghiệp vụ. [SPEC Dir](../../spec/SPEC_voucher-dir.md) |
| Grid Browse và Filter | Đồng bộ `id`, khóa và phạm vi partition với Dir. Kiểm `Loading`, `Finding`, điều kiện quyền và phân trang. Với Filter, kiểm `filterSource`, `operation`, khoảng ngày/số phiếu và ánh xạ master/detail sang inquiry. Khi thêm điều kiện, truy từ Filter qua `Finding` đến chỗ Dir/Store ghi inquiry, chẳng hạn `AfterUpdate` gọi `UpdateInquiryTable`. Nếu khóa lọc chưa được ghi cho phiếu cũ, đề xuất riêng cách cập nhật dữ liệu lịch sử và cách kiểm. Xác minh tình trạng dữ liệu trước khi quyết định cập nhật. [SPEC Grid/Filter](../../spec/SPEC_voucher-grid.md) |
| Grid Detail | Đối chiếu tên controller nhúng, bảng detail, tên biến bảng, `stt_rec`, `stt_rec0`, `line_nbr` và cơ chế cấp hoặc đánh lại số dòng. Dùng query Loading, phép tính và thao tác lưới từ module đúng nghiệp vụ. Kiểm danh sách cột đích và dữ liệu grid trả về trước thao tác ghi, đặc biệt khi hai schema khác nhau. [SPEC Grid Detail](../../spec/SPEC_voucher-detail.md) |
| Report và Import | Khi cần in, dùng `Report` XML của chứng từ với query/Store theo `stt_rec` và đúng kỳ, ghép master/detail, đối chiếu mẫu Excel hoặc RPT được tham chiếu. Khi cần Import, chọn pattern đúng phiên bản FBO và nối các khai báo Grid, Filter import, Upload và xử lý SQL. Chỉ làm XML cần thiết cho đầu ra đã chọn. [SPEC mẫu in Voucher](../../spec/SPEC_voucher-report.md) · [SPEC Import](../../spec/SPEC_import.md) |

Với voucher mới, trình mẫu tham khảo, tên trang hiện có hoặc điểm vào còn thiếu, tên controller nhập/duyệt/đóng nếu dùng, `ma_ct`, ánh xạ bảng/kỳ và định danh thiết lập được yêu cầu, danh sách XML, script cùng tác động và cách chạy. Nếu người dùng đổi mã, tên hoặc thiết kế, cập nhật các tham chiếu chịu tác động và gửi lại phần thay đổi để xác nhận. Với dự án có quy ước backup, thực hiện đúng quy ước đã áp dụng trước khi sửa XML hoặc Store hiện có. [Cấu trúc dự án](../../spec/SPEC_project-structure.md)

## Kiểm cuối

- Format toàn bộ XML mới, format phần vừa sửa của file hiện có theo thụt lề dự án. Giữ encoding và kiểu xuống dòng của file hiện có. Kiểm BOM với XML mới theo SPEC. Giữ XML declaration, DOCTYPE, namespace, ENTITY, CDATA, vị trí ghép ENTITY và các khoảng trắng có ý nghĩa. Chỉ format SQL trong CDATA khi tác vụ chỉnh đoạn SQL đó. Nếu parser có thể mở ENTITY, giới hạn vào include đã xác minh tại dự án và tắt truy cập mạng.
- Đối chiếu mã chứng từ, bảng, kỳ, controller, quyền và trạng thái tại các điểm nối bị tác động. Kiểm include, field, view, event và SQL liên quan. Kiểm diff ứng dụng giới hạn ở XML trong phạm vi, giữ `.f`, ASPX và các template nguyên trạng.
- Khi có môi trường kiểm thử được phép, kiểm mở/lọc phiếu, thêm/sửa/xóa, chuyển kỳ hoặc hạch toán nếu có, và in/nhập hoặc duyệt theo phạm vi. Báo riêng kiểm tĩnh và kiểm runtime.
