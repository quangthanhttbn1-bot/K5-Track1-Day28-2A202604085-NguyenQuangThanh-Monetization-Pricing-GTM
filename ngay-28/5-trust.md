# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

Bài A. Người duyệt mua: chủ / giám đốc trung tâm. Ở kênh partner-led, người duyệt thêm là EduManager (tên giả): họ chỉ đưa tiện ích vào phần mềm khi tin nó không làm hỏng uy tín của họ với 1.200 trung tâm. Mọi số liệu là tình huống giả định của đề bài A.

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Có thể sai, nên sản phẩm được thiết kế để sai ít và sai thì sửa được:
- **Nguồn trả lời:** trợ lý chỉ trả lời học phí, ưu đãi, lịch khai giảng từ bảng do trung tâm cung cấp (phần 4.000 token hướng dẫn và bảng học phí, lịch học trong mỗi lượt, Đề bài A). Mỗi câu trả lời về giá ghi kèm "theo bảng học phí cập nhật ngày …".
- **Ngoài bảng thì không tự trả lời.** Câu hỏi không có trong bảng, xin giảm giá ngoài chính sách, phàn nàn, hoặc phụ huynh muốn gặp người thì trợ lý không tự nghĩ câu trả lời. Trợ lý chuyển tư vấn viên và ghi lại số điện thoại, giờ gọi lại. Đây là 30% (900 cuộc/tháng) được chuyển người theo eval hiện tại.
- **Không cam kết thay trung tâm:** trợ lý không hứa giảm giá, không xếp lớp cuối cùng, không nhận tiền.
- **Kiểm tra:** startup đọc lại ngẫu nhiên 5% hội thoại mỗi tháng (150 cuộc, 3 phút mỗi cuộc).
- **Khi sai:** nếu trợ lý báo sai học phí hoặc lịch, startup báo trung tâm trong 24 giờ kèm đoạn hội thoại. Cuộc đó bị trừ khỏi hóa đơn (quy tắc đếm job, Trạm 1), và bảng dữ liệu được sửa ngay. Trung tâm quyết định có áp dụng mức giá trợ lý đã báo hay không.
- **Nói thật:** containment 70% đã đo bằng eval và chạy thử, nhưng tỷ lệ trả lời sai trong số cuộc trợ lý tự xong thì chưa có số đo riêng. Số này sẽ đo trong 4 tuần chạy thử với 5 trung tâm đầu (Trạm 4) và đưa vào báo cáo eval.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

- **Loại dữ liệu:** tin nhắn của phụ huynh và học viên trên Zalo OA, fanpage; tên, số điện thoại, tuổi của con, trình độ, lớp quan tâm, lịch học thử đã đặt.
- **Chủ dữ liệu:** trung tâm. Startup là bên xử lý dữ liệu thay trung tâm, theo hợp đồng.
- **Không dùng để huấn luyện mô hình** của startup, và chỉ chọn nhà cung cấp mô hình có cam kết bằng văn bản không dùng dữ liệu gửi qua API để huấn luyện. Điều khoản này của nhà cung cấp sẽ đính kèm vào hợp đồng.
- **Lưu trữ:** log hội thoại chỉ dùng cho ba việc: kiểm tra chất lượng, đếm job tính tiền, và báo cáo tháng. Người đọc lại khi kiểm tra chỉ xem số điện thoại đã che một phần.
- **Thời hạn:** giả định giữ log 12 tháng rồi xoá, vì cần đối chiếu hóa đơn và mùa tuyển sinh năm sau. Thời hạn chốt khi viết văn bản rủi ro và trách nhiệm.
- **Quy định:** áp dụng theo quy định bảo vệ dữ liệu cá nhân của Việt Nam (Nghị định 13/2023/NĐ-CP).
- **Nói thật:** văn bản chính sách dữ liệu chưa viết xong. Người làm và deadline ghi ở bảng bên dưới.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

- **Phần quan trọng nhất không nằm ở startup.** Tin nhắn gốc vẫn ở Zalo OA và fanpage, vốn là tài khoản của trung tâm. Lịch học thử do trợ lý đặt đã chảy vào lịch của EduManager.
- **Xuất dữ liệu:** bảng học phí, kịch bản tư vấn và log hội thoại xuất được ra file Excel/CSV bất kỳ lúc nào từ trang quản trị.
- **Cam kết trong hợp đồng khi ngừng dịch vụ:**
  - báo trước ít nhất 60 ngày;
  - gửi bản xuất toàn bộ dữ liệu của trung tâm;
  - sau 30 ngày thì xoá trên máy chủ của startup và gửi biên bản xoá.
- **Trung tâm không bị kẹt:**
  - Trung tâm có thể quay lại cách cũ (tư vấn viên trả lời trên Zalo OA) ngay trong ngày, vì không có dữ liệu nào bị khoá.
  - Mức hóa đơn 12.180.000 đ/tháng, so với 18.000.000 đ trả cho ca tối, cho thấy startup có lãi trên mỗi khách (biên lãi gộp 68,6%). Rủi ro "biến mất vì lỗ trên từng khách" vì vậy thấp, dù vẫn có rủi ro hết vốn.

## Bộ bằng chứng

Cột "Trạng thái" ghi `Đã có` hoặc `Chưa có`. Hôm nay là 15/12/2026; mọi deadline nằm trước tháng chạy thử đầu tiên ở kế hoạch 90 ngày (Trạm 4).

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Đã có | Containment 70% đo bằng eval và chạy thử (Đề bài A): 2.100/3.000 cuộc trợ lý tự xong, 900 cuộc chuyển người (ca khó, phụ huynh muốn gặp người). Còn thiếu tỷ lệ trả lời sai học phí, lịch: Founder đo trong 4 tuần chạy thử, bổ sung trước 31/01/2027 |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Founder viết trước 31/12/2026: ai chịu khi báo sai học phí (trừ hóa đơn, trung tâm quyết định áp giá), trung tâm có quyền tắt trợ lý bất kỳ lúc nào, chính sách dữ liệu và thời hạn lưu log |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Kỹ sư phụ trách tích hợp viết trước 31/12/2026: nếu containment tuần dưới 55% (ngưỡng sống còn 54,9%) hoặc kiểm tra chất lượng thấy trả lời sai học phí, lịch, thì trợ lý về chế độ "chỉ ghi thông tin, hẹn tư vấn viên gọi lại" cho tới khi sửa xong |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | `3-cost-price.xlsx`: chi phí 1.821 đ mỗi job hoàn thành, giá bán 5.800 đ, biên lãi gộp 68,6%, ngưỡng sống còn containment 54,9% so với eval 70%; sau chia 30% cho EduManager biên còn 55,2% |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Kỹ sư phụ trách tích hợp dựng trước 15/01/2027, khi bắt đầu chạy thử: containment tuần từng trung tâm, số cuộc chuyển người, số lịch học thử, chi phí mỗi job thật, số cuộc bị trừ vì trả lời sai |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Bản phác thảo 4 con số ở mục dưới, giá trị mẫu từ đề bài A. Số thật của từng trung tâm điền từ tháng chạy thử đầu tiên |

## Báo cáo tháng gửi người giữ tiền

Gửi chủ trung tâm ngày 1 hằng tháng, một trang, qua Zalo và trong EduManager. Giá trị mẫu: một trung tâm cỡ vừa, theo đề bài A.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Tin nhắn tối và cuối tuần được trả lời ngay | 1.350 cuộc (45% của 3.000), không cuộc nào phải chờ tới sáng hôm sau | Đây là chỗ đang mất phụ huynh: nhắn tối không ai trả lời thì nhắn sang trung tâm khác |
| Lịch học thử trợ lý đặt được | 180 lịch; nếu 30% đăng ký như hiện nay thì khoảng 54 học viên, tương đương 324.000.000 đ học phí kỳ vọng | Nói bằng học viên và học phí, thứ chủ trung tâm đo hằng tháng. Ghi rõ là "kỳ vọng", vì đăng ký còn nhờ buổi học thử và tư vấn viên |
| Cuộc tư vấn trợ lý tự xong, tư vấn viên không phải làm | 2.100 cuộc; 900 cuộc còn lại đã chuyển tư vấn viên kèm tóm tắt nhu cầu và số điện thoại | Cho thấy khối lượng việc đã nhận thay người, và tư vấn viên chỉ còn xử lý ca khó |
| Hóa đơn tháng so với chi phí ca tối | 12.180.000 đ (2.100 × 5.800 đ), so với 18.000.000 đ trả cho 2 tư vấn viên ca tối; 0 cuộc bị trừ vì trả lời sai | Người giữ tiền so trực tiếp với túi nhân sự (Trạm 1): biết mình đang trả ít hơn bao nhiêu và trả cho đúng việc đã xong |
