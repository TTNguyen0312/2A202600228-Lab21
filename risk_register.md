# Risk Register - If / Then / Leading to
**Product:** AI điều phối khoa khám tại bệnh viện | **Student:** Nguyễn Trọng Tiến - 2A202600228

---

## Risk 1 - Vendor Risk
**OpenAI thay đổi pricing / rate limit / ToS đột ngột**

- **If** OpenAI tăng giá 3× hoặc giảm rate limit trong giờ cao điểm bệnh viện.
- **Then** Agent bị timeout liên tục tại quầy tiếp tân, team phải dừng service khẩn để chuyển sang provider khác.
- **Leading to** 1 đến 2 tuần downtime + bệnh viện pilot mất tin tưởng, trễ convert sang paying = 1 đến 2 tháng runway mất.

---

## Risk 2 - Customer-facing AI Risk
- **If** Safety Layer miss keyword cấp cứu hoặc bị bypass trong một lần deploy,
- **Then** Bệnh nhân có triệu chứng nguy hiểm (đau ngực, khó thở...) nhận gợi ý đặt lịch thông thường, dẫn đến 1 ca bị bỏ sót được ghi nhận tại bệnh viện pilot,
- **Leading to** bệnh viện hủy hợp đồng + chi phí pháp lý tối thiểu = 4 tháng runway mất.

---

## Risk 3 - Founder Bandwidth Risk
**Founder ốm hoặc bị kẹt task, critical bug không ai fix**

- **If** Founder (technical lead duy nhất) ốm 3 ngày hoặc bị kéo vào business dev / fundraising dồn dập,
- **Then** Critical bug trong Safety Layer hoặc conversation flow không được kiểm tra để fix kịp, bệnh viện pilot phải tạm dừng sử dụng,
- **Leading to** mất momentum pilot, bệnh viện chuyển sang giải pháp khác, trễ fundraising = ~3 đến 4 tháng runway mất.

---

## Scoring

| Risk | Likelihood (1–5) | Impact (1–5, theo tháng runway) | Score |
|------|:-:|:-:|:-:|
| Vendor risk (OpenAI) | 2 | 2 | **4** |
| Customer-facing AI risk | 3 | 5 | **15** |
| Founder bandwidth risk | 3 | 4 | **12** |

*Likelihood: 1 = rất khó xảy ra, 5 = gần như chắc chắn*
*Impact: 1 = < 1 tháng runway, 5 = 4+ tháng runway*

---

## 2×2 Matrix

![Risk Matrix](risk_matrix.svg)
