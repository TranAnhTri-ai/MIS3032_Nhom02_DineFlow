# Business Rules – DineFlow toàn nhóm

Người tổng hợp: Trần Hoài Nam (TV2 – BA). Các quy tắc trích từ project-context/thiết kế module được nhóm lưu. Quy tắc có ghi “đề xuất” hoặc “cần xác nhận” chưa phải quyết định nghiệp vụ cuối.

| Mã | Quy tắc | Module | Story / kiểm tra thiết kế |
|---|---|---|---|
| BR-01 | Chỉ tài khoản trạng thái `HOAT_DONG` được đăng nhập; tài khoản `TAM_KHOA` bị từ chối | M1 | US-M1-01 |
| BR-02 | Mỗi nhân viên gắn một chi nhánh; `CHU_CHUOI` xem toàn chuỗi; quản lý/bếp/thu ngân chỉ truy cập phạm vi được cấp | M1, M3–M5 | US-M1-02; US-M3-02; US-M4-02; US-M5-02 |
| BR-03 | Mã chi nhánh gồm hai chữ cái in hoa và duy nhất toàn hệ thống | M1 | US-M1-03 |
| BR-04 | Mã bàn duy nhất trong một chi nhánh, có thể trùng mã ở chi nhánh khác | M1 | US-M1-03, US-M3-01 |
| BR-05 | Không xóa cứng chi nhánh/bàn đã có order; chuyển `TAM_NGUNG` để giữ lịch sử | M1 | US-M1-03 |
| BR-06 | Giá/menu và trạng thái bán gắn với chi nhánh; chỉ món còn bán tại chi nhánh mới được khách chọn | M2 | US-M2-01/02; US-M3-01; US-M5-01 |
| BR-07 | Giá/thuộc tính menu được chụp vào order tại thời điểm tạo; thay đổi menu sau đó không đổi order đã xác nhận | M2/M3, đề xuất | US-M2-02; cần TV2/TV3 xác nhận thời điểm chốt |
| BR-08 | Order có mã duy nhất và tham chiếu đúng một chi nhánh, bàn; QR bàn không cho khách tự sửa branch/table ngoài ngữ cảnh đã cấp | M1/M3 | US-M3-01 |
| BR-09 | Số lượng món là số nguyên dương; order rỗng không gửi được; món hết tại thời điểm xác nhận bị từ chối hoặc yêu cầu sửa giỏ | M2/M3 | US-M3-01; chính sách race cần xác nhận |
| BR-10 | Trạng thái order là `MOI → DANG_XU_LY → SAN_SANG → DA_PHUC_VU`; trạng thái món là `MOI → DANG_CHE_BIEN → DA_XONG → DA_PHUC_VU` | M3 | US-M3-03/04; theo project-context, cần xác nhận cách gộp trạng thái món thành order |
| BR-11 | Order/line item chỉ được hủy theo quyền và trạng thái được nhóm duyệt; hiện tài liệu chưa thống nhất actor và trạng thái | M1/M3 | Chờ PM/BA/M3 quyết định; không áp dụng như rule đã chốt |
| BR-12 | Thu ngân chọn tiền mặt hoặc chuyển khoản; chuyển khoản cần mã giao dịch; số tiền lấy từ order, không tin số tiền client gửi | M4 | US-M4-01 |
| BR-13 | Một order tối đa một thanh toán thành công; báo cáo tính giao dịch đã ghi nhận theo chi nhánh và ca; giờ/biên ca phải dùng một timezone | M4 | US-M4-01/02; ca 10–16/16–22 là đề xuất cần xác nhận |
| BR-14 | Gợi ý M5 chỉ dùng món có thuộc tính khẩu vị đã xác nhận và đang bán tại branch hiện tại; tối đa 3 món; không suy diễn món/giá | M5 | US-M5-01; AI-01..05 |
| BR-15 | Khi dữ liệu thành phần/dị ứng thiếu, không cam kết món an toàn; hướng khách xác nhận với nhân viên | M5 | US-M5-01 AC dị ứng; AI-04 |
| BR-16 | Không có món phù hợp/dữ liệu hợp lệ thì trả trạng thái rỗng; không tự tạo món, giá hoặc thuộc tính | M5 | US-M5-01; AI-02/05 |
| BR-17 | Review gửi tổng hợp phải thuộc branch trong quyền và khoảng thời gian lọc; lọc trước khi đưa vào xử lý AI | M5 | US-M5-02; AI-06..08 |
| BR-18 | Review là dữ liệu không tin cậy; ID output phải thuộc allowlist input; mỗi ID chỉ đếm một lần/chủ đề và count được tính từ ID duy nhất | M5 | US-M5-02; AI-09/10 |
| BR-19 | JSON sai schema hoặc không có nguồn hợp lệ bị từ chối; không có review hợp lệ thì không tạo summary | M5 | US-M5-02; AI-07/10 |

## Quản lý mã và quyết định

Danh mục BR-01..19 ở đây là danh mục chung để tránh M1 và M5 cùng dùng BR-01 cho nghĩa khác nhau. Mọi tham chiếu cũ trong US/FS M5 đến `BR-06` hoặc `BR-M5-*` cần sửa theo bảng trên (BR-14..19). Mã được chuẩn hóa tài liệu, nhưng ý nghĩa đề xuất (đặc biệt BR-07, BR-09..11 và BR-13) cần thành viên sở hữu/PM xác nhận trước khi coi là baseline nghiệp vụ.

Mã chi nhánh cũng đang lệch giữa mã vận hành HC/TK/ST và fixture CN01/CN02/CN03; không tự chọn thay nhóm. Ví dụ demo `CN01/A03` được dùng như fixture, chưa được xác nhận là mã thật.
