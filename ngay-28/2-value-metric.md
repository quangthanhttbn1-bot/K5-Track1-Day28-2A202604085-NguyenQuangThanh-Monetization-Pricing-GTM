# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

Bài A · Trợ lý tư vấn buổi tối. Job (từ Trạm 1): một cuộc hội thoại tư vấn trợ lý trả lời xong, không chuyển tư vấn viên, và khách không hỏi lại trong 24 giờ.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Cao (với job "hội thoại hoàn thành"); Thấp nếu đo bằng "đăng ký khóa" | Containment 70% đo bằng eval và chạy thử (Đề bài A). Log hội thoại có cờ chuyển người và dấu thời gian, nên biết chắc cuộc nào trợ lý tự xong. Ngược lại, đăng ký khóa còn phụ thuộc buổi học thử, giáo viên, tư vấn viên gọi lại và giá, nên không chứng minh được là nhờ AI. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | 70% cuộc (2.100/3.000) trợ lý tự làm từ đầu tới cuối; 30% (900 cuộc) phải chuyển tư vấn viên: ca khó, phụ huynh muốn gặp người (Đề bài A). Chốt đăng ký và thu tiền vẫn do người làm. |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin AI Agent | Trợ lý AI tự trả lời tin nhắn chăm sóc khách, chuyển người khi không xử lý được | Outcome: tối đa 1 outcome mỗi hội thoại. Tính khi khách xác nhận đã xong, hoặc không hỏi thêm sau câu trả lời của Fin, hoặc Fin hoàn thành một quy trình. Không tính nếu khách đòi gặp người; hội thoại mở lại thì hoàn tiền | 0,99 USD / outcome; cam kết tối thiểu 49 USD/tháng gồm 50 outcome (khi dùng với helpdesk khác); helpdesk Intercom từ 19 USD/ghế/tháng (trả năm, giá cho khách mới) | https://fin.ai/pricing · https://www.intercom.com/pricing | 15/12/2026 |
| Fchat (Việt Nam) | Chatbot và livechat trả lời inbox, comment fanpage; có trợ lý AI tính theo credits | Gói tháng theo số khách hàng lưu trữ và số nhân viên, không giới hạn hội thoại; AI tính thêm theo credits | Gói CHATBOT 299.000đ/tháng (5.000 khách hàng, 3 nhân viên, 300 credits); BUSINESS 999.000đ/tháng (10.000 khách hàng, 5 nhân viên, 500 credits); mua thêm 10.000 credits 500.000đ (giá đã gồm VAT) | https://fchat.vn/price | 15/12/2026 |

Đọc hai mốc: Fchat là đối thủ trong **túi phần mềm** (gói cố định vài trăm nghìn), chính là cái bẫy Trạm 1 tránh. Intercom Fin cho thấy thị trường đã chấp nhận **trả theo hội thoại AI tự xử lý xong**, với định nghĩa gần như job của bài này.

## Decision Note (3 câu)

1. Đơn vị chọn: Hybrid: phí cam kết tối thiểu mỗi tháng, cộng đơn giá cho mỗi hội thoại hoàn thành (job ở Trạm 1: trợ lý tự xong, không chuyển người, khách không hỏi lại trong 24 giờ); cuộc chuyển người và cuộc khách quay lại hỏi tiếp không tính tiền.
2. Attribution và autonomy, bằng chứng: Attribution cao cho "hội thoại hoàn thành" vì log có cờ chuyển người và dấu thời gian (containment 70% đo bằng eval và chạy thử), nhưng thấp cho "đăng ký khóa"; autonomy trung bình vì 30% cuộc (900/tháng) vẫn chuyển tư vấn viên. Vì vậy mình đếm theo outcome cấp hội thoại, không đếm theo đăng ký hay lịch học thử.
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Ma trận gợi ý outcome thuần, nhưng mình thêm phần nền cố định vì chủ trung tâm đang quen trả khoản cố định (lương ca tối 18.000.000đ/tháng, phần mềm gói tháng như Fchat 299.000đ) và không muốn hóa đơn nhảy theo mùa tuyển sinh. Phần nền còn giữ cho startup đủ tiền hạ tầng 1.200.000đ/trung tâm/tháng (Đề bài A) cả khi tháng vắng tin nhắn, giống mức tối thiểu 49 USD/tháng của Intercom Fin.

## Nếu chọn hybrid

- Phần nền cố định mua được: "phí vận hành", không gọi là "trả trước 1.000 job". Phí này gồm: kết nối 1 Zalo OA và 1 fanpage; cập nhật bảng học phí và lịch khai giảng; kiểm tra chất lượng (đọc ngẫu nhiên 5% hội thoại); báo cáo tháng (số job, số cuộc chuyển người, số lịch học thử, số cuộc bị trừ vì trả lời sai); và hạn mức job hoàn thành đã tính sẵn. Hạn mức tạm đặt là 1.000 job/tháng, tức khoảng một nửa trong 2.100 job của một trung tâm cỡ vừa, để tháng vắng tin nhắn trung tâm vẫn thấy mình nhận đủ dịch vụ; con số chốt và đơn giá chốt ở Trạm 3. Job vượt hạn mức tính theo cùng đơn giá. Khi số job vượt khoảng 1,5 lần mức thường (mùa tuyển sinh), hệ thống báo trước cho trung tâm, để hóa đơn không bất ngờ. Cam kết tối thiểu 3 tháng, đủ một mùa tuyển sinh để trung tâm thấy số lịch học thử.
- Rủi ro mất tiền và cách chặn: (1) Một job tư vấn dài (lộ trình IELTS, nhiều lượt) tốn chi phí hơn nhiều so với job hỏi học phí, nhưng cùng một giá. Vì vậy đơn giá ở Trạm 3 tính trên chi phí trung bình 8 lượt mỗi cuộc (Đề bài A); khi chạy thật sẽ theo dõi chi phí mỗi job theo loại câu hỏi. (2) Tỷ lệ chuyển người tăng thì doanh thu theo job giảm, nhưng hạ tầng vẫn tốn. Phí nền giữ doanh thu tối thiểu, và báo cáo tháng theo dõi tỷ lệ chuyển người để phát hiện sớm.
