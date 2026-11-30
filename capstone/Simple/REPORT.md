# Báo cáo nhóm – Mổ xẻ một sự cố

Mỗi kết luận trỏ tới một chi tiết có ngày hoặc nguồn trong hồ sơ. Chấm theo [`Rubric.md`](../../Rubric.md).

- **Nhóm:** Simple (lớp E305)
- **Thành viên:** Nguyễn Trường Thành (2A202603512), Lưu Thanh Mỹ (2A202603532)
- **Ca được giao:** Ca 2 – London Whale (JPMorgan Chase, 2012)

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

Người đọc chỉ đọc phần này vẫn phải biết chuyện gì xảy ra và cần làm gì. Đưa kết luận lên đầu, chi tiết để ở dưới.

- **Kết luận:** Mô hình VaR mới được đưa vào dùng trước khi điều kiện khắc phục kỹ thuật hoàn thành; không ai ra quyết định chính thức dừng lại để sửa xong, dẫn tới lỗ ≥ 6,2 tỷ USD.
- **Con số đáng chú ý nhất:** VaR báo thấp hơn thực tế 30–50% trong suốt 15 tuần (27/01–10/05/2012); thiệt hại ít nhất 6,2 tỷ USD.
- **Đề nghị:** Trưởng Văn phòng Rủi ro và Phát triển Mô hình phê duyệt quy tắc chạy song song mô hình và chốt ngày điều kiện, trước lần đổi mô hình tiếp theo.

## Dòng thời gian

Từ lúc lỗi bắt đầu đến lúc được phát hiện và xử lý. Khoảng cách giữa "bắt đầu" và "phát hiện" là thời gian phát hiện; ghi rõ nó.

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| Đầu 2011 | Ngân hàng yêu cầu CIO giảm tài sản có trọng số rủi ro (RWA) để giảm yêu cầu vốn theo Basel III | Ban lãnh đạo ngân hàng | Báo cáo PSI 2013, tr. 169 |
| 10–11/2011 | Thiết kế mô hình VaR-95 mới trong hai tháng, dưới áp lực phải xong nhanh | Chuyên viên phân tích định lượng cấp cao của CIO (theo yêu cầu của cấp trên phụ trách giao dịch) | tr. 168 |
| 22/12/2011 | Gửi kế hoạch giảm 13 tỷ USD RWA, phần lớn bằng cách sửa mô hình | Trưởng bộ phận giao dịch cổ phiếu và tín dụng của CIO, gửi Trưởng CIO | tr. 170 |
| 16–19/01/2012 | SCP làm CIO vượt hạn mức VaR của CIO và của toàn ngân hàng 4 ngày liên tiếp; thông báo cấp cao nhất gửi lên CEO và Operating Committee | MRM Reporting, Operating Committee | tr. 173, 175 |
| 20/01/2012 | Yêu cầu giải trình nguyên nhân vượt hạn mức; đề xuất chờ mô hình mới thay vì giảm vị thế | CRO của CIO; Trưởng rủi ro thị trường của CIO tại London | tr. 174 |
| 23/01/2012 | Phê duyệt nâng tạm hạn mức VaR toàn ngân hàng từ 125 lên 140 triệu USD | CEO và CRO ngân hàng | tr. 176 |
| 27/01/2012 | **Lỗi bắt đầu:** mô hình VaR mới có hiệu lực, tính bằng bảng tính nhập tay; VaR của CIO giảm ngay từ 132 xuống 66 triệu USD | Người thiết kế kiêm vận hành mô hình | tr. 180, 184 |
| 30/01/2012 | Phê duyệt chính thức mô hình mới kèm kế hoạch khắc phục không có ngày hoàn thành; đề xuất hạ hạn mức VaR của CIO từ 95 xuống 70 triệu USD không được thực hiện | MRG (thuộc Văn phòng Rủi ro và Phát triển Mô hình) | tr. 179, 182 |
| 01–03/2012 | Quy mô danh nghĩa ròng của SCP tăng từ 51 lên 157 tỷ USD mà VaR không vượt hạn mức | Nhà giao dịch SCP | tr. 183 |
| 18/04/2012 | **Được phát hiện:** lỗi dữ liệu thị trường làm VaR bị báo thấp khoảng 10 triệu USD trong 5 ngày; người vận hành mô hình phát hiện kết quả sai trong khoảng 04–05/2012 | Trưởng rủi ro thị trường của CIO tại London; người thiết kế mô hình | tr. 183, 184 |
| 10/05/2012 | **Được xử lý:** thu hồi mô hình VaR mới, quay lại mô hình cũ | Ngân hàng (ban lãnh đạo) | tr. 8, 153 |
| 13/07/2012 | Khai báo lại báo cáo tài chính quý 1/2012, thêm 660 triệu USD lỗ SCP | Ngân hàng | tr. 6 |

**Thời gian phát hiện:** từ 27/01/2012 (mô hình lỗi có hiệu lực) đến 18/04/2012 (lần đầu phát hiện lỗi dữ liệu) là 82 ngày, khoảng 12 tuần. Tính đến khi xử lý (10/05/2012) là 104 ngày, khoảng 15 tuần.

## Phần A – Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Năm 2012, bộ phận CIO của JPMorgan Chase (quản lý 350 tỷ USD tiền gửi dư) dùng mô hình VaR mới để chấm dứt tình trạng vượt hạn mức VaR; dưới áp lực của lần vượt hạn mức, mô hình được phê duyệt và đưa vào dùng trước khi các yêu cầu khắc phục (tự động hóa việc tính toán) hoàn thành, khiến con số VaR báo cáo giảm 50% so với mô hình cũ và quy mô danh mục tăng gấp ba, dẫn tới khoản lỗ ít nhất 6,2 tỷ USD. | Báo cáo PSI 2013: CIO quản lý "$350 billion in excess deposits" và lỗ "at least $6.2 billion" (tr. 1); mô hình mới chấm dứt tình trạng vượt hạn mức (tr. 165); phê duyệt vội trước khi hoàn thành khắc phục (tr. 179, 184); VaR giảm từ 132 xuống 66 triệu USD (tr. 180); danh mục tăng từ 51 lên 157 tỷ USD (tr. 183). |
| 2 | Lỗi gì tồn tại? | **Lỗi:** việc tính VaR được làm thủ công, dữ liệu giao dịch được nhập tay vào bảng tính nên rất dễ sai; công thức và mã trong bảng tính lại bị sửa đổi liên tục, dẫn tới lỗi tính toán. **Hệ quả:** con số VaR bị báo thấp hơn cả mức mà chính mô hình mới lẽ ra phải cho ra. | Báo cáo PSI 2013: (1) người vận hành mô hình phải "manually enter data into multiple spreadsheets each trading day", và "problems with how the spreadsheets integrated that data produced faulty VaR results" (tr. 184). (2) MRG ghi nhận việc tính VaR "was being done on spreadsheets using a manual process and it was therefore 'error prone' and 'not easily scalable'" (tr. 184). (3) "Data were uploaded manually without sufficient quality control. Spreadsheet-based calculations were conducted with insufficient controls and frequent formula and code changes were made" (tr. 184). (4) Mô hình có "calculation errors involving hazard rates and correlation estimates that improperly lowered the VaR results" (tr. 185). (5) Các lỗi vận hành này "gave rise to understated VaR results, which continued undetected for months" (tr. 184). |
| 3 | Ai đã thấy, khi nào? | Nhiều chức danh đã thấy dấu hiệu: **CRO của CIO** (20/01/2012): yêu cầu giải trình lần vượt hạn mức thứ ba. **Operating Committee** (20/01/2012): nhận thông báo VaR vượt hạn mức ngày thứ tư liên tiếp. **CEO và CRO ngân hàng** (23/01/2012): nâng tạm hạn mức, trả lời "I approve". **MRG** (cuối 01/2012): phát hiện vấn đề vận hành và toán học, gọi là "error prone". **OCC** (01/2012): nhận email nhưng không hỏi gì. **Nguyên CRO ngân hàng** (28/01/2012): hỏi "Why is the CIO VAR so elevated?" rồi không làm gì thêm. **Trưởng rủi ro thị trường CIO tại London** (18/04/2012): phát hiện lỗi dữ liệu thị trường. **Người thiết kế mô hình** (04–05/2012): phát hiện kết quả VaR sai. | Báo cáo PSI 2013: "third consecutive breach notice" (tr. 174); "fourth consecutive day" (tr. 175); "I approve" (tr. 176); "Why is the CIO VAR so elevated?" (tr. 178); "error prone" (tr. 184); OCC "asked no questions" (tr. 180); lỗi dữ liệu 18/04/2012 (tr. 183); phát hiện sai "until April or May 2012" (tr. 184). |
| 4 | Quyết định nào đã không được ra? | Quyết định lẽ ra phải được đưa ra: **chưa phê duyệt việc đưa mô hình VaR mới vào sử dụng**, vì đã phát hiện các vấn đề về vận hành và toán học; cần có kế hoạch khắc phục chi tiết với ngày hoàn thành cụ thể, và **chỉ đưa mô hình vào sử dụng sau khi các vấn đề này đã được khắc phục xong**. | Báo cáo PSI Thượng viện Mỹ, 15/3/2013 (S. Hrg. 113-96): MRG phát hiện "operational and mathematical problems", yêu cầu kế hoạch khắc phục kèm ngày hoàn thành; không có ngày nào được đặt và kế hoạch không bao giờ hoàn thành (tr. 179). Ngày 30/01/2012 mô hình được phê duyệt và đưa vào dùng ngay "prior to the specified corrective actions being completed" (tr. 179). Email nội bộ: "implement the new model even before the MRG review is completed" (tr. 179). OCC: "should have been completed before the model was placed into use" (tr. 179). CIO yêu cầu "keep the pressure" lên bộ phận thẩm định (tr. 175). "Neither the Model Review Group nor CIO Risk followed up to determine whether the automation had in fact taken place" (tr. 184). |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | **Steward** – chức danh: **Trưởng Văn phòng Rủi ro và Phát triển Mô hình của công ty mẹ**. Lý do: văn phòng này giám sát việc phát triển các mô hình và chỉ số rủi ro, vốn; chính họ thẩm định mô hình VaR mới và chỉ ra các vấn đề toán học. Nếu để CIO giữ quyết định này thì CIO vừa là bên xây dựng mô hình vừa là bên hưởng lợi từ mức VaR thấp hơn — xung đột lợi ích rõ ràng. | Báo cáo PSI 2013: "head of the holding company's Model Risk and Development office which oversees development of risk and capital models and metrics" (tr. 20); MRG "part of its risk division" đã phát hiện vấn đề (tr. 179); CIO coi việc đổi mô hình là cách tạo kết quả rủi ro "lower – as opposed to simply more accurate" (tr. 169–171); "CIO relied on the model creator, who reported to the front office, to operate the model" (tr. 184). |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | **Kiểu 2 – Chính sách không ai thực thi.** MRG phê duyệt mô hình kèm điều kiện phải khắc phục, nhưng CIO không đặt ngày cũng không sửa trước khi đưa vào dùng, và MRG không theo dõi xem mô hình đã được sửa chưa. **Dấu hiệu đo được:** VaR theo mô hình mới thấp hơn mô hình cũ từ 30–50% liên tục suốt 4 tháng; theo thông lệ, mô hình mới phải chạy song song vài tháng để so sánh, nếu làm thì độ lệch này đã hiện ra ngay. | Báo cáo PSI 2013: "No dates were set for completing the action plans" và chúng "were, in fact, never completed" (tr. 179); "neither the Model Review Group nor CIO Risk followed up" (tr. 184); "normally, a new model is run concurrently with an existing model for several months" (tr. 179–180); "the VaR remained between 30 and 50% lower than it would have been under the prior model" (tr. 181–182). |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | **Trực tiếp:** lỗ giao dịch ít nhất 6,2 tỷ USD (khoảng 45% lợi nhuận trước thuế đến tháng 9/2012), có thể thêm 1 tỷ USD. Khoảng ước tính: **6,2–7,2 tỷ USD**; giả định khoản 1 tỷ "có thể lỗ thêm" thực sự xảy ra. **Làm lại:** thu hồi mô hình mới (10/05/2012), quay về mô hình cũ, sửa lần ba; khai báo lại báo cáo tài chính Q1/2012 (13/07/2012). Chi phí không được nêu trong báo cáo. **Cơ hội bị lỡ:** danh mục SCP được lập để phòng hộ rủi ro tín dụng nhưng trở thành nguồn gây lỗ; lỗ hơn 3 lần tổng doanh thu 5 năm đầu. Giá trị bảo vệ bị mất không được định lượng. | Báo cáo PSI 2013: "exceeded $6.2 billion, or approximately 45% of the bank's pre-tax earnings through September, with another $1 billion possible" (tr. 93); thu hồi mô hình ngày 10/05/2012 (tr. 8, 153); "revised the VaR model used for the CIO for a third time" (tr. 185); khai báo lại ngày 13/07/2012 (tr. 6, 150); SCP "hedge" chống "tail events" (tr. 42); "lost more than three times the revenues it produced in its first five years combined" (tr. 93). |

## Phần B – Thẻ kiểm soát

### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Chạy song song mô hình mới với mô hình cũ trước khi thay thế |
| Đặt ở đâu | Bước phê duyệt cuối trong quy trình thẩm định mô hình rủi ro |
| Ngưỡng hoặc điều kiện | Kết quả mô hình mới không lệch quá 15% so với mô hình cũ trong 60 ngày liên tiếp |
| Người ký (một chức danh) | Trưởng Văn phòng Rủi ro và Phát triển Mô hình |
| Tự động thế nào | Hệ thống rủi ro tự tính và so sánh hai mô hình mỗi ngày giao dịch; chặn áp dụng mô hình mới nếu chưa qua ngưỡng |
| Bằng chứng để lại | Log so sánh hằng ngày lưu trong hệ thống rủi ro; phiếu phê duyệt cuối có chữ ký điện tử |
| Dùng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | Chi phí: vận hành song song ~60 ngày × chi phí tính VaR/ngày (ước thấp). Rủi ro tránh được: lỗ ≥ 6,2 tỷ USD. Giả định: chi phí tính VaR/ngày < 1 triệu USD. Kết luận: dùng. |

### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Cảnh báo tự động khi VaR mới thấp hơn mô hình cũ quá 20% |
| Đặt ở đâu | Hệ thống báo cáo rủi ro thị trường hằng ngày |
| Ngưỡng hoặc điều kiện | VaR theo mô hình mới thấp hơn mô hình cũ từ 20% trở lên trong 3 ngày liên tiếp |
| Người ký (một chức danh) | Giám đốc Rủi ro (CRO) của ngân hàng |
| Tự động thế nào | Hệ thống rủi ro so sánh hai mô hình và gửi cảnh báo qua email cho CRO trong vòng 1 giờ sau khi tính xong |
| Bằng chứng để lại | Email cảnh báo tự động lưu trong hệ thống; bản ghi CRO đã đọc và phản hồi |
| Dùng làm không | Chi phí: thêm điều kiện so sánh vào hệ thống hiện có (một lần, thấp). Rủi ro tránh được: phát hiện sớm mô hình sai trước khi danh mục tăng. Giả định: hệ thống rủi ro có thể lưu kết quả song song. Kết luận: dùng. |

### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Phê duyệt mô hình chỉ có hiệu lực khi điều kiện kèm theo đã xong |
| Đặt ở đâu | Hệ thống quản lý mô hình (model inventory) |
| Ngưỡng hoặc điều kiện | Mọi điều kiện trong phiếu phê duyệt phải có ngày hoàn thành; mô hình bị khóa tự động nếu quá hạn mà điều kiện chưa xong |
| Người ký (một chức danh) | Trưởng Văn phòng Rủi ro và Phát triển Mô hình |
| Tự động thế nào | Hệ thống model inventory tự khóa mô hình vào ngày hết hạn; mở khóa chỉ sau khi người ký xác nhận điều kiện đã hoàn thành |
| Bằng chứng để lại | Lịch sử trạng thái mô hình (khóa/mở) trong model inventory; phiếu xác nhận điều kiện đã hoàn thành |
| Dùng làm không | Chi phí: thêm trường ngày hết hạn và logic khóa vào model inventory (một lần). Rủi ro tránh được: mô hình lỗi không thể dùng sản xuất. Giả định: có hệ thống model inventory tập trung. Kết luận: dùng. |

## Đề xuất của nhóm

Kiểm soát rẻ nhất mà vẫn chặn được sự cố là **Thẻ 3** (chốt ngày hoàn thành điều kiện phê duyệt). Lý do: chỉ cần thêm một trường ngày và logic khóa vào hệ thống model inventory có sẵn — không cần phần cứng mới, không cần chạy song song. Nếu thẻ này có từ đầu, mô hình bị khóa tự động ngày 30/01/2012 vì điều kiện tự động hóa chưa xong, và sự cố không xảy ra.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| Thêm trường ngày hết hạn điều kiện vào model inventory | Trưởng Văn phòng Rủi ro và Phát triển Mô hình | Trước lần đổi mô hình tiếp theo | Cao |
| Bật logic khóa tự động mô hình khi quá hạn | Trưởng Văn phòng Rủi ro và Phát triển Mô hình | Cùng lúc với trên | Cao |
| Chạy thử song song mô hình hiện tại 60 ngày | Trưởng Văn phòng Rủi ro và Phát triển Mô hình | 60 ngày kể từ ngày áp dụng | Vừa |
