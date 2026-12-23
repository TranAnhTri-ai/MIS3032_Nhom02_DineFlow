# Nghiên cứu bài toán cá nhân – Trần Anh Trí (TV5, M5)

## Bối cảnh và vấn đề

DineFlow là hệ thống quản lý chuỗi 3 nhà hàng theo đề bài. Quy trình gọi món hiện dùng phiếu giấy, dẫn đến nguy cơ ghi sai, chuyển phiếu chậm và bếp làm nhầm món. Hệ thống dự kiến số hóa gọi món QR, menu, màn hình bếp, thanh toán, báo cáo và AI. Trong phạm vi M5, khách tốn thời gian chọn món theo khẩu vị; quản lý khó đọc/tổng hợp nhiều đánh giá để nhận ra vấn đề phục vụ lặp lại. Đề bài không cung cấp số đo hiện trạng, nên chưa gán baseline định lượng.

## Đối tượng và nhu cầu

| Đối tượng | Nhu cầu trong M5 |
|---|---|
| Khách tại bàn | Mã chi nhánh/bàn lấy từ QR đã xác thực; xem món đang bán tại chi nhánh, phù hợp khẩu vị, hiểu lý do gợi ý; thêm món mô phỏng vào giỏ |
| Quản lý nhà hàng | Lọc đánh giá đúng chi nhánh/kỳ và quyền; thấy chủ đề, số lượng, tóm tắt, mở được mã phản hồi nguồn |
| Nhân viên (liên quan an toàn) | Xác nhận thành phần/dị ứng khi dữ liệu chưa đủ; tiếp nhận hỗ trợ thay cho lời cam kết tự động |

## Mục tiêu, phạm vi và giải pháp AI

M5-01 nhận ngữ cảnh chi nhánh/bàn từ QR đã xác thực, dùng menu có thẩm quyền để lọc món tồn tại/đang bán và thuộc tính khẩu vị đã xác nhận; AI chỉ xếp hạng/diễn đạt lý do, giới hạn ba món. M5-02 lọc review theo quyền/chi nhánh/kỳ và loại PII trước; AI nhóm/tóm tắt nhưng backend xác minh ID và tính lại count. Không gọi API AI thật trong báo cáo lần 1.

Lợi ích kỳ vọng: rút ngắn thời gian khám phá menu, giúp khách chọn nhanh hơn; giảm công đọc thủ công review và hỗ trợ quản lý nhận diện chủ đề. Đây là kỳ vọng, chưa phải kết quả đo được. Chỉ số tương lai có thể gồm thời gian đến khi chọn món, tỷ lệ click/chọn gợi ý, tỷ lệ mã/thuộc tính hợp lệ, tỷ lệ chủ đề được người duyệt xác nhận, và độ bao phủ review nguồn. Baseline/ngưỡng cần xác minh với nhóm.

## Rủi ro

- Menu/thuộc tính sai hoặc stale làm gợi ý món không bán hoặc mô tả sai.
- Dữ liệu dị ứng thiếu có thể gây hậu quả; hệ thống không tuyên bố món an toàn.
- Review có PII hoặc prompt injection; cần lọc quyền, ẩn danh hóa và tách nội dung khỏi instruction.
- AI bịa chủ đề/count/ID hoặc làm lộ review của chi nhánh khác; kiểm tra allowlist, count lại từ ID và test cách ly.
- Phản hồi AI chậm/không sẵn sàng; cần fallback đã thống nhất.
- Đơn QR gửi lặp, món hết trong lúc khách chọn, thu ngân ghi nhận thanh toán lặp hoặc ca ghi sai doanh thu; đây là rủi ro QA liên module cần Test Plan bao phủ.

## Nguồn thông tin và mức độ chắc chắn

| Nội dung | Nguồn/trạng thái |
|---|---|
| Chuỗi 3 chi nhánh, dùng phiếu giấy, module hệ thống và hai vấn đề M5 | Thông tin nêu trực tiếp trong đề bài |
| REQ-08/09, màn hình M5-01/02, AC, input/output kỳ vọng, BR-14..19, 10 tình huống | Yêu cầu M5 được phân rã từ đề bài; chi tiết BR/AC là thiết kế nhóm |
| Bốn review, ba review nói chờ lâu; chi nhánh 1 | Fixture giả lập theo AC, không phải dữ liệu thật |
| Menu, tên món/giá, review RV-xxx, chủ đề, UI demo | Dữ liệu mô phỏng để minh họa, chưa xác nhận nghiệp vụ |
| Vai trò quản lý chỉ xem chi nhánh được cấp; PII policy; ngưỡng đủ dữ liệu; SLA/fallback; taxonomy khẩu vị | Giả định/đề xuất thiết kế, cần nhóm/giảng viên xác minh |
| Taxonomy review: Thời gian chờ, Chất lượng món ăn, Thái độ phục vụ, Vệ sinh nhà hàng, Giá cả | Nhóm chủ đề gợi ý theo ví dụ đề bài; cần nhóm xác minh danh mục mở/đóng và cách gán |
| Phỏng vấn, kết quả chạy AI/test, phản hồi usability, lịch họp | Chưa có; không được khẳng định |

## Tiêu chí hiệu quả đề xuất

1. Món trả về đều có ID hợp lệ, đang bán, thuộc chi nhánh và số lượng ≤3.
2. Không có giá, thành phần, món hoặc lời cam kết dị ứng bịa; case trọng yếu đều đạt.
3. Review nguồn đều nằm trong allowlist quyền/kỳ; count bằng số ID duy nhất theo chủ đề.
4. Output vượt schema/hậu kiểm hoặc đi fallback có kiểm soát.
5. Đạt ít nhất 9/10 case AI theo tiêu chí đề bài (sau khi thực sự chạy). Chưa có kết quả hiện tại.
