# Hiểu bài toán – TV5 Trần Anh Trí (QA + AI/M5)

## Bối cảnh và vấn đề

Trong bối cảnh ba chi nhánh dùng order giấy, khách cần tìm món phù hợp và quản lý cần đọc phản hồi khách theo chủ đề. M5 không thay nguồn menu/review; thông tin món, giá, branch và ID review cần truy nguyên từ dữ liệu được cấp. Chưa có tập dữ liệu đánh giá thật trong workspace.

Khách có thể mất thời gian cân nhắc; quản lý tốn công đọc review rời rạc; gợi ý sai hoặc summary không có nguồn có thể dẫn tới lựa chọn/ưu tiên cải thiện sai. Đây là tác động cần kiểm chứng, không phải kết quả đo hay số liệu chi phí.

## Module M5 giải quyết gì

M5-01 thiết kế gợi ý tối đa ba món đang bán theo khẩu vị tại branch hiện tại, không tự bịa món/giá và không cam kết dị ứng khi thiếu dữ liệu thành phần. M5-02 thiết kế tổng hợp review đúng branch/kỳ, kèm topic/count/summary/source IDs; input review là dữ liệu không tin cậy. BC1 chỉ có prompt/schema/guardrail và fixture prototype, không gọi AI thật.

## Người dùng và công việc

- Khách: chọn khẩu vị, xem lý do gợi ý và hỏi nhân viên khi có dị ứng.
- Quản lý: chọn branch/kỳ trong quyền, xem topic/count và review nguồn.
- QA/nhóm: kiểm tra thiết kế qua 10 tình huống mẫu; chưa chạy AI evaluation.

## Tiêu chí đo thành công

AC thiết kế kiểm tra tối đa ba món hợp lệ, không có món thì trạng thái rỗng, thiếu dữ liệu dị ứng có cảnh báo, review ngoài branch/kỳ không lọt vào summary, ID output allowlist. `ai-eval-set.json` có 10 case và trạng thái Not Run; không có kết quả đánh giá thật.

**Bằng chứng:** REQ-08/09, US-M5-01/02, BR-14..19, `03_FS/FS_M5_AI.md`, `04_Test/test-plan.md`, `ai-eval-set.json`, prototype tab M5. Thành viên cần xác nhận log AI và nội dung cá nhân.
