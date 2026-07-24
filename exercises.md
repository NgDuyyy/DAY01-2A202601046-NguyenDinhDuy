# K4 — Ngày 1: Bài Tập & Phản Ánh
## Khám Phá LLM API | Phiếu Thực Hành

**Thời lượng:** 14h00–18h00
**Cách làm:** Trả lời từng câu ngay sau khi hoàn thành block tương ứng —
đừng để dồn hết về cuối buổi. Thay dòng `*Câu trả lời của bạn*` bằng câu
trả lời thật (chấm tự động sẽ đếm số câu đã trả lời).

---

## Block 1 — API Cơ Bản (trả lời sau Checkpoint 1)

### Câu 1.1 — Độ nhạy của temperature
Gọi `call_openai` với temperature 0.0, 0.7, 1.2 và 1.8 dùng prompt
**"Hãy kể cho tôi một sự thật thú vị về Hà Nội."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi? Ở mức nào phản hồi bắt đầu
kém mạch lạc?** (2–3 câu)
> 
Câu 1.1 — Quan sát quy luật temperature:
- temperature=0.0: phản hồi rất ổn định, cụ thể và ít sáng tạo; câu chữ mạch lạc, ít biến thể.
- temperature=0.7: cân bằng giữa chính xác và sáng tạo; câu trả lời tự nhiên hơn, có chút biến đổi nhưng vẫn đúng trọng tâm.
- temperature=1.2: bắt đầu thấy đa dạng biểu đạt, câu có thể dài hơn và sử dụng hình ảnh/biện pháp tu từ; đôi khi có chi tiết bớt chính xác.
- temperature=1.8: rất sáng tạo nhưng có thể kém mạch lạc, xuất hiện lạc hướng hoặc chi tiết không chính xác.
Kết luận: càng tăng temperature càng tăng tính sáng tạo; phản hồi bắt đầu kém mạch lạc đáng kể khi lên khoảng 1.2–1.8 (đỉnh 1.8).

### Câu 1.2 — Chọn temperature cho sản phẩm
**Bạn sẽ đặt temperature bao nhiêu cho trợ lý soạn thảo hợp đồng pháp lý,
và bao nhiêu cho trợ lý viết slogan quảng cáo? Giải thích khác biệt.**
> 
Câu 1.2 — Chọn temperature cho sản phẩm:
- Trợ lý soạn thảo hợp đồng pháp lý: đặt temperature thấp, ví dụ 0.0–0.2, để ưu tiên tính chính xác, nhất quán và tránh thêm nội dung suy đoán.
- Trợ lý viết slogan quảng cáo: đặt temperature cao hơn, ví dụ 0.8–1.2, để khuyến khích sáng tạo, chơi chữ và đa dạng ý tưởng.
Giải thích: tài liệu pháp lý cần tính định lượng, chính xác; slogan cần sáng tạo và bất ngờ nên chấp nhận rủi ro ngôn ngữ hơn.

### Câu 1.3 — Đánh đổi chi phí
Kịch bản: 20.000 người dùng hoạt động mỗi ngày, mỗi người gọi API 2 lần,
mỗi lần trung bình ~500 token đầu ra.

**Ước tính chi phí mỗi ngày của model lớn so với model nhỏ cho workload này
(dựa trên bảng giá trong template). Nêu một trường hợp model lớn xứng đáng
với chi phí và một trường hợp model nhỏ là lựa chọn đúng:**
> 
Câu 1.3 — Ước tính chi phí và tình huống:
- Lượng gọi mỗi ngày: 20,000 người * 2 lần = 40,000 lượt; tổng token đầu ra = 20,000,000 tokens.
- Chi phí ước tính mỗi ngày (chỉ output):
  • Model lớn (gpt-4o): $200.00 / ngày (với giá 0.01 USD/1K output tokens).
  • Model nhỏ (gpt-4o-mini): $12.00 / ngày (với giá 0.0006 USD/1K output tokens).
Trường hợp model lớn xứng đáng: khi đầu ra cần chất lượng ngôn ngữ cao, kiểm soát an toàn/độ chính xác (ví dụ soạn thảo văn bản pháp lý, tư vấn y tế hoặc nội dung nhạy cảm) — chi phí cao nhưng giảm rủi ro hậu xử lý.
Trường hợp model nhỏ phù hợp: tác vụ khối lượng lớn và mô tả đơn giản (tóm tắt ngắn, thông báo tự động, trả lời FAQ), nơi chi phí và độ trễ là yếu tố quan trọng hơn là độ tinh tế về ngôn ngữ.

---

## Block 2 — System Prompt & Token (trả lời sau Checkpoint 2)

### Câu 2.1 — Sức mạnh của persona
Gọi `chat_with_system_prompt` hai lần với cùng câu hỏi
**"Giải thích máy học (machine learning) là gì?"** nhưng hai system prompt
khác nhau:
- "Bạn là một nhà thơ, trả lời mọi thứ bằng hình ảnh ví von, tránh thuật ngữ."
- "Bạn là kỹ sư phần mềm senior, trả lời chính xác, có ví dụ code khi phù hợp."

**Hai phản hồi khác nhau như thế nào (giọng văn, độ dài, mức kỹ thuật)?
Từ đó rút ra system prompt điều khiển được những khía cạnh nào của phản hồi?**
(3–4 câu)
> 
Câu 2.1 — Sức mạnh của persona:
Khi cho cùng một câu hỏi, system prompt ảnh hưởng rõ rệt:
- Persona nhà thơ: giọng văn hình ảnh, nhiều phép ẩn dụ, câu trả lời có màu sắc nghệ thuật và có thể tránh thuật ngữ kỹ thuật; độ dài có thể ngắn gọn hoặc bay bổng.
- Persona kỹ sư senior: giọng khô, trực tiếp, mang tính kỹ thuật, có cấu trúc và thường kèm ví dụ mã hoá; ít dùng ẩn dụ, tập trung vào sự chính xác.
Do đó system prompt điều khiển: giọng điệu, mức độ kỹ thuật, phong cách (hình ảnh vs chính xác), và định hướng nội dung (ví dụ có kèm code hay không).

### Câu 2.2 — tiktoken vs đếm từ
Chọn một đoạn văn tiếng Việt ~150 từ. So sánh số token theo `count_tokens`
(tiktoken) với ước lượng `số từ / 0.75` mà Part 1 đã dùng.

**Hai con số chênh nhau bao nhiêu phần trăm? Nếu dùng ước lượng thô để dự
toán ngân sách API cho ứng dụng tiếng Việt, bạn sẽ dự toán thiếu hay thừa —
và vì sao?**
> 
Câu 2.2 — tiktoken vs ước lượng theo từ:
- Đoạn mẫu: ~170 từ.
- count_tokens (tiktoken) = 190 tokens.
- Ước lượng thô (số từ / 0.75) = 226 tokens.
- Chênh lệch tương đối ≈ 17.3% so với trung bình hai con số.
Kết luận: ước lượng theo từ có thể sai khác so với tiktoken — thường là ước lượng khá gần nhưng có thể thiếu hoặc thừa tùy cấu trúc ngôn ngữ (ký tự đặc biệt, dấu câu, từ ghép). Nếu dự toán ngân sách cho ứng dụng tiếng Việt, dùng ước lượng thô có thể dẫn tới dự toán bị thiếu hoặc thừa tùy bộ dữ liệu; để an toàn nên cộng đệm (safety margin) ~10–20% hoặc dùng count_tokens khi có thể.

---

## Block 3 — Streaming & Độ Bền (trả lời sau Checkpoint 3)

### Câu 3.1 — Trải nghiệm người dùng với streaming
**Xét ba ứng dụng: (a) chatbot văn bản, (b) trợ lý giọng nói đọc to phản hồi,
(c) pipeline dịch tài liệu chạy ngầm ban đêm. Ứng dụng nào hưởng lợi nhiều
nhất từ streaming, ứng dụng nào không cần — và tại sao?** (1 đoạn văn)
> 
Câu 3.1 — Ứng dụng hưởng lợi từ streaming:
Streaming mang lại trải nghiệm phản hồi tức thời — phù hợp nhất với chatbot văn bản (a) và trợ lý giọng nói (b) vì người dùng nhận được phần trả lời ngay khi model sinh token, cải thiện cảm nhận độ trơn tru và giảm độ trễ cảm nhận.
Ứng dụng pipeline dịch ngầm ban đêm (c) không cần streaming vì nó chạy nền và không phụ thuộc UX thời gian thực; streaming thậm chí gây phức tạp không cần thiết.

### Câu 3.2 — Vì sao backoff theo cấp số nhân?
**Khi API quá tải và hàng nghìn client cùng retry, exponential backoff giúp
gì so với delay cố định? Tra cứu thêm: kỹ thuật "jitter" (thêm độ trễ ngẫu
nhiên) giải quyết vấn đề gì còn sót lại?**
> 
Câu 3.2 — Vì sao dùng exponential backoff và jitter:
- Exponential backoff giảm tần suất retry theo thời gian (delay tăng gấp đôi), giúp hệ thống có thời gian phục hồi và giảm tải cho server khi nhiều client cùng retry.
- Nếu dùng delay cố định, nhiều client đồng thời retry tại cùng mốc sẽ tạo đợt tải tập trung (thundering herd).
- Jitter (thêm độ trễ ngẫu nhiên) làm phân tán thời điểm retry giữa các client, tránh đồng bộ hoá các retry và giảm xác suất gây bùng nổ tải tại mốc cố định.

---

## Block 4 — Mini-Project (trả lời sau Checkpoint 4)

### Câu 4.1 — Thiết kế persona
**Viết lại system prompt bạn dùng cho trợ lý của mình. Chỉ ra 2 chỗ trong
prompt mà nếu xóa đi, hành vi trợ lý sẽ thay đổi rõ rệt — và mô tả thay đổi
đó:**
> 
Câu 4.1 — Thiết kế persona và hai chỗ quan trọng:
System prompt ví dụ:
Bạn là trợ giảng thân thiện của khóa AI: trả lời ngắn gọn bằng tiếng Việt, ưu tiên giải thích dễ hiểu, luôn đưa ví dụ khi phù hợp, và hỏi lại nếu câu hỏi không rõ ràng.
Hai chỗ nếu xóa sẽ thay đổi hành vi rõ rệt:
1) ‘trả lời ngắn gọn bằng tiếng Việt’ — nếu xóa, trợ lý có thể trả lời quá dài hoặc bằng ngôn ngữ khác.
2) ‘ưu tiên giải thích dễ hiểu’ — nếu xóa, trợ lý có thể chọn cách diễn giải kỹ thuật, dùng thuật ngữ khó hiểu hơn.

### Câu 4.2 — Hạn chế & cải thiện
**Trợ lý của bạn giữ history 4 lượt cuối. Hãy mô tả một tình huống hội thoại
cụ thể mà giới hạn này khiến trợ lý trả lời sai/mất ngữ cảnh, và đề xuất một
cách khắc phục (ví dụ: tóm tắt các lượt cũ, tăng giới hạn có chọn lọc...):**
> 
Câu 4.2 — Hạn chế của history 4 lượt và đề xuất cải thiện:
Tình huống: người dùng trao đổi nhiều chi tiết qua 8–10 lượt (ví dụ mô tả dự án nhiều bước), giới hạn 4 lượt khiến trợ lý quên bối cảnh đầu (yêu cầu, ràng buộc) và trả lời sai hoặc lặp lại câu hỏi đã hỏi.
Giải pháp: trước khi cắt history, tóm tắt các lượt cũ thành một message ngắn (summary) giữ những thông tin quan trọng; hoặc lưu 'memory' tóm tắt ngắn gọn các ràng buộc và đưa vào messages. Cách này giữ được ngữ cảnh quan trọng mà vẫn giới hạn token input.

---

## Danh Sách Kiểm Tra Nộp Bài

- [ ] `python grade.py` — xem điểm tự động, mục tiêu ≥ 75/100
- [ ] Cả 4 checkpoint pytest đều pass
- [ ] Tất cả 9 câu trong file này đã được trả lời
- [ ] Đã copy bài làm vào folder `solution/`, push lên GitHub cá nhân và nộp link repo vào vlearn (theo hướng dẫn README)