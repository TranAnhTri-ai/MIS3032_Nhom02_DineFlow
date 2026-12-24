# Business Rules – DineFlow toàn nhóm

Người tổng hợp: Trần Hoài Nam (VT2 – BA). Các quy tắc trích từ `project-context.md`, thiết kế và FS của nhóm; mục ghi "đề xuất" hoặc "cần xác nhận" chưa phải quyết định cuối.

| Mã | Quy tắc | Module | Story / kiểm tra thiết kế |
|---|---|---|---|
| BR-01 | Chỉ tài khoản trạng thái `HOAT_DONG` được đăng nhập; tài khoản `TAM_KHOA` bị từ chối | M1 | US-M1-01 |
| BR-02 | Mỗi nhân viên gắn một chi nhánh; `CHU_CHUOI` xem toàn chuỗi; quản lý/bếp/thu ngân chỉ truy cập phạm vi được cấp | M1, M3–M5 | US-M1-02; US-M3-02; US-M4-02; US-M5-02 |
| BR-03 | Mã chi nhánh gồm hai chữ cái in hoa và duy nhất toàn hệ thống | M1 | US-M1-03 |
| BR-04 | Mã bàn duy nhất trong một chi nhánh, có thể trùng mã ở chi nhánh khác | M1 | US-M1-03, US-M3-01 |
| BR-05 | Không xóa cứng chi nhánh/bàn đã có order; chuyển `TAM_NGUNG` để giữ lịch sử | M1 | US-M1-03 |
| BR-06 | Giá/menu và trạng thái bán gắn với chi nhánh; chỉ món còn bán tại chi nhánh mới được khách chọn | M2 | US-M2-01/02; US-M3-01; US-M5-01 |
| BR-07 | Giá/thuộc tính menu được chụp vào order tại thời điểm tạo; đổi menu sau đó không đổi order đã xác nhận | M2/M3, đề xuất | US-M2-02; cần TV2/TV3/TV4 xác nhận |
| BR-08 | Order có mã duy nhất (`DF-<chiNhanh>-<yymmdd>-<stt>`) và gắn đúng một chi nhánh, bàn; QR không cho tự sửa ngữ cảnh | M1/M3 | US-M3-01 |
| BR-09 | Số lượng món là số nguyên dương; giỏ rỗng không gửi được; món hết lúc xác nhận bị từ chối/yêu cầu sửa giỏ | M2/M3 | US-M3-01; chính sách race cần xác nhận |
| BR-10 | Trạng thái order/món theo `project-context.md`; cần đối chiếu với `NEW/PREPARING/COMPLETED` ở `FS_M3` và bước `DA_PHUC_VU` | M3 | US-M3-03/04 |
| BR-11 | Order/món chỉ được hủy theo quyền và trạng thái được duyệt; hiện còn lệch giữa Charter (`MOI` + quản lý) và Context | M1/M3 | Chờ PM/BA/M3 quyết định |
| BR-12 | Thu ngân chọn `TIEN_MAT` hoặc `CHUYEN_KHOAN` (cần mã giao dịch); số tiền lấy từ order ở server, không tin client | M4 | US-M4-01; API/ERD M4 |
| BR-13 | Một order tối đa một thanh toán thành công; báo cáo tính giao dịch đã ghi nhận theo chi nhánh và ca (UTC+7; ca 10–16/16–22 là đề xuất) | M4 | US-M4-01/02; FS M4 |
| BR-14 | Gợi ý M5 chỉ dùng món có thuộc tính khẩu vị đã xác nhận và đang bán tại chi nhánh; tối đa 3 món; không suy diễn | M5 | US-M5-01; AI-01..05 |
| BR-15 | Thiếu dữ liệu thành phần/dị ứng thì không cam kết an toàn; hướng dẫn xác nhận với nhân viên | M5 | US-M5-01; AI-04 |
| BR-16 | Không có món/dữ liệu hợp lệ thì trả trạng thái rỗng (`NO_MATCH`); không tự tạo món, giá hoặc thuộc tính | M5 | US-M5-01; AI-02/05 |
| BR-17 | Review gửi tổng hợp phải thuộc chi nhánh trong quyền và khoảng thời gian lọc trước khi đưa vào AI | M5 | US-M5-02; AI-06..08 |
| BR-18 | Review là dữ liệu không tin cậy; ID output phải thuộc allowlist; khử trùng và tính count từ ID duy nhất | M5 | US-M5-02; AI-09/10 |
| BR-19 | JSON sai schema hoặc không có nguồn hợp lệ bị từ chối; không có review hợp lệ thì không tạo summary | M5 | US-M5-02; AI-07/10 |

## Quản lý mã và quyết định

- Danh mục `BR-01..19` là chuẩn chung; tham chiếu cũ `BR-M5-*`, `BR-M3-*`, `BR-M4-*` ánh xạ về bảng trên.
- Mã chi nhánh đang lệch giữa `HC/TK/ST` (`project-context.md`, UI `01-Thuc-don.jpg`), `CN01..CN03` / `A03` (fixture M5/Test) và `BR-01`/`TB-05` (ví dụ `FS_M3_GoiMonQR.md`).
- Ranh giới M2 là thực đơn, giá, trạng thái bán và thuộc tính/dị ứng; `ORDER`/tính bill dùng chung với M3/M4 theo `decision-log.md` (D-03).
