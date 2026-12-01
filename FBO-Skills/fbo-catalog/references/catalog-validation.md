# Kiểm tra thay đổi danh mục

Dùng checklist của SPEC áp dụng và kiểm các điểm nối mà thay đổi tác động. Với sửa hẹp, phát hiện có sẵn ngoài phạm vi được ghi riêng nếu có ảnh hưởng đến việc xác minh.

## Format XML sau khi thực hiện

Sau khi hoàn tất thay đổi, format XML trước khi kiểm diff. Format toàn bộ file XML mới. Với file hiện có, format phần vừa sửa và mở rộng ra toàn file nếu người dùng yêu cầu. Theo kiểu thụt lề và xuống dòng của dự án hoặc module tương tự. Giữ encoding và kiểu xuống dòng của file hiện có, cùng XML declaration, DOCTYPE, namespace và ENTITY. Giữ nguyên nội dung CDATA, text có ý nghĩa và giá trị thuộc tính khi format. Nếu formatter làm thay đổi các phần đó hoặc mở rộng ENTITY, format phần XML liên quan trực tiếp bằng sửa văn bản.

| Thành phần | Kiểm tra |
|---|---|
| File mới | Kiểm byte `EF BB BF` cho ASPX và XML mới. Với ASPX, kiểm CRLF, Page directive và `FastBusiness:ReportExtender` mỗi thẻ trên một dòng, thứ tự thuộc tính theo SPEC và không có dòng trống trước `</asp:Content>` cuối file. |
| XML đã sửa | Giữ encoding, xuống dòng, XML declaration, DOCTYPE, namespace, ENTITY và CDATA. Lời gọi ENTITY của framework nằm ngoài CDATA. Nếu dùng trình phân tích XML, tắt truy cập mạng và kiểm soát mọi đường dẫn entity cần mở. Kiểm tra đường dẫn include tương đối từ thư mục file. Nếu thiếu include, ghi rõ giới hạn của kiểm tĩnh. |
| ASPX và controller | Đối chiếu `TargetControlID`, `Controller`, tên Grid/Dir và `FilterMode` với file thực tế. Kiểm đúng đường dẫn đã duyệt và đúng tên khi tích hợp vào ứng dụng. |
| Dir và Grid | Đối chiếu `table`, khóa, field, cột view và biến sự kiện với schema. Kiểm Grid mở đúng khóa của Dir, layout tham chiếu field đã khai báo và audit events dùng cột hợp lệ. Với chi tiết, kiểm field nhúng Grid Detail, truy vấn Loading theo khóa chung, ánh xạ giữa trường kỹ thuật của Grid và cột thật, cùng thứ tự xóa chi tiết trước dòng chung. |
| Filter | Đối chiếu tên cột nguồn, toán tử, kiểu dữ liệu, xử lý giá trị trống và placeholder `subTitle` với Grid. Nếu có runtime, thử mở Browse, áp dụng điều kiện, bỏ hoặc đổi điều kiện rồi mở lại. |
| Lookup, JS và Import | Kiểm tên hàm, event binding và context request/response khi có thay đổi. Kiểm loại lookup một hoặc nhiều và giá trị truyền xuống nơi sử dụng. Với Import, đối chiếu luồng Grid handler, Filter import, Upload XML và SQL processing theo phạm vi. |
| DDL | Đối chiếu kiểu, khóa chính, audit, tiền tố và tham chiếu tên giữa script và controller. Kiểm script tạo bảng không khai báo khóa ngoại bằng `FOREIGN KEY` hoặc `REFERENCES` nội tuyến. Nếu skill đã chạy script, xác minh trạng thái tạo bảng và khóa chính tại đúng cơ sở dữ liệu đích. Gói bàn giao để người dùng tự chạy chỉ được báo đã chạy khi có bằng chứng. |
| Diff | Kiểm danh sách file thay đổi, đường dẫn và tên. Giữ thay đổi sẵn có và tránh đổi `.f`, menu, config, include, template hoặc schema ngoài phạm vi đã giao. |

Báo rõ kết quả kiểm tĩnh và kết quả có runtime. Khi môi trường FBO sẵn có, ưu tiên kiểm theo luồng chịu tác động như mở trang, lọc Browse, mở đúng bản ghi và lưu Dir bằng dữ liệu kiểm thử được phép.
