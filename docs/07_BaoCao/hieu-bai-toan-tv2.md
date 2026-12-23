# Hiểu bài toán – TV2 Trần Hoài Nam (BA/M2)

## Bối cảnh và vấn đề

Đề bài xác nhận ba chi nhánh dùng order giấy và bếp thường làm nhầm món. Việc chuyển thông tin từ khách qua phục vụ tới bếp có nguy cơ thiếu món, số lượng hoặc ghi chú; chưa có số liệu vận hành đã khảo sát để định lượng thời gian/chi phí. AS-IS/TO-BE trong hồ sơ mô tả quy trình dự kiến, không phải quan sát thực địa.

Thông tin chưa rõ làm tăng thời gian hỏi lại, chi phí nhân công/giấy và nguyên liệu khi món phải làm lại; chưa có số tiền/tần suất thực tế nên không gán baseline.

## Module M2 giải quyết gì

M2 quản lý danh mục và món, mô tả, giá, thuộc tính khẩu vị và trạng thái còn/hết theo chi nhánh. M2 cung cấp một nguồn menu để khách M3 đặt món và M5 lọc gợi ý. Chính sách giá snapshot lúc tạo order là đề xuất cần xác nhận với TV3/TV4.

## Người dùng và công việc

- Quản lý chi nhánh: cập nhật món, giá và trạng thái bán trong phạm vi được cấp.
- Khách: đọc menu và chỉ chọn món còn bán.
- Nhân viên bếp: nhận tên món/số lượng/ghi chú đúng với dữ liệu order.

## Tiêu chí đo thành công

AC thiết kế kiểm tra tạo món với dữ liệu hợp lệ, báo lỗi dữ liệu thiếu, cập nhật giá đúng branch và chặn món hết khỏi order. Không có kết quả vận hành/test thật trong BC1. Prototype M2 là fixture local, không ghi DB.

**Bằng chứng:** `quy-trinh-AS-IS-TO-BE.md`, `requirements.md` REQ-03, `business-rules.md` BR-06/07, `user-stories.md` US-M2, prototype tab M2. Thành viên cần xác nhận quy trình/BR và log cá nhân.
