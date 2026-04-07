# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Khi temperature tăng từ 0.0 đến 1.5, các câu trả lời trở nên đa dạng, sáng tạo và ít rập khuôn hơn. Tuy nhiên, ở mức 1.5, văn bản bắt đầu có dấu hiệu lộn xộn, thiếu logic hoặc lặp từ do mô hình ưu tiên các token có xác suất thấp hơn.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Tôi sẽ đặt temperature thấp (khoảng 0.0 - 0.2) để đảm bảo tính nhất quán, chính xác và tránh việc chatbot "sáng tạo" quá mức các thông tin về chính sách hoặc kỹ thuật gây hiểu lầm cho khách hàng.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> GPT-4o đắt hơn GPT-4o-mini khoảng 16.67 lần ($0.010 / $0.0006). Với workload trên (10.5 triệu token/ngày), chi phí cho GPT-4o là $105/ngày còn GPT-4o-mini chỉ là $6.3/ngày.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> GPT-4o xứng đáng khi cần xử lý các tác vụ suy luận phức tạp, phân tích logic sâu hoặc lập trình. GPT-4o-mini tốt hơn cho các tác vụ đơn giản như phân loại văn bản, tóm tắt ý chính hoặc chatbot hội thoại thông thường để tối ưu chi phí và tốc độ.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất trong các ứng dụng chatbot tương tác (UI/UX) vì nó giúp giảm "độ trễ cảm nhận" (perceived latency), người dùng không phải chờ đợi lâu để thấy nội dung đầu tiên. Non-streaming phù hợp hơn cho các tác vụ xử lý ngầm (background jobs), gọi API từ backend-to-backend mà kết quả cần được xử lý trọn vẹn trước khi chuyển sang bước tiếp theo (ví dụ: gửi email tự động hoặc lưu vào DB).


## Danh Sách Kiểm Tra Nộp Bài
- [x] Tất cả tests pass: `pytest tests/ -v`
- [x] `call_openai` đã triển khai và kiểm thử
- [x] `call_openai_mini` đã triển khai và kiểm thử
- [x] `compare_models` đã triển khai và kiểm thử
- [x] `streaming_chatbot` đã triển khai và kiểm thử
- [x] `retry_with_backoff` đã triển khai và kiểm thử
- [x] `batch_compare` đã triển khai và kiểm thử
- [x] `format_comparison_table` đã triển khai và kiểm thử
- [x] `exercises.md` đã điền đầy đủ
- [x] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
