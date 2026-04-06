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
> Temperature càng thấp thì câu trả lời càng ổn định và giống nhau qua mỗi lần hỏi. Ngược lại, temperature càng cao thì AI càng sáng tạo, sử dụng nhiều từ ngữ sáng tạo hơn, nhưng đồng thời cũng dễ bị hallucinate.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Đặt ở mức rất thấp khoảng 0.0-0.2, vì output sẽ cần những câu trả lời chính xác.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Số lần đắt hơn = "Giá token GPT-4o"/"Giá token GPT-4o-mini"

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> Lựa chọn GPT-4o: Cần phân tích logic phức tạp hoặc reasoning nhiều bước. Ví dụ: Phân tích source code bị leak của Claude Code :D. 
> Lựa chọn GPT-4o-mini: Xử lý các task có khối lượng lớn nhưng theo khuôn mẫu. Ví dụ: Phân loại email spam/ham.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming sẽ quan trọng đối với các app giao tiếp trực tiếp với người dùng (ví dụ như chatbot) và khi câu trả lời dài. Việc hiển thị từng token ngay khi được sinh ra giúp người nhận có cảm nhận rằng thời gian chờ đợi giảm -> mang lại trải nghiệm tốt hơn cho người dùng (như đang chat với người thật). Ngược lại, non-streaming phù hợp cho các công việc xử lí dữ liệu ngầm tự động (ví dụ như tự động chấm điểm bài kiểm tra hay gọi API để tạo CSDL JSON) vì hệ thống cần có toàn bộ dữ liệu hoàn chỉnh thì mới có thể parse.


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 