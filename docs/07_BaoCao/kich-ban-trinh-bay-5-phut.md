# Kịch bản trình bày 5 phút – Trần Anh Trí (TV5)

| Thời gian | Mở | Nội dung nói và thao tác |
|---|---|---|
| 0:00–0:30 | `nghien-cuu-bai-toan.md` | “Em là Trần Anh Trí, TV5 QA + AI, phụ trách M5. Hai vấn đề là khách mất thời gian chọn món và quản lý khó tổng hợp review. Em phân biệt dữ kiện đề bài với fixture/giả định.” |
| 0:30–2:00 | `test-plan.md`, `FS_M5_AI.md` | Nêu Test Plan chung M1–M5, luồng A03/CN01: 2×65.000 + 25.000 = 155.000, bếp và ghi nhận đúng ca. Giải thích lọc backend, AI chỉ chọn/nhóm, hậu kiểm ID, branch, dị ứng và fallback. Mở Mermaid nhanh. |
| 2:00–4:30 | `prototype/index.html` | Tab Khách: bàn A03/QR demo; thử không cay và ít ngọt; gợi ý, thêm giỏ; thử cay/chay, dị ứng và lỗi. Tab Quản lý: đổi CN/kỳ, tóm tắt, mở review nguồn; thử kỳ rỗng và lỗi. Nhắc đây là dữ liệu mô phỏng, không có API AI thật. |
| 4:30–5:00 | `ai-eval-set.json`, `AI_Usage_Log_Tri.md` | Nêu đúng 10 case, ngưỡng đề xuất ≥9/10 và case an toàn bắt buộc. Trạng thái Not Run. AI hỗ trợ soạn/định hình tài liệu; log ghi hoạt động và phần cần sinh viên xác nhận. |

Không gọi các trạng thái prototype là kết quả test, và không nói test/evaluation đã đạt. Nếu chưa hoàn tất xác nhận cá nhân, nói rõ phần log/prototype đang chờ kiểm tra.
