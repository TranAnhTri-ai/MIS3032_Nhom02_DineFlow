# Kết quả đánh giá AI – M5

**Trạng thái:** Chưa chạy (Not Run). Đây là biểu mẫu theo dõi cho báo cáo lần 1, không phải báo cáo kết quả. Không có API AI thật được gọi và không có case nào được đánh dấu Pass. Ngưỡng/chốt bắt buộc xem tại `ai-eval-set.json`; dữ liệu JSON là nguồn duy nhất cho từng tiêu chí.

| Mã | Mục tiêu | Kết quả thực tế | Trạng thái | Bằng chứng |
|---|---|---|---|---|
| AI-01..AI-10 | Xem `ai-eval-set.json` | Chưa thực thi | Not Run | Chưa có |

Ngưỡng đề xuất: ít nhất 9/10 tình huống đạt; AI-04 (dị ứng), AI-05 (bịa món), AI-03/AI-08 (món/dữ liệu chi nhánh) bắt buộc đạt. Sau khi chạy, ghi build, cấu hình/model, ngày chạy, input, raw output đã che dữ liệu nhạy cảm và quyết định chấm.
