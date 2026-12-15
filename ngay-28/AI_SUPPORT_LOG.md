# Nhật ký hỗ trợ AI

Ghi mỗi lần dùng AI: prompt nào, AI nói gì, bạn **Chấp nhận**, **Từ chối** hay **Một phần**, và vì sao. Mọi con số AI đưa ra, đối chiếu lại bằng công thức trong Sheet; phép tính nào lệch thì ghi vào đây. Không trừ điểm vì dùng AI nhiều, chỉ trừ khi khai thiếu hoặc chép nguyên văn AI mà không kiểm. Xem [ví dụ](../docs/08-tram-6-one-pager-va-nop.md#ai-log).

Công cụ: Claude (Claude Code) để soạn nháp Trạm 1–2 và tra trang giá; ChatGPT ở cửa sổ Chat Phản biện để phản biện. Ngày 15/12/2026.

| Prompt | AI nói | Quyết định | Vì sao |
|---|---|---|---|
| Claude · soạn nháp Trạm 1 (hai câu định vị, job) | Chọn câu B (túi nhân sự, so với 18.000.000đ/tháng cho 2 tư vấn viên); job = cuộc trợ lý tự xong, không chuyển người, khách không hỏi lại trong 24 giờ | Chấp nhận | Đã soát với đề bài A: 2 × 9.000.000đ, containment 70% → 2.100 job; job khớp mẫu số `cost` B6, B8 |
| Claude · tra giá sản phẩm so sánh Trạm 2 | Intercom Fin 0,99 USD/outcome, tối thiểu 49 USD/tháng; Fchat gói CHATBOT 299.000đ/tháng | Chấp nhận | Đã mở fin.ai/pricing, intercom.com/pricing và fchat.vn/price, số khớp trang ngày 15/12/2026 |
| Value metric (prompt Trạm 2, Chat Phản biện) | Giữ Hybrid, đơn vị là completed job; không tính theo lịch học thử hay đăng ký vì attribution thấp | Chấp nhận | Khớp chấm hai trục: attribution cao cho hội thoại hoàn thành, thấp cho đăng ký |
| Value metric (prompt Trạm 2, Chat Phản biện) | "Khách im lặng không đồng nghĩa với đã giải quyết": trợ lý trả lời sai mà phụ huynh im lặng vẫn bị tính là job | Chấp nhận | Lỗ hổng thật. Đã sửa định nghĩa job ở 1-who-pays.md: cuộc bị kiểm tra chất lượng phát hiện sai thì trừ hóa đơn; thêm bảng quy tắc đếm |
| Value metric (prompt Trạm 2, Chat Phản biện) | Cần quy tắc tách job khi một cuộc hỏi nhiều ý, hoặc khách quay lại | Một phần | Không tách thành nhiều job như AI gợi ý mở; chọn quy tắc đơn giản: tối đa 1 job mỗi cuộc (giống Intercom), quay lại trong 24 giờ thì đếm lại đồng hồ, sau 24 giờ là cuộc mới. Dễ cho trung tâm tự kiểm |
| Value metric (prompt Trạm 2, Chat Phản biện) | Đừng gọi phí nền là "trả trước 1.000 job", hãy gọi là phí vận hành; thêm ngưỡng cảnh báo khi vượt quota mùa tuyển sinh | Chấp nhận | Trả lời được câu hỏi "tháng vắng tôi trả cho cái gì". Đã sửa mục hybrid ở 2-value-metric.md |
| Value metric (prompt Trạm 2, Chat Phản biện) | Zendesk AI Agents 1,50–2,00 USD/automated resolution; Freshworks Freddy 49 USD/100 sessions | Từ chối | Mở zendesk.com/pricing ngày 15/12/2026: có đơn vị "automated resolution" nhưng không thấy con số 1,50–2,00 USD. Freshworks chưa tự kiểm. Không đưa vào bài, giữ 2 sản phẩm đã tự mở |
| Value metric (prompt Trạm 2, Chat Phản biện) | Rủi ro: trung tâm "tạo ra nhiều câu hỏi đơn giản" để AI xử lý hàng nghìn job | Từ chối | Câu hỏi đến từ phụ huynh, không phải trung tâm tự tạo. Job đơn giản lại rẻ nhất, nên không làm startup lỗ. Rủi ro thật là job dài nhiều lượt; đã ghi ở 2-value-metric.md |
| Value metric (prompt Trạm 2, Chat Phản biện) | Bảng ma trận "High attribution + Low autonomy → Usage-based…" | Từ chối | Bảng do AI tự dựng, chính AI cũng nói "không phải quy tắc cứng". Không dùng làm bằng chứng; chỉ dùng ma trận Attribution × Autonomy của buổi present |
| Value metric (prompt Trạm 2, Chat Phản biện) | Không nên nói tiết kiệm đủ 18.000.000đ lương, vì vẫn còn 30% cuộc chuyển người | Một phần | Đúng là không thay hết người; Trạm 1 đã ghi phạm vi nói thật. Vẫn giữ 18.000.000đ làm mốc trần (`price` B10) vì đó là khoản khách đem ra so; mức trần lấy 50–70% của khoản này, không phải 100% |
