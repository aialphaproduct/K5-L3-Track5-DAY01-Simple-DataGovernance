# Bản đồ vai trò – Simple (E305)

> Ca được giao: Ca 2 – London Whale (JPMorgan Chase, 2012)
> Dữ liệu sử dụng: Bảng doanh thu theo kênh và Bảng dữ liệu chuyển di của CaseCo (hư cấu).

## Bảng doanh thu theo kênh

| Mục | Nội dung |
|---|---|
| Owner (một chức danh) | Giám đốc Kinh doanh (Chief Commercial Officer) |
| Steward | Trưởng bộ phận Phân tích dữ liệu kinh doanh |
| Custodian | Trưởng bộ phận Kỹ thuật dữ liệu (Data Engineering) |
| Consumer | Nhóm Lập kế hoạch doanh thu; Nhóm Tài chính nội bộ |
| Thuật ngữ Luật Dữ liệu tương ứng (chủ sở hữu, chủ quản; xem trích luật 60/2024) | Owner = chủ sở hữu dữ liệu (Điều 2 Luật 60/2024); Steward = chủ quản dữ liệu, chịu trách nhiệm quản lý chất lượng và tuân thủ |
| Vai trò theo Luật 91/2025, nếu là dữ liệu cá nhân | Bảng này là dữ liệu doanh thu tổng hợp theo kênh, không chứa thông tin cá nhân định danh trực tiếp – Luật 91/2025 không áp dụng trực tiếp; nếu doanh thu được phân tách đến cấp cá nhân thì CaseCo là Bên kiểm soát dữ liệu cá nhân |
| Dữ liệu này của ai? | CaseCo sở hữu; phát sinh từ hoạt động bán hàng qua các kênh (trực tiếp, đại lý, trực tuyến) |
| Ai được dùng, vào mục đích gì? | Nhóm Lập kế hoạch dùng để dự báo doanh thu quý; Nhóm Tài chính dùng để đối soát ngân sách; không chia sẻ ra ngoài CaseCo |
| Thế nào là dùng đúng? | Truy cập qua hệ thống BI nội bộ; không xuất file thô ra ngoài mạng công ty; mọi thay đổi phải có phê duyệt của Steward |
| Hỏng thì ai sửa, ai ký? | Custodian (Data Engineering) sửa lỗi kỹ thuật/pipeline; Steward ký xác nhận dữ liệu đã được phục hồi đúng; Owner ký nếu thiệt hại ảnh hưởng quyết định kinh doanh |
| Câu nào nhóm chưa trả lời được? | Chưa rõ: ai là Owner khi CCO vắng mặt (cần chính sách ủy quyền); mức độ phân tách doanh thu xuống cấp cá nhân khách hàng có kích hoạt Luật 91/2025 không |

## Bảng dữ liệu chuyển di

| Mục | Nội dung |
|---|---|
| Owner (một chức danh) | Giám đốc Chuyển đổi số (Chief Digital Officer) |
| Steward | Trưởng bộ phận Quản trị dữ liệu (Data Governance Lead) |
| Custodian | Trưởng bộ phận Kỹ thuật dữ liệu (Data Engineering) |
| Consumer | Nhóm Dự án chuyển đổi hệ thống; Kiểm toán nội bộ |
| Thuật ngữ Luật Dữ liệu tương ứng (chủ sở hữu, chủ quản; xem trích luật 60/2024) | Owner = chủ sở hữu dữ liệu (Điều 2 Luật 60/2024); Steward = chủ quản dữ liệu, chịu trách nhiệm kiểm soát toàn vẹn trong quá trình di chuyển |
| Vai trò theo Luật 91/2025, nếu là dữ liệu cá nhân | Nếu bảng chuyển di bao gồm hồ sơ nhân viên hoặc khách hàng: CaseCo là Bên kiểm soát dữ liệu cá nhân (Điều 4 Luật 91/2025); phải có hợp đồng xử lý dữ liệu với đơn vị nhận nếu chuyển ra ngoài CaseCo; người lao động/khách hàng là chủ thể dữ liệu, không phải vai trò quản trị |
| Dữ liệu này của ai? | CaseCo sở hữu; phát sinh trong quá trình di chuyển hệ thống từ hạ tầng cũ sang hạ tầng mới |
| Ai được dùng, vào mục đích gì? | Nhóm Dự án dùng để xác minh tính toàn vẹn sau migration; Kiểm toán nội bộ dùng để đánh giá rủi ro quá trình chuyển đổi; không dùng cho mục đích vận hành thường ngày sau khi migration xong |
| Thế nào là dùng đúng? | Chỉ truy cập trong thời gian dự án còn hiệu lực; lưu trữ có thời hạn (xóa sau khi migration được xác nhận thành công và kiểm toán hoàn tất); mã hóa khi truyền |
| Hỏng thì ai sửa, ai ký? | Custodian (Data Engineering) chạy lại pipeline migration hoặc khôi phục từ snapshot; Steward ký xác nhận kiểm đếm bản ghi khớp trước và sau; Owner ký quyết định tiếp tục hay dừng dự án nếu dữ liệu không thể phục hồi |
| Câu nào nhóm chưa trả lời được? | Chưa rõ: thời hạn lưu trữ cụ thể sau migration là bao lâu (cần chính sách retention); nếu có dữ liệu cá nhân trong bảng chuyển di thì cần đánh giá tác động (DPIA) theo Luật 91/2025 hay không |

## Tự kiểm trước khi nộp

- [x] Không ô owner nào ghi tên một phòng ban.
- [x] Data Engineering không là owner của bảng nào.
- [x] Bảng chuyển di có ghi vai trò theo Luật 91/2025.
- [x] Hành khách (chủ thể dữ liệu) không bị ghi là một vai trò quản trị.
- [x] Dòng cuối có ít nhất một câu: câu chưa trả lời được là chỗ cần governance.
