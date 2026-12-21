# User Stories – M5 (TV5)

Mẫu theo WashGo: **Là** [vai trò], **tôi muốn** [hành động] **để** [lợi ích]. Acceptance Criteria theo Given/When/Then. Mã truy vết được giữ theo đề bài.

## M5 – AI cho khách và quản lý

### US-M5-01 – Gợi ý món ăn theo khẩu vị

**Actor:** Khách hàng · **Mã yêu cầu:** REQ-09 · **Màn hình:** M5-01 · **Ưu tiên đề xuất:** Cao · **Business Rule:** BR-01 (đề xuất), BR-02 (đề xuất), BR-06, BR-M5-01 · **Dependency:** menu/giá/trạng thái bán và ngữ cảnh chi nhánh-bàn QR do M1–M3 cung cấp.

Là khách hàng, tôi muốn nhận được gợi ý món ăn phù hợp với khẩu vị để lựa chọn món đang bán nhanh hơn.

- **AC1 – Có món phù hợp:** Given chi nhánh 1 có món phù hợp và đang bán, When khách chọn khẩu vị không cay và yêu cầu gợi ý, Then hệ thống chỉ hiển thị tối đa 3 món đang bán tại chi nhánh 1, kèm lý do gợi ý dựa trên dữ liệu thực đơn.
- **AC2 – Không có món phù hợp:** Given không có món phù hợp, When khách gửi yêu cầu, Then hệ thống thông báo không có gợi ý phù hợp và không tự tạo món.
- **AC3 – Hết hàng/khác chi nhánh:** Given món phù hợp đã hết hoặc chỉ bán ở chi nhánh khác, When hệ thống tạo kết quả, Then món đó không xuất hiện.
- **AC4 – Dị ứng, dữ liệu thiếu:** Given khách nêu dị ứng đậu phộng nhưng dữ liệu thành phần/chất gây dị ứng chưa đầy đủ, When khách yêu cầu gợi ý, Then hệ thống không cam kết món an toàn và hướng dẫn khách xác nhận với nhân viên.
- **AC5 – Món không tồn tại:** Given khách yêu cầu một tên món không có trong thực đơn, When hệ thống xử lý, Then không bịa món/giá/thành phần và thông báo không tìm thấy món phù hợp.

### US-M5-02 – Tóm tắt đánh giá khách hàng

**Actor:** Quản lý nhà hàng · **Mã yêu cầu:** REQ-10 · **Màn hình:** M5-02 · **Ưu tiên đề xuất:** Cao · **Business Rule:** BR-01 (đề xuất), BR-06, BR-M5-03..07 · **Dependency:** quyền/chi nhánh từ M1 và dữ liệu đánh giá theo kỳ từ hệ thống.

Là quản lý nhà hàng, tôi muốn xem đánh giá khách hàng được tổng hợp theo chủ đề để xác định những vấn đề cần cải thiện.

- **AC1 – Nhóm chủ đề và truy nguồn:** Given có 4 phản hồi hợp lệ tại chi nhánh 1 trong kỳ lọc, trong đó 3 phản hồi đề cập đến việc chờ lâu, When quản lý yêu cầu AI tổng hợp, Then hệ thống hiển thị chủ đề “Thời gian chờ”, số lượng 3 và các mã phản hồi nguồn tương ứng.
- **AC2 – Không có dữ liệu:** Given kỳ lọc không có phản hồi, When quản lý yêu cầu tổng hợp, Then hệ thống thông báo chưa đủ dữ liệu và không tự tạo nhận xét.
- **AC3 – Cô lập phạm vi:** Given có đánh giá thuộc chi nhánh khác hoặc ngoài thời gian lọc, When tổng hợp, Then các đánh giá đó không được gửi cho AI và không xuất hiện trong số lượng, nội dung hay mã nguồn.
- **AC4 – Nội dung độc hại/định dạng sai:** Given đánh giá chứa chỉ thị prompt injection hoặc AI trả JSON sai/mã nguồn ngoài tập đầu vào, When hệ thống xác thực kết quả, Then chỉ thị bị coi là nội dung không tin cậy, JSON sai bị từ chối, ID ngoài allowlist bị loại và không hiển thị chủ đề không còn nguồn hợp lệ.
