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
| . | Lỗi bắt đầu | . | . |
| . | . | . | . |
| . | Được phát hiện | . | . |
| . | Được xử lý | . | . |

## Phần A – Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | . | . |
| 2 | Lỗi gì tồn tại? | . | . |
| 3 | Ai đã thấy, khi nào? | . | . |
| 4 | Quyết định nào đã không được ra? | Quyết định lẽ ra phải được đưa ra: **chưa phê duyệt việc đưa mô hình VaR mới vào sử dụng**, vì đã phát hiện các vấn đề về vận hành và toán học; cần có kế hoạch khắc phục chi tiết với ngày hoàn thành cụ thể, và **chỉ đưa mô hình vào sử dụng sau khi các vấn đề này đã được khắc phục xong**. | Báo cáo PSI Thượng viện Mỹ, 15/3/2013 (S. Hrg. 113-96): (1) Nhóm Thẩm định Mô hình (MRG) phát hiện "operational and mathematical problems", yêu cầu kế hoạch khắc phục kèm ngày hoàn thành; không có ngày nào được đặt và kế hoạch không bao giờ hoàn thành (tr. 179). (2) Ngày 30/01/2012 mô hình được phê duyệt và đưa vào dùng ngay, "prior to the specified corrective actions being completed" (tr. 179). (3) Email nội bộ thống nhất "implement the new model even before the MRG review is completed" (tr. 179). (4) OCC sau đó đánh giá các kế hoạch khắc phục là yêu cầu thiết yếu "should have been completed before the model was placed into use" (tr. 179). (5) Phía CIO yêu cầu "keep the pressure" lên bộ phận thẩm định để đẩy nhanh phê duyệt (sau tr. 174). |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | . | . |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | . | . |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bỏ lỡ (ước đoán ghi khoảng và giả định) | . | . |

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