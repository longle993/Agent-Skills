# Mẫu in và kiểm tra báo cáo

## Mẫu in

Dùng `App_Data/Controllers/Report/{Controller}.xml` khi tác vụ cần mẫu in. Báo cáo chuẩn lấy dataset từ `Processing`. Chọn form theo đầu ra và pattern báo cáo gần nhất. Giữ liên kết form, nhãn, tên tải xuống và lựa chọn tiền tệ hoặc ngôn ngữ phù hợp yêu cầu. Với dạng đặc thù dùng query riêng, đối chiếu module và yêu cầu trước khi đổi nguồn dữ liệu.

- **Excel.** Đặt `.xlsx` dưới `App_Data/Controllers/Templates/Excel/`. Dùng `commandArgument="Excel"` và `templateFile` là tên file bỏ đuôi `.xlsx`. Sheet đổ dữ liệu bắt đầu bằng `Main`. Kiểm `!N.column` theo thứ tự bảng của dataset tính từ 1. Đối chiếu biến `?`, công thức, vùng in và `rowFilter` với dataset, kể cả `sysprint` nếu áp dụng. `rowFilter` của Excel không điều khiển PDF.
- **PDF/Crystal.** Dùng `commandArgument="Pdf"` và `reportFile` là tên file bỏ đuôi `.rpt`. Đối chiếu mẫu thật trong `App_Data/Controllers/Templates/Rpt/`, tham số và dataset của mẫu. Khi cần sửa nội dung `.rpt`, dùng công cụ Crystal phù hợp hoặc ghi rõ phần chỉ mới xác minh ở mức liên kết Report XML.

Nếu dữ liệu chính ở bảng hai, Grid dùng Filter `id="1"` và Excel đọc `!2.column`, ví dụ lọc in bằng `[2$sysprint = 1]`. Nếu báo cáo hiện có trả hai bảng thông tin trước dữ liệu chính và gói sửa giữ hợp đồng đó, các chỉ số là `id="2"`, `!3.column` và `[3$sysprint = 1]` khi lọc in. Giữ thứ tự của các result set hiện có khi sửa hẹp.

[SPEC mẫu in](../../spec/SPEC_report-print.md) · [SPEC Excel](../../spec/SPEC_report-excel.md)

## Format XML sau khi thực hiện

Format sau khi hoàn tất thay đổi và trước khi xem diff. Format toàn bộ XML mới. Với XML hiện có, format đoạn vừa sửa, hoặc toàn file khi người dùng yêu cầu. Dùng cách thụt lề và xuống dòng của dự án. Giữ encoding và kiểu xuống dòng của file hiện có, cùng declaration, DOCTYPE, namespace, ENTITY và các giá trị có ý nghĩa. Giữ nội dung CDATA khi format XML. Nếu tác vụ có chỉnh SQL trong CDATA, format đoạn SQL riêng theo quy tắc Store. Giữ ENTITY ngoài CDATA, vị trí entity nối trực tiếp vào `EXEC` và khoảng trắng có ý nghĩa trong `<text>`. Nếu formatter mở rộng ENTITY hoặc đổi nội dung, format đoạn XML bằng sửa văn bản. Khi dùng parser để kiểm, tắt truy cập mạng và giới hạn mở include vào các đường dẫn dự án đã xác minh.

## Kiểm cuối

| Phần thay đổi | Kiểm tra |
|---|---|
| ASPX và XML | Kiểm UTF-8 BOM cho ASPX/XML mới. ASPX mới dùng CRLF, Page directive và `ReportExtender` mỗi thẻ trên một dòng theo SPEC. Kiểm ASPX trỏ đúng Filter, Grid và Report XML khi có mẫu in. |
| Filter và Store | Kiểm field, kiểu và thứ tự tham số, `LineCounter`, quyền dữ liệu và result set. Bản SQL mới hoặc phần sửa dùng cú pháp phù hợp đích và format gọn, không thêm dấu kết thúc câu lệnh. |
| Grid và mẫu in | Kiểm index từ 0 của Filter và chỉ số từ 1 của Excel theo cùng dataset. Đối chiếu alias, kiểu cột, dòng tổng, dòng in, giá trị rỗng và các tham chiếu template bị tác động. |
| Diff | Kiểm định dạng và phạm vi, đặc biệt khi chỉ thêm cột Grid hoặc chỉnh template. Ghi rõ script bàn giao, script đã chạy hoặc trạng thái chờ xác nhận. |

Khi có môi trường FBO được phép, kiểm theo đường đi thực tế gồm mở Filter, chạy dữ liệu đại diện, xem Grid và in nếu cần. Với báo cáo HR, kiểm kết quả với quyền phù hợp, gồm trường hợp không có quyền trên bộ phận nếu có dữ liệu thử. Khi chỉ có tài liệu hoặc fixture, báo rõ các kiểm tra tĩnh và phần cần runtime để xác minh.
