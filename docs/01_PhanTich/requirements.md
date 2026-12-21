# Danh sách Requirements – phạm vi TV5

Người phụ trách: Trần Anh Trí (TV5 – QA + AI). Phiên bản 1.0 – phục vụ báo cáo lần 1. REQ-09 và REQ-10 được gán theo đề bài; mã REQ-01..08 thuộc các module khác chưa được đặc tả tại đây.

## Yêu cầu chức năng

| Mã | Requirement | Ưu tiên đề xuất | Module | Nguồn | User Story | Màn hình |
|---|---|---|---|---|---|---|
| REQ-09 | Khách chọn khẩu vị và chi nhánh; hệ thống chỉ gợi ý tối đa 3 món hợp lệ đang bán tại chi nhánh, có lý do dựa trên thuộc tính đã xác nhận | Cao | M5 | Đề bài | US-M5-01 | M5-01 |
| REQ-10 | Quản lý xem tổng hợp đánh giá hợp lệ trong phạm vi chi nhánh/quyền và thời gian, theo chủ đề, số lượng, tóm tắt và mã nguồn | Cao | M5 | Đề bài | US-M5-02 | M5-02 |

## Yêu cầu phi chức năng đề xuất

| Mã | Yêu cầu | Cách kiểm tra dự kiến | Trạng thái |
|---|---|---|---|
| NFR-M5-01 | Kết quả máy đọc được theo schema; dữ liệu hiển thị lấy từ nguồn chuẩn | Kiểm tra schema và đối chiếu dữ liệu | Đề xuất |
| NFR-M5-02 | Lỗi/timeout AI không làm mất luồng; hiển thị trạng thái lỗi hoặc fallback xác định | Kiểm thử lỗi dịch vụ | Đề xuất |
| NFR-M5-03 | Đánh giá gửi cho AI đã loại thông tin nhận dạng cá nhân | Review payload và kiểm thử dữ liệu | Đề xuất; cần xác minh chính sách |
| NFR-M5-04 | M5-01 chỉ trả tối đa 3 mã món trong tập đủ điều kiện | Kiểm tra hậu điều kiện | Đề xuất |

## Truy vết TV5

| REQ | User Story | Màn hình | Business Rule | Tình huống AI | Trạng thái |
|---|---|---|---|---|---|
| REQ-09 | US-M5-01 | M5-01 | BR-01 (đề xuất), BR-02 (đề xuất), BR-06, BR-M5-01..02 | AI-01..05 | Thiết kế; Not Run |
| REQ-10 | US-M5-02 | M5-02 | BR-01 (đề xuất), BR-06, BR-M5-03..07 | AI-06..10 | Thiết kế; Not Run |
