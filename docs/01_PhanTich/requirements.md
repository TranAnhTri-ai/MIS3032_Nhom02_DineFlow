# Danh sách Requirements – DineFlow BC1

Người tổng hợp: Trần Hoài Nam (TV2 – BA). Mã REQ-01..10 được dùng xuyên suốt hồ sơ. Mức ưu tiên là đề xuất của nhóm, chưa phải rubric/duyệt nghiệp vụ chính thức.

## Yêu cầu chức năng

| Mã | Yêu cầu | Ưu tiên | Module | User Story | Màn hình/thiết kế |
|---|---|---|---|---|---|
| REQ-01 | Người dùng nội bộ đăng nhập và chỉ thao tác trong vai trò/phạm vi chi nhánh được cấp; chủ chuỗi xem phạm vi toàn chuỗi | Cao | M1 | US-M1-01, US-M1-02 | M1-01, M1-02; API/auth đề xuất |
| REQ-02 | Quản lý chi nhánh, bàn và QR; QR xác định đúng một bàn thuộc đúng chi nhánh | Cao | M1 | US-M1-03 | M1-03, M1-04; ERD |
| REQ-03 | Quản lý danh mục/món, mô tả, giá, thuộc tính và trạng thái còn/hết theo chi nhánh | Cao | M2 | US-M2-01, US-M2-02 | M2-01, M2-02 |
| REQ-04 | Khách xem menu, chọn món/số lượng/ghi chú, xác nhận order gắn bàn; bếp nhận đúng order và cập nhật trạng thái | Cao | M3 | US-M3-01, US-M3-02 | M3-01..05 |
| REQ-05 | Nhân viên bếp chỉ xử lý order cùng chi nhánh; giao diện thể hiện trạng thái rỗng/lỗi và dữ liệu món rõ | Cao | M3 | US-M3-02 | M3-04, M3-05 |
| REQ-06 | Thu ngân ghi nhận thanh toán tiền mặt hoặc chuyển khoản cho order, với số tiền lấy từ tổng order | Cao | M4 | US-M4-01 | M4-01; ERD/API đề xuất |
| REQ-07 | Mỗi order chỉ ghi nhận một thanh toán; báo cáo doanh thu/số order theo ca và chi nhánh dựa trên payment đã ghi nhận | Cao | M4 | US-M4-02 | M4-02; ERD/API đề xuất |
| REQ-08 | Quản lý xem/tổng hợp đánh giá đúng phạm vi chi nhánh và kỳ, kèm chủ đề, số lượng, tóm tắt và ID nguồn | Cao | M5 | US-M5-02 | M5-02; FS M5 |
| REQ-09 | Khách nhận tối đa ba gợi ý món đang bán tại chi nhánh hiện hành, dựa trên khẩu vị/thuộc tính có trong dữ liệu | Cao | M5 | US-M5-01 | M5-01; FS M5 |
| REQ-10 | Mọi dữ liệu order, menu, payment và review được giới hạn theo branch/role; lỗi thao tác được trình bày mà không làm mất dữ liệu nhập | Cao | M1–M5 | US-M1-02, US-M3-01, US-M4-01, US-M5-02 | Tất cả màn hình; thiết kế quyền/API |

## Yêu cầu phi chức năng đề xuất

| Mã | Yêu cầu | Cách kiểm tra dự kiến | Trạng thái |
|---|---|---|---|
| NFR-01 | Giao diện tiếng Việt có dấu; chữ thân tối thiểu 16px, nút/điều khiển tối thiểu 44px | Review design system và viewport | Đề xuất theo Design System M3 |
| NFR-02 | Khách dùng điện thoại; bếp/nhân viên dùng tablet/desktop; mỗi màn có trạng thái tải/rỗng/lỗi phù hợp | Review prototype responsive và thao tác | Thiết kế BC1; chưa xác minh browser |
| NFR-03 | API nội bộ kiểm tra role/branch ở server; lỗi thống nhất dạng `{ "loi": "..." }` | Review hợp đồng API/thiết kế | Đề xuất từ project-context |
| NFR-04 | AI chỉ nhận tập dữ liệu đã lọc; kết quả phải qua schema/allowlist; không gọi dịch vụ AI thật trong BC1 | Review FS và prototype mock | Thiết kế; chưa chạy |

## Truy vết

| REQ | BR liên quan | Story/AC | Prototype | Trạng thái BC1 |
|---|---|---|---|---|
| REQ-01 | BR-01, BR-02 | US-M1-01/02 | M1-01/02 | Thiết kế cần hoàn thiện prototype |
| REQ-02 | BR-03..05 | US-M1-03 | M1-03/04 | Thiết kế cần hoàn thiện prototype |
| REQ-03 | BR-06/07 | US-M2-01/02 | M2-01/02 | Thiết kế cần hoàn thiện prototype |
| REQ-04 | BR-08..11 | US-M3-01..04 | M3-01..04 | FS M3 có; prototype gộp màn hình ở tab M3 |
| REQ-05 | BR-02, BR-10/11 | US-M3-03/04 | M3-03/04 | FS M3 có; prototype gộp màn hình ở tab M3 |
| REQ-06 | BR-12/13 | US-M4-01 | M4-01 | ERD/API/FS có; prototype cần hoàn thiện |
| REQ-07 | BR-02/13 | US-M4-02 | M4-02 | ERD/API có; biên ca cần PM/BA xác nhận |
| REQ-08 | BR-02, BR-15..19 | US-M5-02 | M5-02 | Có design/prototype mô phỏng; AI Not Run |
| REQ-09 | BR-02, BR-14..16 | US-M5-01 | M5-01 | Có design/prototype mô phỏng; AI Not Run |
| REQ-10 | BR-01..19 | AC phân quyền/error theo story | Tất cả | Đề xuất liên module; cần BA/PM xác nhận |

REQ-10 gom nguyên tắc liên module để trace; BA cần xác nhận mã/diễn đạt trước khi coi là requirement được nhóm duyệt. Không tạo test result BC2 trong tài liệu này.
