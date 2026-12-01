# Chọn SPEC và dựng file danh mục

Nếu checkout đích có SPEC áp dụng, đọc tài liệu tương ứng tại đó. Các liên kết dưới đây trỏ tới kho SPEC dùng chung của `FBO-Skills`, lấy từ `testmcp` commit `d1dab5db8815f08d717289fa6965f64dd0c4b0e9`. Chỉ mở tài liệu liên quan đến tác vụ.

[Index FBO](../../spec/00_INDEX.md) · [Quy tắc dự án nguồn](../../spec/project-rules.md)

## Thành phần chính

Với danh mục hoàn chỉnh, bắt đầu từ schema và tên đã duyệt. Thứ tự gợi ý là Dir, Grid, Filter nếu có, rồi ASPX. Với một thay đổi hẹp, dùng dòng tương ứng.

| Thành phần | Cách dựng và điểm nối |
|---|---|
| Dir tại `App_Data/Controllers/Dir/{Controller}.xml` | Khai báo `table`, `code`, `order` và namespace theo loại controller. Đối chiếu khóa đơn hoặc ghép với schema. Khai báo `<fields>` rồi đưa các field cần hiển thị vào `<view id="Dir">`. Chọn control theo kiểu dữ liệu. Nếu có tab, kiểm `categoryIndex`, số cột và layout từng tab. Dir mới cần kiểm `Loading`, `Closing`, `Declare`, `Inserting`, `Updating`, `Updated` theo SPEC. Đối chiếu biến dùng chung, hàm được gọi, cột audit và ngữ cảnh ghi. Chọn kiểm trùng mã chính xác hoặc mã phân cấp theo nghiệp vụ và mẫu. Với danh mục một bảng, thêm `Deleting` nếu có quy tắc chặn xóa. Với danh mục có chi tiết, dùng vòng đời theo nhánh Grid Detail bên dưới. [SPEC Dir](../../spec/SPEC_dir.md) |
| Browse Grid tại `App_Data/Controllers/Grid/{Controller}.xml` | Dùng bảng hoặc view hiện có phù hợp với các cột đọc. Kiểm các cột khóa để Grid mở đúng bản ghi trong Dir. Browse mới cần `title` và `subTitle` song ngữ. Khai báo field, kiểu, format và độ rộng cột rồi xếp thứ tự trong `<view id="Grid">`. Kiểm `Loading` và `Closing` với hàm Grid tương ứng. Dùng toolbar mặc định khi phù hợp. Chỉ đề xuất SQL View mới nếu cần cho dữ liệu hiển thị và nằm trong phạm vi. [SPEC Grid](../../spec/SPEC_grid.md) |
| Filter tại `App_Data/Controllers/Filter/{Controller}.xml` | Tạo khi cần nhập điều kiện trước khi mở Browse. Ánh xạ từng điều kiện từ field form sang cột nguồn Grid, toán tử, kiểu và xử lý giá trị trống. Dùng pattern vòng đời Filter của danh mục. Kiểm giá trị truyền qua `externalKey` theo mô hình nguồn, ví dụ mã `String`, ngày `DateTime`, kỳ/năm `Numeric`. Đối chiếu placeholder `subTitle` nếu có. [SPEC Filter](../../spec/SPEC_filter.md) |
| ASPX tại `Main/{TênTrang}.aspx` | Dùng mẫu FBO với `~/Main/MasterPage.master`, `FastBusiness.ReportExtender.UI.Page`, panel và `FastBusiness:ReportExtender`. `TargetControlID` khớp ID panel, `Controller` là tên controller bỏ đuôi `.xml`. Giữ `ReadOnly="true"` theo mẫu danh mục. Thêm `FilterMode="true"` nếu màn hình đi qua Filter tương ứng, bỏ thuộc tính khi Browse mở trực tiếp. [SPEC ASPX](../../spec/SPEC_aspx-main.md) |

`Main/` và `App_Data/` tính từ gốc ứng dụng web, có thể nằm dưới `Web/`. Dùng tên và đường dẫn đã duyệt khi tạo trực tiếp trong checkout. Các tiền tố như `aspx_`, `dir_`, `grid_`, `filter_` dành cho gói file xuất rời theo SPEC. [Cấu trúc dự án](../../spec/SPEC_project-structure.md)

## Nhánh đọc theo yêu cầu

| Tình huống | Tài liệu và quyết định |
|---|---|
| Danh mục có nhiều dòng chi tiết | Xác định liên kết chung–chi tiết, loại khóa master nhập tay hoặc tự tăng và Grid Detail được nhúng trong Dir. Khi dựng mới, đối chiếu truy vấn `Loading` của Grid Detail và các event lưu dòng con. Trong `Deleting` của Dir, xóa các dòng chi tiết theo khóa chung trước khi FBO xóa dòng chung. Dùng [SPEC Grid Detail danh mục](../../spec/SPEC_grid-detail.md). |
| Tra cứu chọn một | Dùng AutoComplete và field tên hiển thị theo [SPEC Lookup](../../spec/SPEC_lookup.md). Mở [Lookup khác](../../spec/SPEC_lookup-other.md) nếu nguồn thường dùng chưa có. Chỉ thêm request/response nếu cần dữ liệu phụ ngoài tên. |
| Tra cứu chọn nhiều | Dùng [SPEC Lookup multi-select](../../spec/SPEC_lookup-multiselect.md), kiểm cách nhận danh sách mã và consumer của giá trị. |
| Import Excel | Theo dõi luồng Grid toolbar và handler → Filter import → Upload XML dưới `App_Data/Controllers/Templates/Upload/` → SQL processing. Mở [SPEC Import](../../spec/SPEC_import.md) khi có yêu cầu nhập dữ liệu hàng loạt. |
| Kỳ/năm, ẩn hiện, JavaScript hoặc SQL nhúng | Mở [SPEC Kỳ/năm](../../spec/SPEC_period-year.md), [SPEC Ẩn hiện](../../spec/SPEC_show-hide.md), [SPEC JavaScript](../../spec/SPEC_javascript-patterns.md) hoặc [SPEC SQL events](../../spec/SPEC_sql-events.md) theo đoạn cần sửa. |
