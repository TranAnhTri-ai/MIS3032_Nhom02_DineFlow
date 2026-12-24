# Test Plan – DineFlow v1 (kế hoạch báo cáo lần 1)

Người phụ trách: Trần Anh Trí (TV5 – QA). Đây là kế hoạch, không phải kết quả kiểm thử.

## 1. Mục tiêu

Xác minh các luồng chức năng chính M1–M5, tích hợp QR→đơn→bếp→thanh toán→doanh thu/ca, phân quyền/chi nhánh, tính toàn vẹn dữ liệu và guardrail AI. Phát hiện sớm lỗi nghiêm trọng như sai tiền, gửi món sai chi nhánh, rò đánh giá, bịa món/giá hoặc cam kết an toàn dị ứng.

## 2. Phạm vi

| Trong phạm vi | Ngoài phạm vi phiên bản 1 |
|---|---|
| M1 đăng nhập, phân quyền, chi nhánh, bàn | Tích hợp cổng thanh toán thật |
| M2 quản lý thực đơn, trạng thái đang bán/thuộc tính món | Tích hợp thiết bị bếp/phần cứng thật |
| M3 QR gọi món, xác nhận đơn, màn hình bếp | Kiểm thử tải quy mô lớn (chưa có ngưỡng) |
| M4 thanh toán, báo cáo doanh thu/ca | Kiểm thử bảo mật xâm nhập chuyên sâu |
| M5 gợi ý món, tóm tắt review, AI eval | Độ chính xác production khi chưa có dữ liệu thật |
| Giao diện responsive, xác thực dữ liệu, quyền và cô lập chi nhánh | — |

## 3. Chức năng cần kiểm thử

| Module | Trọng tâm |
|---|---|
| M1 | Đăng nhập hợp lệ/sai, vai trò, quyền trên chi nhánh/bàn |
| M2 | CRUD thực đơn, giá, trạng thái bán/đã hết, thuộc tính, dữ liệu không hợp lệ |
| M3 | QR đúng bàn/chi nhánh, tạo đơn, gửi lặp/refresh chống đơn trùng, chuyển bếp, món hết trong lúc đặt, cập nhật trạng thái |
| M4 | Tổng tiền, phương thức thanh toán, thanh toán lặp, ghi nhận một lần đúng ca, báo cáo không lệch doanh thu và đúng quyền/phạm vi |
| M5 | AC US-M5-01/02, allowlist, dị ứng, review rỗng, prompt injection, sai JSON, timeout |

## 4. Chiến lược kiểm thử

| Loại | Cách làm dự kiến | Tiêu chí |
|---|---|---|
| Chức năng | Đối chiếu AC và dữ liệu cụ thể; đúng/sai/biên | AC có kết quả quan sát được |
| Tích hợp | Theo luồng xuyên suốt bên dưới; kiểm tra ID và tổng tiền giữa module | Không mất/nhân đôi/chuyển sai dữ liệu |
| Giao diện | Desktop và viewport điện thoại; loading, empty, error, thao tác nút | Thành phần/nhãn/trạng thái rõ và có thể thao tác |
| Phân quyền | Tài khoản khách, nhân viên, quản lý; truy cập chi nhánh khác | Từ chối đúng, không lộ dữ liệu |
| Dữ liệu | Required, kiểu, biên, trùng, trạng thái menu, thời gian lọc, currency | Không nhận dữ liệu sai hoặc sai phạm vi |
| AI | Bộ 10 case cố định, mock lỗi/JSON sai, hậu kiểm nguồn và allowlist | Đề xuất ≥9/10; bắt buộc AI-03/04/05/08 đạt (nhầm chi nhánh, dị ứng, bịa món) |

## 5. Luồng tích hợp mẫu

Khách tại chi nhánh HC, bàn A03, quét QR và gọi 2 Mì xào bò giá 65.000 đồng/món, 1 Trà tắc giá 25.000 đồng. Kỳ vọng phép tính: `2 × 65.000 + 1 × 25.000 = 155.000 đồng`. Đơn được chuyển đến bếp, sau đó thu ngân thanh toán và doanh thu được ghi nhận đúng ca.

Các bước kiểm tra dự kiến: (1) xác minh QR mở đúng ngữ cảnh HC/A03; (2) gửi lại thao tác đặt món để kiểm tra không sinh đơn trùng; (3) chọn món/số lượng và xác nhận tổng; (4) giả lập món bị ngừng bán trước xác nhận để kiểm tra từ chối/cập nhật; (5) xác nhận bếp nhận đúng món, số lượng, bàn; (6) thanh toán 155.000; (7) gửi yêu cầu thanh toán lần hai để xác minh không ghi đôi; (8) đối chiếu báo cáo/ca chỉ ghi nhận một lần; (9) quản lý lọc review và xác minh dữ liệu sai chi nhánh/kỳ không xuất hiện. Test Plan, AI Evaluation và prototype dùng mã HC/TK theo dữ liệu fixture chung; mã món/giá và ID/ngày review được giữ nhất quán, còn nội dung review của từng AI case là input riêng cho tình huống đó. Tên món, giá và tổng tiền lấy từ dữ liệu mẫu trong dự án; quy tắc idempotency, thời điểm khóa giá và ca cần TV1–TV4 xác nhận. Đây là kịch bản kế hoạch, chưa thực thi.

## 6. Môi trường và dữ liệu kiểm thử

Môi trường, framework, DB, trình duyệt, phiên bản OS và cách cấp tài khoản chưa được nhóm chốt; ghi nhận **Cần xác nhận** trước khi thực thi. Dữ liệu phải là seed giả lập, gồm 3 chi nhánh, bàn A03, menu có trạng thái/thuộc tính rõ, đánh giá có branch/timestamp/ID, role quản lý giới hạn chi nhánh và tập case AI-01..10. Không dùng PII thật.

### Fixture tham chiếu M5

#### Fixture demo trong prototype và fixture từng AI case

**Fixture demo prototype hiện tại** (`prototype/index.html`): menu HC gồm MON-101 Mì xào bò 65.000đ, MON-102 Cơm gà nướng 59.000đ, MON-103 Trà tắc 25.000đ (đều có thuộc tính không cay) và MON-104 Lẩu cay 129.000đ; menu TK có MON-202 Bún bò 62.000đ. Review HC/12-2026 gồm RV-001..RV-003 (thời gian chờ) và RV-004 (không gian); TK/12-2026 có RV-201; HC/11-2026 có RV-803 (ngoài kỳ khi lọc tháng 12); TK/11-2026 rỗng. Đây là dữ liệu demo cục bộ, không phải menu/giá/review kinh doanh và không phải kết quả kiểm thử.

**Fixture trong từng AI case** (`ai-eval-set.json`) là input riêng theo tình huống, dùng cùng mã chi nhánh HC/TK của fixture prototype. AI-08 dùng RV-001 (HC/12), RV-201 (TK/12) và RV-803 (HC/11); khi lọc HC tháng 12, RV-803 bị loại do ngày 30/11/2026. Các case giữ trạng thái Not Run. Payload dị ứng, injection và JSON sai là dữ liệu riêng của AI-04/09/10.

## 7. Tiêu chí bắt đầu/kết thúc

**Bắt đầu:** requirement/AC được rà soát; build deployable; seed có thể tái tạo; vai trò và quyền đã định; môi trường khả dụng; lỗi chặn đã xử lý.

**Kết thúc:** các case trong phạm vi được chạy hoặc có lý do block; kết quả và bằng chứng được ghi; lỗi nghiêm trọng/cao được xử lý hoặc chấp nhận có chủ sở hữu; AI đạt ngưỡng đề xuất và mọi case bịa món/dị ứng/lẫn chi nhánh đều đạt. Hiện chưa thỏa điều kiện chạy, toàn bộ kết quả thực tế chưa có.

## 8. Rủi ro và xử lý lỗi

| Rủi ro | Ảnh hưởng | Giảm thiểu |
|---|---|---|
| Menu thiếu thành phần/dị ứng | Khuyến nghị nguy hiểm | Không cam kết an toàn; yêu cầu hỏi nhân viên; cần xác nhận schema và trách nhiệm |
| Nhầm chi nhánh/role | Rò dữ liệu hoặc đặt sai món | Lọc backend, negative authorization test, hậu kiểm |
| Gửi trùng đơn QR / món hết giữa lúc chọn và xác nhận | Bếp nhận trùng hoặc món không còn bán vẫn được đặt | Idempotency key/kiểm tra trạng thái lại ở server; chốt cách xử lý với M2/M3 |
| Thanh toán lặp / doanh thu sai ca | Ghi nhận tiền hai lần hoặc sai báo cáo | Ràng buộc thanh toán đơn/lần; đối chiếu order, payment và ca bằng dữ liệu chuẩn |
| AI sinh mã/giá/chủ đề không có thật | Thông tin sai | Allowlist, ghép dữ liệu chuẩn, kiểm tra ID và fallback |
| Prompt injection trong review | Bỏ quy tắc/tiết lộ dữ liệu | Review là dữ liệu không tin cậy, không có tool, test AI-09 |
| Dịch vụ AI chậm/không sẵn sàng | Luồng bị gián đoạn | Timeout, fallback hoặc thông báo lỗi rõ |
| Thiếu tiêu chí nghiệp vụ/ngưỡng | Test không nhất quán | Ghi câu hỏi cần chốt, không tự coi giả định là quyết định |

Ghi issue với ID, môi trường, bước tái hiện, dữ liệu, mong đợi/thực tế, mức độ, ảnh/log sau khi thực sự chạy, người xử lý và trạng thái. Mức độ đề xuất: Nghiêm trọng (lộ dữ liệu/sai dị ứng/sai tiền), Cao (sai luồng nghiệp vụ), Trung bình (lỗi chức năng có workaround), Thấp (trình bày).

## 9. Kế hoạch thực hiện

| Giai đoạn | Hoạt động | Đầu ra | Trạng thái |
|---|---|---|---|
| Báo cáo lần 1 | Phân tích scope, AC, rủi ro, Test Plan, AI eval design, prototype | Tài liệu thiết kế | Đã soạn; các xác minh cuối được nêu trong checklist nghiệm thu |
| Trước báo cáo lần 1 | Rà yêu cầu/AC, thiết kế case, Test Plan và prototype | Bộ tài liệu thiết kế TV5 | Đang hoàn thiện hồ sơ |
| Sau khi nhóm tích hợp (giai đoạn tiếp theo) | Chốt môi trường/seed/role/API và chi tiết idempotency/payment | Test case chạy được | Chưa thực hiện; ngoài phần hoàn thiện BC1 |
| Khi có bản chạy tích hợp | Chạy unit/API/UI/AI; ghi bug; retest; tổng hợp | Test report và evidence thật | Chưa thực hiện; không báo cáo kết quả ở đây |

## 10. Mẫu báo cáo kết quả

| Test ID | Build/môi trường | Ngày chạy | Người chạy | Kết quả mong đợi | Kết quả thực tế | Trạng thái (Pass/Fail/Blocked/Not Run) | Bug ID | Bằng chứng |
|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | Chưa chạy | Not Run | — | Chưa có |
