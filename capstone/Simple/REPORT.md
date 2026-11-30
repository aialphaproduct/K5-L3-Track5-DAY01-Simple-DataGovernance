# Báo cáo nhóm – Mổ xẻ một sự cố

Mỗi kết luận trỏ tới một chi tiết có ngày hoặc nguồn trong hồ sơ. Chấm theo [`Rubric.md`](../../Rubric.md).

- **Nhóm:** Simple (lớp E305)
- **Thành viên:** Nguyễn Trường Thành (2A202603512), Lưu Thanh Mỹ (2A202603532)
- **Ca được giao:** Ca 2 – London Whale (JPMorgan Chase, 2012)

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

Người đọc chỉ đọc phần này vẫn phải biết chuyện gì xảy ra và cần làm gì. Đưa kết luận lên đầu, chi tiết để ở dưới.

- **Kết luận:** sự cố xảy ra vì quyết định nào chưa ai ra? .
- **Con số đáng chú ý nhất:** thiệt hại hoặc độ trễ phát hiện, kèm khoảng ước đoán. .
- **Đề nghị:** chức danh nào phê duyệt kiểm soát nào, trước ngày nào. .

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
| 3 | Ai đã thấy, khi nào? | Nhiều chức danh đã thấy dấu hiệu:<br>• **Giám đốc Rủi ro (CRO) của CIO**, 20/01/2012: yêu cầu giải trình nguyên nhân lần vượt hạn mức thứ ba liên tiếp đã được báo lên CEO.<br>• **Ủy ban Điều hành (Operating Committee)**, 20/01/2012: nhận thông báo từ bộ phận Báo cáo Rủi ro Thị trường (MRM Reporting) rằng VaR toàn ngân hàng vượt hạn mức ngày thứ tư liên tiếp.<br>• **CEO và Giám đốc Rủi ro (CRO) của ngân hàng**, 23/01/2012: nhận đề nghị nâng tạm hạn mức VaR toàn ngân hàng từ 125 lên 140 triệu USD và trả lời "I approve".<br>• **Nhóm Thẩm định Mô hình (MRG)**, cuối 01/2012: phát hiện các vấn đề vận hành và toán học, ghi nhận quy trình bảng tính thủ công là "error prone".<br>• **Cơ quan giám sát OCC**, 01/2012: nhận bản sao email nội bộ về việc đổi mô hình nhưng không hỏi gì.<br>• **Nguyên Giám đốc Rủi ro của ngân hàng**, 28/01/2012: hỏi "Why is the CIO VAR so elevated?" nhưng không làm gì thêm.<br>• **Trưởng rủi ro thị trường của CIO tại London**, 18/04/2012: phát hiện lỗi dữ liệu thị trường làm VaR bị báo thấp khoảng 10 triệu USD trong 5 ngày.<br>• **Người thiết kế và vận hành mô hình**, 04–05/2012: lúc này mới phát hiện kết quả VaR sai.<br>**Điểm chung 1 (thấy VaR vượt hạn mức: CRO của CIO, Operating Committee, CEO, CRO ngân hàng, nguyên CRO):** CRO của CIO và Trưởng rủi ro thị trường tại London thúc đẩy áp dụng mô hình mới; CEO và CRO ngân hàng nâng tạm hạn mức để xử lý tình trạng vượt; nguyên CRO và Operating Committee chỉ hỏi hoặc nhận thông báo rồi không làm gì thêm. Không ai ra lệnh giảm vị thế để chặn rủi ro.<br>**Điểm chung 2 (thấy lỗi mô hình: MRG, người thiết kế mô hình):** sau khi phê duyệt, không ai kiểm tra xem các lỗi đã được sửa chưa và khi nào sửa, kể cả MRG. | Báo cáo PSI 2013: CRO của CIO yêu cầu giải trình "third consecutive breach notice" (tr. 174); thông báo cho Operating Committee "breached its $125mm limit for the fourth consecutive day" (tr. 175); CEO và CRO ngân hàng trả lời "I approve" (tr. 176); nguyên CRO hỏi "Why is the CIO VAR so elevated?" (tr. 178); MRG phát hiện vấn đề (tr. 179) và gọi quy trình là "error prone" (tr. 184); OCC nhận email nhưng "asked no questions" (tr. 180); lỗi dữ liệu thị trường ngày 18/04/2012 (tr. 183); người vận hành mô hình phát hiện kết quả sai "until April or May 2012" (tr. 184). Điểm chung 1: "The Subcommittee could identify no significant action taken by the bank to reduce the VaR other than by changing the model" (tr. 175); ngân hàng "elected to raise the bankwide VaR limit on a temporary basis" (tr. 176). Điểm chung 2: "neither the Model Review Group nor CIO Risk followed up to determine whether the automation had in fact taken place" (tr. 184). |
| 4 | Quyết định nào đã không được ra? | Quyết định lẽ ra phải được đưa ra: **chưa phê duyệt việc đưa mô hình VaR mới vào sử dụng**, vì đã phát hiện các vấn đề về vận hành và toán học; cần có kế hoạch khắc phục chi tiết với ngày hoàn thành cụ thể, và **chỉ đưa mô hình vào sử dụng sau khi các vấn đề này đã được khắc phục xong**. | Báo cáo PSI Thượng viện Mỹ, 15/3/2013 (S. Hrg. 113-96): (1) Nhóm Thẩm định Mô hình (MRG) phát hiện "operational and mathematical problems", yêu cầu kế hoạch khắc phục kèm ngày hoàn thành; không có ngày nào được đặt và kế hoạch không bao giờ hoàn thành (tr. 179). (2) Ngày 30/01/2012 mô hình được phê duyệt và đưa vào dùng ngay, "prior to the specified corrective actions being completed" (tr. 179). (3) Email nội bộ thống nhất "implement the new model even before the MRG review is completed" (tr. 179). (4) OCC sau đó đánh giá các kế hoạch khắc phục là yêu cầu thiết yếu "should have been completed before the model was placed into use" (tr. 179). (5) Phía CIO yêu cầu "keep the pressure" lên bộ phận thẩm định để đẩy nhanh phê duyệt (tr. 175). (6) Điều kiện của phê duyệt: MRG đưa ra "action plan requiring CIO to upgrade its infrastructure to enable the VaR calculation to be automated contemporaneously with the model's approval" (tr. 184). (7) "Neither the Model Review Group nor CIO Risk followed up to determine whether the automation had in fact taken place"; "Contrary to the action plan contained in the model approval, the process was never automated" (tr. 184). (8) OCC: nếu phê duyệt không bị vội vàng, CIO đã phải "derisk"; đó là lúc "the model reviewers should have held firm" (tr. 183). |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | **Steward** · chức danh: **Trưởng Văn phòng Rủi ro và Phát triển Mô hình (Head of Model Risk and Development) của công ty mẹ**. Lý do: văn phòng này giám sát việc phát triển các mô hình và chỉ số rủi ro, vốn; chính họ thẩm định mô hình VaR mới và chỉ ra các vấn đề toán học của nó. Nếu để CIO giữ quyết định này thì CIO vừa là bên xây dựng mô hình vừa là bên hưởng lợi từ mức VaR thấp hơn, nên dễ thiên vị mô hình mới (xung đột lợi ích). | Báo cáo PSI 2013: (1) chức danh và nhiệm vụ: "head of the holding company's Model Risk and Development office which oversees development of risk and capital models and metrics" (tr. 20). (2) Mọi mô hình VaR "were supposed to be reviewed and approved by its internal Model Review Group, which was part of its risk division"; MRG đã phát hiện các vấn đề vận hành và toán học (tr. 179). (3) Phía CIO muốn mô hình mới để giảm VaR và RWA; Thượng viện kết luận CIO coi việc đổi mô hình là cách tạo kết quả rủi ro "lower – as opposed to simply more accurate" (tr. 169–171). (4) Thực tế mô hình do phía kinh doanh vận hành: "CIO relied on the model creator, who reported to the front office, to operate the model" (tr. 184). |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | **Kiểu 2 · Chính sách không ai thực thi.** MRG phê duyệt mô hình kèm điều kiện phải khắc phục (có kế hoạch và ngày hoàn thành), nhưng phía CIO không đặt ngày cũng không sửa trước khi đưa vào dùng, và MRG cùng các bên khác không theo dõi xem mô hình đã được sửa chưa. Quy tắc có trên giấy nhưng không ai buộc làm theo.<br>**Đã loại:** kiểu 1 (có người quyết: MRG thẩm định và nhiều người quyết định áp dụng); kiểu 4 (mô hình mới có mục đích rõ và được mong đợi, không phải vì không chứng minh được giá trị).<br>**Dấu hiệu đo được:** VaR theo mô hình mới thấp hơn mô hình cũ từ 30% đến 50% liên tục suốt 4 tháng (27/01 đến 05/2012). Theo thông lệ, mô hình mới phải chạy song song với mô hình cũ vài tháng để so sánh; nếu quy tắc này được thực thi, độ lệch này đã hiện ra ngay. | Báo cáo PSI 2013: (1) mọi mô hình VaR "were supposed to be reviewed and approved by its internal Model Review Group" (tr. 179). (2) Kế hoạch khắc phục yêu cầu tự động hóa, nhưng "No dates were set for completing the action plans" và chúng "were, in fact, never completed" (tr. 179); "neither the Model Review Group nor CIO Risk followed up" (tr. 184). (3) OCC: các mô hình VaR "were not properly reviewed internally" (tr. 180). (4) Thông lệ: "normally, a new model is run concurrently with an existing model for several months"; ngân hàng "not proud" về việc kiểm thử không đầy đủ (tr. 179–180). (5) "the VaR remained between 30 and 50% lower than it would have been under the prior model" cho tới khi bỏ mô hình vào 05/2012 (tr. 181–182). |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | **Trực tiếp:** lỗ giao dịch ít nhất 6,2 tỷ USD trong năm 2012 (khoảng 45% lợi nhuận trước thuế của ngân hàng tính đến tháng 9), có thể lỗ thêm khoảng 1 tỷ USD. Khoảng ước tính: **6,2 đến khoảng 7,2 tỷ USD**, giả định khoản 1 tỷ USD "có thể lỗ thêm" thực sự xảy ra. Khoản 660 triệu USD khai báo lại đã nằm trong con số 6,2 tỷ, không cộng thêm.<br>**Làm lại:** xây lại mô hình VaR của CIO (bỏ mô hình mới ngày 10/05/2012, quay về mô hình cũ, rồi sửa mô hình lần thứ ba khoảng 4 tháng sau); khai báo lại báo cáo tài chính quý 1/2012 ngày 13/07/2012. Báo cáo không nêu chi phí: **không có số liệu**.<br>**Cơ hội bị lỡ:** danh mục SCP được lập ra để làm "bảo hiểm" (phòng hộ) cho rủi ro tín dụng của ngân hàng, nhưng lại trở thành nguồn gây lỗ; danh mục này lỗ hơn 3 lần tổng doanh thu nó tạo ra trong 5 năm đầu. Giá trị bảo vệ bị mất không được định lượng: **không có số liệu**. | Báo cáo PSI 2013: (1) "year-to-date losses from the whale trades exceeded $6.2 billion, or approximately 45% of the bank's pre-tax earnings through September, with another $1 billion possible" (tr. 93); bảng lỗ lũy kế cho thấy khoản khai báo lại 660 triệu USD nằm trong tổng 6,2 tỷ (tr. 94). (2) Thu hồi mô hình VaR mới ngày 10/05/2012 (tr. 8, 153); "revised the VaR model used for the CIO for a third time" (tr. 185). (3) Ngày 13/07/2012 ngân hàng "restated its first quarter earnings" (tr. 6, 150). (4) SCP "was intended generally to offset some of the credit risk that JPMorgan faces", là "hedge" chống "tail events" (tr. 42). (5) "the SCP book has lost more than three times the revenues it produced in its first five years combined" (tr. 93). |

## Phần B – Thẻ kiểm soát

### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | . |
| Đặt ở đâu | . |
| Ngưỡng hoặc điều kiện | . |
| Người ký (một chức danh) | . |
| Tự động thế nào | . |
| Bằng chứng để lại | . |
| Dùng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | . |

### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | . |
| Đặt ở đâu | . |
| Ngưỡng hoặc điều kiện | . |
| Người ký (một chức danh) | . |
| Tự động thế nào | . |
| Bằng chứng để lại | . |
| Dùng làm không | . |

### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | . |
| Đặt ở đâu | . |
| Ngưỡng hoặc điều kiện | . |
| Người ký (một chức danh) | . |
| Tự động thế nào | . |
| Bằng chứng để lại | . |
| Dùng làm không | . |

## Đề xuất của nhóm

Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố", và lý do (một đoạn ngắn):

.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| . | . | . | . |