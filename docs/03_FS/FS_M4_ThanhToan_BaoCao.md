# FS – M4 Thanh toán và báo cáo doanh thu ca

| Mục | Nội dung |
|---|---|
| Người viết | Phan Quế Trâm (TV4 - Backend + DevOps) |
| Phiên bản | 1.0 - Báo cáo lần 1 |
| Màn hình | Thanh toán trong Chi tiết đơn; Báo cáo doanh thu ca; Báo cáo doanh thu toàn chuỗi |
| Truy vết | US-M4-01..03; AC-01..10; BR-M4-01..12 |
| Code dự kiến | `src/lib/thanhToanService.ts`, `src/lib/baoCaoService.ts`, các route `/api/thanh-toan` và `/api/bao-cao/doanh-thu/*` |

## 1. Thanh toán

**Người sử dụng:** Thu ngân.

**Mục đích:** Ghi nhận khách đã thanh toán cho đơn đã được tạo trong module Quản lý order. Thu ngân chọn đơn có sẵn; hệ thống lấy bàn, danh sách món và tổng tiền từ module order. Không nhập lại món hoặc tự sửa tổng tiền.

| Trường | Kiểu | Bắt buộc | Kiểm tra | Lỗi |
|---|---|---|---|---|
| Mã đơn | Chọn/tìm kiếm | Có | Đơn tồn tại, thuộc chi nhánh thu ngân | Không tìm thấy đơn |
| Bàn | Hiển thị | — | Lấy từ đơn hàng | — |
| Danh sách món | Hiển thị | — | Lấy từ chi tiết đơn | — |
| Tổng tiền | Hiển thị | — | Lấy từ `tongTien`, không sửa được | — |
| Phương thức | Chọn | Có | TIEN_MAT hoặc CHUYEN_KHOAN | Vui lòng chọn phương thức |
| Mã giao dịch | Text | Khi chuyển khoản | Không để trống | Vui lòng nhập mã giao dịch |

**Xử lý:** Thu ngân chọn đơn → hệ thống hiển thị dữ liệu order → chọn phương thức → nhập mã giao dịch nếu chuyển khoản → xác nhận → backend kiểm tra quyền, trạng thái đơn, lấy tổng tiền từ CSDL → ghi thanh toán và cập nhật đơn trong cùng transaction → trả kết quả.

M4 không xử lý tạo order, sửa món, đổi số lượng, đổi bàn hoặc trạng thái chế biến. Nếu phát hiện món sai, xử lý tại module Quản lý order.

## 2. Báo cáo doanh thu ca

**Người sử dụng:** Quản lý chi nhánh; chủ chuỗi theo quyền.

**Bộ lọc:** Ngày, ca. Quản lý chỉ xem chi nhánh được gán; chủ chuỗi được xem chi nhánh hoặc toàn chuỗi.

**Quy tắc:**
- Dựa trên `THANH_TOAN.createdAt`, không dựa trên thời điểm tạo order.
- Ca sáng 10:00 đến trước 16:00; ca tối 16:00 đến trước 22:00 (đề xuất).
- Chỉ tính thanh toán thành công.
- Tổng doanh thu = tiền mặt + chuyển khoản.
- Số đơn = số giao dịch thanh toán thành công.

**Hiển thị:** Tổng doanh thu, số đơn đã thanh toán, tiền mặt, chuyển khoản. Không có dữ liệu: số liệu bằng 0 và hiển thị “Chưa có giao dịch”.

Ví dụ: tiền mặt 155.000đ + chuyển khoản 85.000đ = 240.000đ; 2 đơn.

## 3. Báo cáo doanh thu toàn chuỗi

**Người sử dụng:** Chủ chuỗi.

**Bộ lọc:** Từ ngày, đến ngày; ngày kết thúc phải lớn hơn hoặc bằng ngày bắt đầu.

**Hiển thị:** Tổng doanh thu, tổng đơn thanh toán, tiền mặt, chuyển khoản và doanh thu từng chi nhánh.

| Chi nhánh ví dụ | Doanh thu | Số đơn |
|---|---:|---:|
| HC | 5.000.000đ | 50 |
| TK | 4.200.000đ | 42 |
| ST | 3.800.000đ | 38 |
| **Toàn chuỗi** | **13.000.000đ** | **130** |

Các số liệu trên là dữ liệu minh họa để kiểm thử, không phải số liệu kinh doanh thực tế.

## 4. Phân quyền
| Vai trò | Thanh toán | Báo cáo ca | Báo cáo toàn chuỗi |
|---|---|---|---|
| THU_NGAN | Đơn thuộc chi nhánh mình | Không mặc định | Không |
| QUAN_LY | Theo quyết định nhóm; bản đề xuất không cho thanh toán | Chi nhánh mình | Không |
| CHU_CHUOI | Không mặc định | Có thể xem theo quyền | Có |
| NHAN_VIEN_PHUC_VU | Không | Không | Không |

## 5. Test
Các ca kiểm thử M4 được liệt kê trong `04_Test/test-cases-M4.xlsx`. Trạng thái hiện tại là thiết kế test; chỉ cập nhật kết quả sau khi chạy trên hệ thống.

## 6. Yêu cầu bảo mật
- Backend xác định chi nhánh từ phiên đăng nhập.
- Backend lấy số tiền từ đơn hàng; không tin dữ liệu client.
- Transaction cho ghi thanh toán và cập nhật trạng thái đơn.
- Unique constraint ngăn thanh toán trùng.
- Thời gian ghi nhận do server tạo, báo cáo quy đổi UTC+7.
