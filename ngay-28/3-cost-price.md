# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`, in bằng `py scripts/tom_tat.py`. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

Bài A · một trung tâm cỡ vừa, một tháng. Job = một hội thoại trợ lý tự xong (định nghĩa ở Trạm 1). 3.000 cuộc thử, containment 70%, nên có 2.100 job hoàn thành.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821 đ | cost, B40 |
| Giá sàn (3 ×) | 5.462 đ / job | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 6.000 đ / job (theo nhân công: 12.600.000 đ / tháng ÷ 2.100 job) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.800 đ / hội thoại hoàn thành | price, B6 |
| Biên lãi gộp | 68,6% | price, B21 |
| Ngưỡng sống còn | 54,9% containment | price, B34 |
| Eval hiện tại | 70,0% containment | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392 đ | cost, B38 |
| Chi phí mỗi job thử | 1.274 đ | cost, B39 |

Bốn lớp một tháng (cost B32–B37):
- API: 2.012.400 đ, tính trên 3.000 cuộc thử, vì cuộc chuyển người vẫn tốn tiền mô hình.
- Retry 8%: 160.992 đ.
- Hạ tầng: 1.200.000 đ.
- HITL (QA đọc lại 5% × 3 phút): 450.000 đ.

Không lớp nào bằng 0. Nếu chia nhầm cho job thử, chi phí mỗi job thấp hơn thực tế 30% (cost B41).

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Trung tâm tự xử lý 900 ca chuyển người/tháng bằng tư vấn viên của họ, vì Trạm 1 đã để ca khó, phụ huynh muốn gọi điện và chốt đăng ký là "Vẫn để người"; gói hybrid bán theo hội thoại trợ lý tự xong, không bán dịch vụ trọn gói. Vì vậy chỉ QA nội bộ (450.000 đ) nằm trong chi phí của startup. Nếu nhận luôn phần chuyển người (biến thể B), cost B36 cộng thêm 5.400.000 đ/tháng, tổng thành 9.223.392 đ, chi phí mỗi job thành 4.392 đ, và giá sàn 13.176 đ vượt trần 6.000 đ. Nghĩa là biến thể B không bán được ở mức giá theo nhân công.

## Giá trần: chọn cách nào

- Lý do chọn: Theo nhân công, trần là 9.000.000–12.600.000 đ/tháng (50–70% của 18.000.000 đ lương 2 tư vấn viên ca tối), tức tối đa 6.000 đ/job. Theo giá trị, trần là 32.400.000–81.000.000 đ/tháng (10–25% của 324.000.000 đ học phí tiềm năng từ 180 lịch học thử), cao gấp 6 lần. Mình chọn cách theo nhân công: chủ trung tâm tự kiểm ngay bằng bảng lương ca tối, đúng túi nhân sự đã chọn ở Trạm 1. Còn 324 triệu là học phí phụ thuộc buổi học thử, giáo viên và giá; attribution thấp (Trạm 2), nên khách sẽ không chấp nhận làm mốc.

Giá bán 5.800 đ nằm trong hành lang 5.462–6.000 đ, sát dưới trần để biên lãi gộp đạt 68,6% (trên mục tiêu 60%, dưới mốc nghi ngờ 85%). Hóa đơn một trung tâm cỡ vừa là 2.100 × 5.800 = 12.180.000 đ/tháng, thấp hơn 18.000.000 đ đang trả cho ca tối. Theo cấu trúc hybrid của Trạm 2: phí vận hành gồm 1.000 job = 5.800.000 đ/tháng. Khoản này đã lớn hơn tổng chi phí 3.823.392 đ, nên tháng vắng tin nhắn startup vẫn không lỗ.

## Ngưỡng sống còn

- Một câu: Ở giá 5.800 đ và biến thể A, containment phải đạt ít nhất 54,9% thì biên lãi gộp mới còn 60%; eval hiện tại là 70%, dư 15,1 điểm, nên chưa cần tăng giá hay đổi biến thể, chỉ cần theo dõi containment hằng tháng trong báo cáo.

Phép tính (price B34): chi phí tháng C gần như không đổi theo containment (API và QA tính trên cuộc thử), còn doanh thu bằng giá × 3.000 × containment. Biên ≥ 60% ⇔ containment ≥ C ÷ (0,4 × 5.800 × 3.000) = 3.823.392 ÷ 6.960.000 = 54,9%. Ở 54,9% có khoảng 1.648 job, vẫn trên hạn mức 1.000 job của phí nền, nên công thức không bị phí nền làm lệch.
