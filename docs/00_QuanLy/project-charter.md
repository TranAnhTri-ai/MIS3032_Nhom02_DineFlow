# Project Charter – DineFlow

| Mục | Nội dung |
| --- | --- |
| Tên dự án | DineFlow – Hệ thống gọi món tại bàn |
| Khách hàng | Chuỗi nhà hàng DineFlow, 3 chi nhánh tại Đà Nẵng: Hải Châu, Thanh Khê, Sơn Trà (giả định) |
| Người duyệt phía khách hàng | Ông Lê Văn Chủ – chủ chuỗi (giả định, theo mẫu WashGo) |
| Nhóm thực hiện | Nhóm 2 MIS3032 – Nguyễn Thị Mẫn (PM), Trần Hoài Nam (BA), Tôn Thất Nhật Tân (UI/UX), Phan Quế Trâm (Backend), Trần Anh Trí (QA + AI) |
| Thời gian | 19/12/2026 – 30/01/2027 (6 tuần, theo lịch môn) |
| Phiên bản | 1.0 – 22/12/2026 |

## 1. Vấn đề

Chuỗi có 3 chi nhánh và đang nhận order bằng giấy; bếp hay làm nhầm món (dữ kiện đề bài). Các số liệu vận hành dưới đây là giả định minh họa theo cách trình bày của WashGo, chưa phải số liệu khảo sát thật:

- Khoảng 180 order/ngày trên toàn chuỗi (giả định).
- Nhân viên bếp phải hỏi lại thông tin khoảng 25 order/ngày do chữ viết thiếu rõ hoặc ghi thiếu tuỳ chọn (giả định).
- Mỗi tháng có khoảng 8–10 order phải làm lại do nhầm món (giả định).
- Quản lý tổng hợp doanh thu ca bằng cách cộng phiếu và máy tính cuối ca (giả định).

## 2. Mục tiêu (đo sau 1 tháng dùng thử)

| Mã | Mục tiêu | Chỉ số | Hiện tại (giả định) | Đích |
| --- | --- | --- | --- | --- |
| MT-01 | Giảm order phải hỏi lại do thiếu/sai thông tin | Order cần hỏi lại/ngày | ~25 | < 8 |
| MT-02 | Giảm số món phải làm lại do nhầm order | Số order làm lại/tháng | 8–10 | ≤ 2 |
| MT-03 | Gửi order từ bàn đến màn hình bếp nhanh | Thời gian từ gửi đến khi hiện tại bếp | ~3 phút khi chuyển giấy (ước tính) | < 10 giây |
| MT-04 | Quản lý xem được doanh thu ca | Độ trễ báo cáo sau khi kết thúc ca | ~30 phút tổng hợp tay | Trong 1 phút |
| MT-05 | Gọi món thuận tiện tại bàn | Thời gian gửi order lần đầu | ~3 phút nhờ nhân viên ghi giấy | < 1 phút |

Các số hiện tại và đích là **giả định phục vụ bài tập**, không trình bày như kết quả khảo sát thực tế.

## 3. Phạm vi

**Trong phạm vi (v1.0):**

1. M1 – Đăng nhập; phân quyền chủ chuỗi, quản lý chi nhánh và nhân viên; quản lý người dùng, chi nhánh, bàn.
2. M2 – Quản lý thực đơn và giá món.
3. M3 – Khách gọi món qua QR; order hiển thị trên màn hình bếp; cập nhật trạng thái món/order. Chỉ món ở trạng thái `MOI` (bếp chưa bắt đầu chế biến) mới được chuyển sang `DA_HUY` khi có quản lý đồng ý; order chỉ được hủy khi ở trạng thái `MOI` (trước khi bếp bắt đầu chế biến).
4. M4 – Ghi nhận thanh toán tiền mặt/chuyển khoản (giả định); báo cáo doanh thu và số order theo ca/chi nhánh.
5. M5 – AI tóm tắt đánh giá theo chủ đề và gợi ý món theo khẩu vị, dựa trên menu/đánh giá đã có.

**Ngoài phạm vi:** giao món tận nơi, đặt bàn trước, quản lý kho nguyên liệu, tích hợp POS/máy in bếp, tích hợp cổng thanh toán thật, gửi SMS/Zalo thật. Đây là giới hạn giả định cho bản môn học.

## 4. Người dùng

| Vai trò | Số người (giả định) | Thiết bị | Nhu cầu chính |
| --- | ---: | --- | --- |
| Nhân viên phục vụ | 12 (4/chi nhánh) | Điện thoại/máy tính bảng | Theo dõi bàn, hỗ trợ gọi món, chuyển món đến bếp |
| Nhân viên bếp | 9 (3/chi nhánh) | Màn hình bếp | Nhận order dễ đọc, cập nhật đang làm/đã xong |
| Thu ngân | 3 (1/chi nhánh) | Máy tính bảng/laptop | Ghi nhận thanh toán, xem tổng ca |
| Quản lý chi nhánh | 3 (1/chi nhánh) | Laptop/máy tính bảng | Quản lý nhân viên/bàn chi nhánh, xem báo cáo ca |
| Chủ chuỗi | 1 | Điện thoại/laptop | Xem tình hình cả 3 chi nhánh, quản lý chi nhánh |
| Khách hàng | ~1.000 khách quen (giả định) | Điện thoại | Xem menu, gửi order bằng QR, nhận gợi ý món |

## 5. Mốc thời gian

| Mốc | Ngày | Output |
| --- | --- | --- |
| Kick-off, chốt nhóm và đề tài | 19/12/2026 | team-roles, Charter v0 |
| Phân tích + thiết kế xong | 24/12/2026 23:59 | Tài liệu Báo cáo 1, user stories, prototype, ERD, API |
| **Báo cáo lần 1** | 26/12/2026 | Điểm 1 + Điểm 2 |
| Code xong luồng chính | 09/01/2027 | Source code trên GitHub |
| Test + sửa lỗi + deploy | 14/01/2027 23:59 | Test Report, bản demo, Release Note |
| **Báo cáo lần 2** | 16/01/2027 | Điểm 3 |
| Demo Day | 30/01/2027 | Demo sản phẩm |

## 6. Rủi ro

| Mã | Rủi ro | Khả năng | Ảnh hưởng | Cách giảm |
| --- | --- | --- | --- | --- |
| R-01 | Nhân viên bếp khó nhìn màn hình trong môi trường bếp | Trung bình (giả định) | Cao | Chữ lớn, tương phản rõ, trạng thái món dễ nhận biết |
| R-02 | Order QR gắn nhầm bàn/chi nhánh | Trung bình (giả định) | Cao | QR gắn mã bàn; hiển thị bàn trước khi gửi; test quyền và luồng |
| R-03 | AI gợi ý món không phù hợp hoặc bịa thành phần | Trung bình (giả định) | Cao | Chỉ dùng dữ liệu menu/đánh giá; thiếu dữ liệu thì nói rõ và chuyển nhân viên |
| R-04 | Nhóm chưa quen Next.js/Prisma | Cao (giả định) | Trung bình | Dựng khung sớm; dùng AI giải thích code; review chéo |
| R-05 | Trễ tích hợp do 5 module phụ thuộc nhau | Trung bình (giả định) | Cao | Chốt API sớm; mỗi việc có owner và hạn trên GitHub Projects |

## 7. Chữ ký

| Vai trò | Họ tên | Ngày |
| --- | --- | --- |
| Chủ chuỗi (khách hàng) | Ông Lê Văn Chủ (giả định) | 21/12/2026 (giả định) |
| Project Manager | Nguyễn Thị Mẫn | 22/12/2026 |
