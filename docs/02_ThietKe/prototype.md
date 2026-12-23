Người viết:  Tôn Thất Nhật Tân (UI/UX + Frontend). Prototype báo cáo lần 1 được xây dựng dựa trên các User Story của module M3 – Gọi món qua QR và màn hình bếp, sau đó tiếp tục phát triển thành giao diện thật; ảnh màn hình bản cuối nằm trong 05_Release/hinh/.

## Prompt đã dùng (Claude, 21/12/2026)

> Đính kèm project-context.md và các User Story US-M3-01..04.
>
> Sử dụng Design System v1 của dự án DineFlow: màu chủ đạo cam #EA580C, màu cam đậm #C2410C, màu nền #F8FAFC, màu chữ chính #1F2937, font Inter (dự phòng Segoe UI, Arial). Nút bấm có chiều cao tối thiểu 44px, giao diện rõ ràng, dễ thao tác trên điện thoại và máy tính bảng.

Prototype gồm giao diện khách hàng quét QR, xem thực đơn, chọn món, quản lý giỏ hàng, xác nhận gọi món và giao diện nhân viên bếp tiếp nhận, xử lý đơn hàng. Có trạng thái rỗng, đang tải, lỗi. Các thao tác chính phải bấm được và thể hiện được luồng từ lúc khách gọi món đến khi nhân viên bếp hoàn thành đơn.

## Danh sách màn hình

| # | Màn hình | Đường dẫn | Người dùng | Ảnh |
| --- | --- | --- | --- | --- |
| 1 | Thực đơn qua QR | /menu/{ma-ban} | Khách hàng | 01-Thuc-don.png |
| 2 | Chi tiết món ăn | /menu/{ma-ban}/mon/{ma-mon} | Khách hàng | 02-Chi-tiet-mon-an.png |
| 3 | Giỏ hàng | /gio-hang | khách hàng | 03-Gio-hang.png |
| 4 | Xác nhận gọi món | /xac-nhan-don | Khách hàng | 04-Xac-nhan.png |
| 5 | Gọi món thành công| /don-hang/{ma-don} | Khách hàng | 05-Goi-mon-thanh-cong.png |
| 6 | Theo dõi trạng thái đơn | /don-hang/{ma-don}/trang-thai | Khách hàng | 06-Trang-thai.png |
| 7 | Màn hình bếp | /bep | Nhân viên bếp | 07-Man-hinh-bep.png |
| 8 | Chi tiết đơn tại bếp | /bep/don-hang/{ma-don} | Nhân viên bếp | 08-Chi-tiet-don.png |
| 9 | Phiếu bếp | /bep/don-hang/{ma-don}/in | Nhân viên bếp | 09-Phieu-bep.png |

## Thay đổi sau góp ý (họp 2, 22/12/2026)

| Góp ý | Trước | Sau |
| --- | --- | --- |
|  Khách hàng khó nhận biết món ăn | Chủ yếu hiển thị tên và giá | Bổ sung hình ảnh, mô tả và trạng thái còn/hết của món |
| Khó kiểm tra món trước khi gọi | Chưa có bước xem lại đơn | Bổ sung màn hình giỏ hàng và xác nhận đơn trước khi gửi |
| Nhân viên bếp khó phân biệt các đơn | Đơn hàng hiển thị chưa rõ trạng thái | Phân loại đơn theo Mới, Đang chế biến và Hoàn thành |
| Khách hàng chưa biết tình trạng đơn | Chưa hiển thị trạng thái sau khi gọi | Bổ sung màn hình theo dõi trạng thái đơn hàng |
| Khó theo dõi thông tin chế biến | Thiếu thông tin bàn và ghi chú | Hiển thị mã đơn, số bàn, số lượng món và ghi chú trên màn hình bếp |