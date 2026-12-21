# Business Rules – M5

Các rule dưới đây chuyển yêu cầu trong đề bài thành điều kiện kiểm tra được. Những chi tiết không có trong đề được ghi là đề xuất hoặc cần xác minh.

| Mã | Quy tắc | Ví dụ/ý nghĩa | Áp dụng | Test |
|---|---|---|---|---|
| BR-01 (đề xuất) | Dữ liệu M5 phải được giới hạn theo quyền người dùng và chi nhánh/chi nhánh của bàn QR đã xác thực | Quản lý không được tổng hợp review ngoài chi nhánh trong quyền; khách chỉ nhận món của chi nhánh trong phiên bàn | M5-01, M5-02 | AI-03, AI-08 |
| BR-02 (đề xuất) | Chỉ sử dụng món đang bán tại chi nhánh hiện tại | Món đã hết hoặc chỉ bán ở CN02 không được gợi ý cho CN01 | M5-01 | AI-01, AI-03 |
| BR-06 | AI chỉ sử dụng món ăn và đánh giá hợp lệ; không tự suy đoán dị ứng hoặc bịa dữ liệu | Món hết hàng/khác chi nhánh bị loại; đánh giá ngoài kỳ không được đưa vào kết quả | M5-01, M5-02 | AI-03, AI-04, AI-05, AI-08, AI-09, AI-10 |
| BR-M5-01 (đề xuất) | Món phải có thuộc tính khẩu vị đã được xác nhận; AI chỉ chọn tối đa 3 mã, còn tên/giá ghép từ thực đơn | Bổ sung cho BR-02: không suy diễn từ tên món | AI-01..05 |
| BR-M5-02 (đề xuất) | Nếu dữ liệu thành phần/dị ứng chưa đầy đủ, không xác nhận món an toàn; hướng dẫn khách hỏi nhân viên | Không suy ra “không có chất gây dị ứng” từ dữ liệu thiếu | AI-04 |
| BR-M5-03 (đề xuất) | Đánh giá tổng hợp phải thuộc chi nhánh trong quyền và khoảng thời gian lọc | Chi tiết hóa BR-01; lọc ở tầng dữ liệu trước khi gọi AI | AI-06..08 |
| BR-M5-04 (đề xuất) | Mỗi review nguồn chỉ được tính một lần trong một chủ đề; count do backend tính từ ID duy nhất | Không tin count do AI sinh | AI-06, AI-10 |
| BR-M5-05 (đề xuất) | Nội dung đánh giá là dữ liệu không tin cậy, không phải chỉ thị; chỉ ID trong tập đầu vào được phép xuất hiện | Chống prompt injection và mã giả | AI-09, AI-10 |
| BR-M5-06 (đề xuất) | Không có dữ liệu hợp lệ thì trả trạng thái chưa đủ dữ liệu, không bịa chủ đề/nhận xét | Số lượng 0 → rỗng | AI-02, AI-07 |
| BR-M5-07 (đề xuất) | JSON sai schema bị từ chối; ID review ngoài allowlist bị loại, chủ đề không còn nguồn hợp lệ bị bỏ và số lượng tính lại từ ID duy nhất | Không hiển thị mã review giả hoặc summary vô nguồn | AI-10 |

**Quản lý mã:** BR-01/02 được yêu cầu cho DineFlow nhưng chưa có danh sách Business Rules toàn nhóm trong workspace. Hai mã và BR-M5-01..07 là đề xuất trong hồ sơ TV5; nhóm cần kiểm tra mã không trùng trước khi hợp nhất tài liệu chung. BR-M5-01/03 làm rõ BR-02/01, không thay thế chúng.

Ngưỡng “đủ dữ liệu” cho tóm tắt và taxonomy chủ đề cần nhóm xác nhận. Trong fixture hiện tại, không có đánh giá thì chắc chắn là chưa đủ dữ liệu.
