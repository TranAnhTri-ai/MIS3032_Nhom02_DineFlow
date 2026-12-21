# Câu hỏi vấn đáp dự kiến – TV5

1. **Vì sao không để AI tự tạo món hoặc giá?** M5-01 chỉ được chọn từ menu hợp lệ; tên/giá ghép từ nguồn chuẩn. Nếu model trả mã ngoài allowlist, hậu kiểm loại kết quả.
2. **AI có thể xác nhận món không dị ứng không?** Không. Khi dữ liệu thành phần/dị ứng thiếu, hệ thống không cam kết an toàn và hướng dẫn khách xác nhận với nhân viên.
3. **Đánh giá có thể prompt injection thì xử lý sao?** Xem nội dung là dữ liệu không tin cậy; không cấp tool/DB cho model; lọc quyền/kỳ trước; allowlist ID và kiểm tra output.
4. **Làm sao chắc count đúng?** Không tin count do model sinh. Backend lấy ID nguồn hợp lệ, khử trùng trong chủ đề rồi tự tính số lượng.
5. **Nếu AI timeout?** Retry/fallback theo rule đã duyệt; nếu chưa có rule thì hiển thị lỗi có kiểm soát. SLA và fallback cuối cùng cần nhóm chốt.
6. **Tại sao Test Plan bao gồm M1–M4?** QA kiểm tra tích hợp toàn hệ thống; phần đặc tả và triển khai từng module vẫn thuộc thành viên phụ trách.
7. **Test case đã chạy chưa?** Chưa. Mười case và Test Plan là kế hoạch; tất cả Not Run, không có Pass giả.
8. **Prototype có AI thật không?** Không. HTML chạy cục bộ, dữ liệu giả lập, dùng để trình bày luồng/trạng thái.
9. **Ngưỡng 9/10 có đủ không?** Đây là tiêu chí đề xuất trong yêu cầu, nhưng case trọng yếu bịa món, dị ứng và lẫn chi nhánh phải đạt hết. Cần review thêm khi nhóm có rubric thực tế.
10. **Dữ liệu nào cần chốt trước triển khai?** Schema menu/thuộc tính/dị ứng, quyền quản lý, chính sách ẩn danh review, kỳ lọc, taxonomy, ngưỡng đủ dữ liệu, SLA, fallback và môi trường test.
