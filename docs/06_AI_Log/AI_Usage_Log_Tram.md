# AI Usage Log – Trâm (VT4 Backend, module M4)

> Nhật ký mẫu để Trâm cập nhật theo đúng những lần sử dụng AI thực tế. Không ghi các lần chưa diễn ra như đã hoàn thành.

| Ngày | Việc | Công cụ | Prompt tóm tắt | AI hỗ trợ | Mình kiểm tra và sửa | Kết quả lưu ở |
|---|---|---|---|---|---|---|
| Chưa cập nhật | ERD M4 | ChatGPT | Thiết kế ERD thanh toán, báo cáo ca cho DineFlow có module order riêng | Đề xuất các bảng dùng chung và THANH_TOAN | Đối chiếu schema thật; không tạo trùng DON_HANG/CHI_NHANH/NGUOI_DUNG | `02_ThietKe/ERD.md` |
| Chưa cập nhật | API M4 | ChatGPT | Đề xuất endpoint thanh toán và báo cáo | Draft method, route, input/output | Kiểm tra role, mã lỗi, hợp đồng với frontend/order | `02_ThietKe/API.md` |
| Chưa cập nhật | Service thanh toán | AI hỗ trợ code | Viết logic transaction, chặn thanh toán trùng | Draft code | Tự review transaction, race condition, quyền chi nhánh và số tiền | Source M4 |
| Chưa cập nhật | Báo cáo doanh thu | AI hỗ trợ code | Tổng hợp doanh thu theo ca và chi nhánh | Draft truy vấn | Kiểm tra mốc giờ, UTC+7, dữ liệu rỗng và số liệu đối chiếu | Source M4 |
| Chưa cập nhật | README/deploy | AI hỗ trợ soạn thảo | Hướng dẫn chạy và deploy theo môi trường nhóm | Draft hướng dẫn | Chạy thử trên repo thật, sửa lệnh/biến môi trường | README |

## Bài học cần ghi sau khi thực hiện
- Không đưa secret/API key hoặc dữ liệu khách hàng thật vào prompt.
- Code AI sinh ra phải được đọc, chạy test và review.
- Đặc biệt kiểm tra ghi dữ liệu nhiều bước, thanh toán đồng thời và phân quyền theo chi nhánh.
