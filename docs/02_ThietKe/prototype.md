# Prototype tương tác DineFlow – Báo cáo lần 1

Người phụ trách UI/UX: Tôn Thất Nhật Tân (TV3); các màn hình M1/M2/M4/M5 là prototype phân tích chung, chưa thay thế quyết định của owner nghiệp vụ. Mở `prototype/index.html` trong Chrome/Edge. Tệp là HTML/JS tĩnh, dùng fixture mô phỏng, không gọi API/DB/AI thật.

## Design System dùng chung

| Thành phần | Quy ước |
|---|---|
| Màu chính | Cam `#EA580C`; màu đậm `#C2410C`; nền `#F5F7FA`; chữ `#1F2937` |
| Typography | Inter, dự phòng Segoe UI/Arial; thân 16px; chữ phụ 14px |
| Điều khiển | Nút/input/select tối thiểu 44px; focus rõ; nhãn đặt trước điều khiển |
| Layout | Khách ưu tiên mobile; khu vực quản lý/bếp dùng tablet/desktop; khi hẹp chuyển một cột |
| Trạng thái | Có thông báo tải/empty/error ở các luồng chính; không báo thành công khi input không hợp lệ |
| Fixture | HC/TK/ST là mã đề xuất trong context; menu món/review/order là dữ liệu demo, không phải dữ liệu kinh doanh |

## Danh sách màn hình và truy vết

| Mã | Màn hình/actor | Story, requirement | Thao tác prototype |
|---|---|---|---|
| M1-01 | Đăng nhập/role demo – nhân viên nội bộ | US-M1-01, REQ-01 | Đăng nhập demo, mô phỏng sai thông tin; role chọn ở client, không phải security |
| M1-02 | Chi nhánh/bàn/QR – quản lý | US-M1-02/03, REQ-01/02 | Chọn HC/TK/ST, nhập bàn, xem ngữ cảnh QR giả lập |
| M2-01 | Danh mục/menu – quản lý | US-M2-01/02, REQ-03 | Xem fixture, đổi còn/hết, thêm fixture món có validate tên/giá |
| M3-01 | Menu QR/chi tiết món – khách | US-M3-01, REQ-04 | Tab M3 hiển thị fixture branch/table và chọn món còn bán |
| M3-02 | Giỏ/xác nhận/gửi order – khách | US-M3-02, REQ-04 | Thêm món, tính tạm tính, gửi order; rỗng/lỗi |
| M3-03 | Danh sách order – bếp | US-M3-03, REQ-04/05 | Nhận order HC/A03; cập nhật trạng thái demo |
| M3-04 | Theo dõi trạng thái – khách | US-M3-04, REQ-04/05 | Trạng thái khách được gộp trong tab M3; chưa tách trang riêng |
| M4-01 | Thu ngân | US-M4-01, REQ-06 | Chọn tiền mặt/chuyển khoản, bắt buộc transaction ID, chặn thanh toán lần hai |
| M4-02 | Báo cáo ca | US-M4-02, REQ-07 | Hiển thị tổng payment demo; giờ ca chưa được nhóm chốt |
| M5-01 | Gợi ý món – khách | US-M5-01, REQ-09 | Lọc tối đa 3 món theo branch HC/thuộc tính; rỗng và nhánh dị ứng |
| M5-02 | Tổng hợp review – quản lý | US-M5-02, REQ-08 | Chọn branch/kỳ; fixture review có nguồn hoặc rỗng |

## Kịch bản demo xuyên module

Chọn role demo → xác nhận branch HC/table A03 → kiểm tra Mì xào bò 65.000đ và Trà tắc 25.000đ còn bán → thêm 2 Mì xào bò và 1 Trà tắc → xác nhận tổng 155.000đ → bếp cập nhật trạng thái → thu ngân ghi nhận một lần → xem báo cáo → M5 gợi ý món/tóm tắt review fixture. Dữ liệu và toàn bộ trạng thái là mô phỏng. Luồng này không chứng minh backend tích hợp.

## Giới hạn và kiểm tra

- Vai trò/branch trong M1 là dropdown demo, không có đăng nhập/phân quyền server.
- M2 thay đổi fixture trong bộ nhớ trình duyệt; reload sẽ khôi phục dữ liệu ban đầu.
- M3/M4 chỉ có một order demo; không có persistence, QR thật, concurrent/idempotent request, payment gateway hay API.
- M5 dùng rule fixture, không gọi LLM; không thể kết luận chất lượng AI.
- Prototype được rà qua mã nguồn; chạy parser/runtime và thao tác browser phải được ghi riêng trong báo cáo kiểm tra, không đánh đồng với kiểm thử sản phẩm.
