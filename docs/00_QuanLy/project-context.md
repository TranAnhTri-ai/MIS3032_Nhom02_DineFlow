# project-context.md – Ngữ cảnh DineFlow cho AI

## Doanh nghiệp
DineFlow là hệ thống quản lý chuỗi nhà hàng gồm 3 chi nhánh. Theo đề bài, hiện nhà hàng dùng phiếu giấy gọi món, có nguy cơ bếp làm nhầm món. Hệ thống dự kiến có QR ordering, quản lý thực đơn, màn hình bếp, thanh toán, báo cáo doanh thu và ứng dụng AI.

## Vai trò và module
- TV5: Trần Anh Trí – QA + AI, phụ trách M5.
- M5: gợi ý món theo khẩu vị cho khách và tổng hợp đánh giá theo chủ đề cho quản lý.
- M1–M4 do các thành viên khác phụ trách; Test Plan chung có thể mô tả kiểm thử liên module nhưng không thay đặc tả của họ.

## Mã và quy tắc
- REQ-09 ↔ US-M5-01 ↔ M5-01: gợi ý món.
- REQ-10 ↔ US-M5-02 ↔ M5-02: tổng hợp đánh giá.
- BR-01 (đề xuất, cần đối chiếu mã nhóm): giới hạn dữ liệu theo quyền và chi nhánh/bàn QR đã xác thực.
- BR-02 (đề xuất, cần đối chiếu mã nhóm): chỉ dùng món đang bán tại chi nhánh hiện tại.
- BR-06: đầu vào phải hợp lệ; AI không tự tạo món, giá, thành phần, suy đoán dị ứng hoặc đánh giá.
- Dữ liệu thiếu về dị ứng: không kết luận an toàn; hướng dẫn khách hỏi nhân viên.
- Tên tài liệu theo kebab-case giống phần lớn tài liệu WashGo; nhật ký dùng mẫu `AI_Usage_Log_<Ten>.md`.

## Cách dùng
Đây là ngữ cảnh dựa trên đề bài, không phải xác nhận nghiệp vụ từ nhà hàng. Mọi số liệu, vai trò chi tiết, taxonomy món/đánh giá, SLA, quyền quản lý chi nhánh và chính sách lưu trữ cần xác minh với nhóm/giảng viên.
