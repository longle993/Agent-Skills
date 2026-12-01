# ASPX, Filter và Grid báo cáo

Đọc [Index](../../spec/00_INDEX.md) và [Tổng quan báo cáo](../../spec/SPEC_report-overview.md) khi thiết kế luồng. Nếu checkout đích có SPEC áp dụng, đọc tài liệu tương ứng tại đó. Các liên kết dưới đây trỏ tới kho SPEC dùng chung của `FBO-Skills`, lấy từ `testmcp` commit `d1dab5db8815f08d717289fa6965f64dd0c4b0e9`.

## Chọn thành phần

| Thành phần | Quy tắc thực hiện |
|---|---|
| ASPX `Main/{TênTrang}.aspx` | Dùng mẫu FBO với `~/Main/MasterPage.master`, `FastBusiness.ReportExtender.UI.Page` và `FastBusiness:ReportExtender`. Kiểm `TargetControlID` khớp panel, `Controller` khớp tên XML bỏ đuôi, `ReadOnly="true"` và `FilterMode="true"`. [SPEC ASPX](../../spec/SPEC_aspx-main.md) |
| Filter `App_Data/Controllers/Filter/{Controller}.xml` | Dùng `<dir type="Report" cache="true">`. Chọn `id` theo vị trí result set Grid cần lấy, tính từ 0. Khai báo field điều kiện, layout, kiểm tra đầu vào và `Processing`. Đếm `LineCounter` theo số dòng field ở tab chính, bỏ dòng chiều rộng cột và tab chữ ký/canh chỉnh. Với Filter mới, dùng entity chữ ký và canh chỉnh theo SPEC mặc định, trừ phần người dùng yêu cầu bỏ. Với Filter hiện có, giữ cách bố trí và entity trong phạm vi thay đổi. [SPEC Filter](../../spec/SPEC_report-filter.md) |
| Grid `App_Data/Controllers/Grid/{Controller}.xml` | Dùng `<grid type="Report">` với dataset từ `Processing`. Đối chiếu từng cột và kiểu với result set đã chọn, rồi xếp cột trong `<view id="Grid">`. Kiểm quy tắc hiển thị và tổng hợp theo cờ của dataset. Khi thêm một cột, kiểm nguồn trước để biết chỉ cần sửa Grid hay cần thay thêm Store. [SPEC Grid](../../spec/SPEC_report-grid.md) |

Đặt đường dẫn tính từ gốc ứng dụng web, có thể nằm dưới `Web/`. Một số tài liệu nguồn dùng `Pages/` hoặc rút gọn đường dẫn controller, nên kiểm cây ứng dụng và mapping chuẩn. Lấy tên controller từ quy ước module, ví dụ `rpt{TênBáoCáo}`. Giữ basename liên kết giữa Filter, Grid và Report XML nếu module dùng chung controller. Tiền tố `aspx_`, `filter_`, `grid_` và `report_` chỉ dùng khi bàn giao file rời. [Cấu trúc dự án](../../spec/SPEC_project-structure.md)

## Filter báo cáo HR

Khi tạo Filter HR và lựa chọn chưa rõ, hỏi một lần về cả bộ chuẩn gồm Kỳ/Năm, Bộ phận, Nhân viên, Nhóm bộ phận và Nhóm nhân viên. Nếu yêu cầu đã xác định bộ lọc hoặc phần được chọn, dùng ngay lựa chọn đó. Lấy field và layout chuẩn từ phần HR của SPEC Filter, giữ `controller`, `reference`, `key`, `check` và điều kiện phân quyền Bộ phận/Nhân viên. Với tập con, tính lại layout, `LineCounter`, tham số `Processing` và Store. Áp dụng phân quyền cả ở đường lấy dữ liệu theo mẫu dự án. Field chuẩn đã có định nghĩa trong SPEC Filter. Với field tra cứu ngoài bộ chuẩn, mở [Lookup](../../spec/SPEC_lookup.md) rồi [Lookup khác](../../spec/SPEC_lookup-other.md) nếu cần.

Với drill-down, pivot hoặc chọn nhiều dòng, đối chiếu module cùng loại và xác định dữ liệu bổ sung trước khi thay đổi hợp đồng Filter, Store, Grid hoặc mẫu in.
