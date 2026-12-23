# Design System v1

**Người viết:** Tôn Thất Nhật Tân (UI/UX + Frontend). **Nguồn sự thật:** biến CSS trong `src/app/globals.css`. Thiết kế cho khách hàng sử dụng điện thoại để gọi món qua QR và nhân viên bếp sử dụng máy tính bảng/máy tính để tiếp nhận, xử lý đơn hàng: chữ rõ ràng, nút dễ thao tác, ít bước.

## Màu

| Token | Giá trị | Dùng cho |
| --- | --- | --- |
| `--mau-chinh` | #EA580C| Nút chính, thanh điều hướng, nút Xác nhận gọi món |
| `--mau-chinh-dam` | #C2410C | Nút khi rê chuột |
| `--mau-chinh-nhat` | #FFF1E8 | Tiêu đề bảng, nền nút phụ khi rê chuột |
| `--mau-nen` | #F5F7FA | Nền trang |
| `--mau-chu` / `--mau-chu-phu` | #1F2937 / #6B7280 | Chữ chính / chữ phụ |
| `--mau-thanh-cong` | #16A34A | Thông báo đặt món thành công, đơn hoàn thành |
| `--mau-canh-bao` | #D97706 | Đơn hàng mới, thông báo cần chú ý |
| `--mau-loi` | #DC2626 | Lỗi, món không khả dụng, nút Hủy đơn |

Màu trạng thái đơn: Mới màu cam nhạt, Đang chế biến xanh dương nhạt, Hoàn thành xanh lá, Đã phục vụ xám, Đã hủy đỏ nhạt (class `.tt-<TRANG_THAI>`).

## Chữ và khoảng cách

- Font: Inter, dự phòng Segoe UI, Arial. Chữ thân 16px; tiêu đề trang 24px; chữ phụ 14px; không dùng chữ nhỏ hơn 13px.
- Bo góc 12px; khoảng cách theo bội số 8px.

## Thành phần

| Thành phần | Class | Quy tắc |
| --- | --- | --- |
| Nút chính | `.nut` | Cao tối thiểu 44px; dùng cho Thêm món, Xác nhận gọi món |
| Nút phụ | `.nut .nut-phu` | Viền cam, nền trắng; dùng cho thao tác phụ |
| Nút nguy hiểm | `.nut .nut-nguy` | Chỉ cho Hủy đơn, có hộp xác nhận |
| Nút lớn | `.nut-lon` | Cao 56px, rộng 100%: Xác nhận gọi món, Gửi đơn vào bếp |
| Ô nhập | `input`, `select` | Cao 44px; nhãn đậm phía trên; lỗi đỏ ngay dưới ô (`.loi-truong`) |
| Thẻ | `.the`, `.the-mon` | Nền trắng, viền xám, hiển thị hình ảnh, tên món, giá và trạng thái còn/hết |
| Thẻ | `.the`, `.the-don` | Nền trắng, viền xám, hiển thị mã đơn, số bàn, danh sách món và trạng thái chế biến |
| Thông báo | `.bao-ok`, `.bao-loi` | Đặt đầu vùng nội dung, sau thao tác thành công  hoặc thất bại |
| Nhãn trạng thái | `.nhan .tt-*` | Bo tròn, chữ 13px đậm |
| Tab lọc | `.tab` | Nút bo tròn, tab đang chọn tô màu cam; dùng để lọc đơn Mới, Đang chế biên, Hoàn thành |
| Bảng dữ liệu | `table`, `.bang-du-lieu` | Tiêu đề nền cam nhạt, chữ đậm; viền dòng rõ; padding tối thiểu 10px; trên mobile cuộn ngang hoặc chuyển thành thẻ; trạng thái không chỉ phân biệt bằng màu |

## Biểu mẫu

- Mỗi input/select có label nhìn thấy được; placeholder không thay label.
- Trường bắt buộc được ghi rõ; lỗi đặt ngay dưới trường và mô tả cách sửa.
- Nút lưu/gửi đặt gần nội dung cần xác nhận; trạng thái disabled/loading rõ ràng khi thao tác đang xử lý.
- Form xác nhận order hiển thị món, số lượng, ghi chú và tổng trước khi gửi; màn bếp dùng cấu trúc dòng dễ quét ở khoảng cách thao tác.

## Trạng thái màn hình bắt buộc

Mỗi màn hình có dữ liệu phải xử lý 3 trạng thái: **đang tải** ("Đang tải thực đơn..."), **rỗng** (`.rong`, ví dụ "Giỏ hàng chưa có món nào", "Không có đơn hàng"), **lỗi** (`.bao-loi` với thông báo khi không tải được thực đơn, không gửi được đơn hàng hoặc không cập nhật được trạng thái đơn).

## In phiếu

Phiếu bếp khổ 80mm (`.phieu`, rộng 300px).Nội dung gồm mã đơn hàng, số bàn, thời gian đặt món, tên món, số lượng và ghi chú khách hàng(nếu có). Khi in, ẩn thanh điều hướng và nút (`@media print`).
