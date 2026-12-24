# AI USAGE LOG – Phan Quế Trâm (VT4 - Backend + DevOps)

> Nhật ký ghi nhận quá trình sử dụng AI trong việc phân tích, thiết kế và triển khai module M4 của dự án DineFlow. Chỉ cập nhật kết quả thực tế sau khi đã kiểm tra hoặc thực hiện công việc.

| Ngày | Công việc | Công cụ | Prompt tóm tắt | AI hỗ trợ | Mình kiểm tra và chỉnh sửa | Kết quả lưu ở |
|---|---|---|---|---|---|---|
| Chưa cập nhật | Phân tích và thiết kế ERD M4 | ChatGPT | Phân tích dữ liệu cần thiết cho chức năng thanh toán và báo cáo doanh thu ca trong DineFlow, có module Quản lý order riêng | Gợi ý các thuộc tính và mối quan hệ cần có cho bảng thanh toán; xác định các bảng dùng chung cần liên kết | Đối chiếu với ERD và CSDL chung của nhóm; kiểm tra khóa chính, khóa ngoại; tránh tạo trùng các bảng `DON_HANG`, `CHI_NHANH`, `NGUOI_DUNG` | `02_ThietKe/ERD.md` |
| Chưa cập nhật | Đặc tả chức năng M4 | ChatGPT | Viết và rà soát FS cho chức năng thanh toán đơn hàng và báo cáo doanh thu ca | Hỗ trợ xác định luồng xử lý, trường dữ liệu, quy tắc nghiệp vụ, phân quyền và trường hợp lỗi | Đối chiếu yêu cầu nhóm; loại bỏ chức năng báo cáo doanh thu toàn chuỗi vì không thuộc phạm vi M4; kiểm tra lại nội dung và mã truy vết | `02_ThietKe/FS_THANHTOANBAOCA.md` |
| Chưa cập nhật | Thiết kế API M4 | ChatGPT | Đề xuất API thanh toán đơn hàng và API báo cáo doanh thu ca | Gợi ý endpoint, phương thức HTTP, dữ liệu đầu vào, đầu ra và mã lỗi | Kiểm tra quyền truy cập, dữ liệu trả về, phạm vi chi nhánh và sự thống nhất với module Quản lý order | `02_ThietKe/API.md` |
| Chưa cập nhật | Xây dựng service thanh toán | ChatGPT / AI hỗ trợ code | Hỗ trợ viết logic thanh toán đơn hàng, kiểm tra trạng thái và ngăn thanh toán trùng | Gợi ý cách xử lý nghiệp vụ, transaction và kiểm tra dữ liệu trước khi ghi nhận thanh toán | Đọc và kiểm tra code; đối chiếu số tiền với CSDL; kiểm tra quyền theo chi nhánh, thanh toán trùng và tính toàn vẹn dữ liệu | Source code M4 |
| Chưa cập nhật | Xây dựng service báo cáo doanh thu ca | ChatGPT / AI hỗ trợ code | Hỗ trợ xây dựng chức năng tổng hợp doanh thu theo ngày, ca và phương thức thanh toán | Gợi ý cách truy vấn dữ liệu thanh toán, tính tổng doanh thu, số đơn, tiền mặt và chuyển khoản | Kiểm tra mốc thời gian ca, múi giờ UTC+7, chỉ tính giao dịch thành công, dữ liệu rỗng và kết quả tính toán | Source code M4 |
| Chưa cập nhật | Kiểm thử chức năng M4 | ChatGPT | Hỗ trợ xây dựng các trường hợp kiểm thử cho thanh toán và báo cáo doanh thu ca | Gợi ý các trường hợp kiểm thử hợp lệ, không hợp lệ và kiểm tra phân quyền | Đối chiếu với FS; thực hiện kiểm thử trên hệ thống và chỉ ghi nhận Pass/Fail khi có kết quả thực tế | `04_Test/test-cases-M4.xlsx` |
| Chưa cập nhật | README và hướng dẫn chạy dự án | ChatGPT | Hỗ trợ soạn hướng dẫn cài đặt, chạy và cấu hình module M4 theo dự án chung | Gợi ý cấu trúc nội dung và các bước hướng dẫn | Kiểm tra lại lệnh chạy, biến môi trường và đường dẫn theo repository thực tế của nhóm | `README.md` |

## Bài học rút ra sau quá trình sử dụng AI

- Không cung cấp mật khẩu, API key, thông tin đăng nhập hoặc dữ liệu khách hàng thật cho AI.
- Nội dung và code do AI đề xuất chỉ mang tính hỗ trợ, cần đối chiếu với yêu cầu và cấu trúc dự án thực tế.
- Không tự ý tạo thêm bảng hoặc chức năng khi các nội dung đó đã thuộc module khác.
- Đặc biệt kiểm tra transaction khi ghi nhận thanh toán, tránh trường hợp một đơn bị thanh toán nhiều lần.
- Kiểm tra quyền truy cập theo vai trò và chi nhánh ở phía backend.
- Kiểm tra chính xác thời gian thanh toán, mốc giờ ca và múi giờ UTC+7 khi tổng hợp doanh thu.
- Chỉ ghi nhận chức năng đã hoàn thành sau khi có code thực tế và kết quả kiểm thử tương ứng.

**Lưu ý:** Nhật ký cần được cập nhật theo từng lần sử dụng AI thực tế. Không đánh dấu hoàn thành hoặc ghi kết quả kiểm thử nếu công việc chưa được thực hiện.
