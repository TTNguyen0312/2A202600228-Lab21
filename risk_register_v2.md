# Risk Register v2 - AI CRO Audit
**Product:** AI điều phối khoa khám tại bệnh viện | **Student:** Nguyễn Trọng Tiến - 2A202600228

---

## Đối chiếu: AI vs Workshop 2

| Risk | W2 Score | AI Score | Merged | Rule áp dụng |
|------|:---:|:---:|:---:|------|
| Founder bandwidth | L3·I4=**12** | L4·I4=**16** | **16** | Dùng score theo rule lấy trung bình làm tròn lên (3.5 thành 4 với likelihood) |
| Customer-facing AI bỏ sót cấp cứu | L3·I5=**15** | L3·I5=**15** | **15** | Đồng thuận - giữ nguyên |
| Vendor OpenAI pricing | L2·I2=**4** | L2·I2=**4** | **4** | Đồng thuận - giữ nguyên |
| Regulatory BYT giấy phép | — | L3·I5=**15** | **15**  | Dùng AI score, founder validate |
| Prompt injection (DPD pattern) | — | L3·I4=**12** | **12** | Dùng AI score, founder validate |
| Data privacy breach | — | L2·I5=**10** | **10** | Dùng AI score, founder validate |
| HIS không có API | — | L4·I3=**12** | **12  | Dùng AI score, founder validate |
| Single hospital dependency | — | L3·I4=**12** | **12** | Dùng AI score, founder validate |
| LLM hallucination phi cấp cứu | — | L3·I3=**9** | **9** | Dùng AI score, founder validate |
| Key engineer nghỉ | — | L3·I3=**9** | **9**  | Dùng AI score, founder validate |


---

## Top 10 Risk Register

*Likelihood 1–5 | Impact 1–5 (1 = <1 tháng runway, 5 = >6 tháng runway) | Score = L × I*

---

### RISK 1 - Founder Bandwidth: BD vs. Technical
- **Type:** Founder-bandwidth
- **If:** Founder bị kéo vào vòng BD bệnh viện liên tục (3–5 buổi gặp/deal, không uỷ quyền được)
- **Then:** Safety Layer có bug không ai fix, bệnh viện thấy lỗi live tại buổi demo
- **Leading to:** Demo thất bại, pipeline bệnh viện 2–3 stall - **3-4 tháng runway mất**
- **Likelihood:** 4 | **Impact:** 4 | **Score: 16** 🔴 KILL ZONE
- **Calibration:** W2=L3·I4=**12**, AI=L4·I4=**16** - không đồng thuận. AI đánh L cao hơn (4 vs 3): founder đang đi BD nhiều bệnh viện cùng lúc nên likelihood thực tế cao hơn W2 ước tính. Dùng score theo rule lấy trung bình làm tròn lên (3.5 thành 4 với likelihood)"
- **Mitigation:**
  1. Tuyển CTO part-time / technical co-founder trước khi bắt đầu vòng BD thứ 2.
  2. Viết runbook chi tiết cho Safety Layer: bất kỳ junior dev nào cũng deploy được trong 30 phút.
  3. Freeze feature development 1 tuần trước mỗi demo lớn, chỉ bugfix

---

### RISK 2 - Customer-facing AI: Bỏ sót ca cấp cứu
- **Type:** Customer-facing
- **If:** Safety Layer miss keyword cấp cứu hoặc bị bypass trong một lần deploy do lỗi của dev
- **Then:** Bệnh nhân triệu chứng nguy hiểm nhận gợi ý đặt lịch thông thường, 1 ca bỏ sót được ghi nhận
- **Leading to:** Bệnh viện hủy hợp đồng + chi phí pháp lý - **~4 tháng runway mất**
- **Likelihood:** 3 | **Impact:** 5 | **Score: 15** 🔴 KILL ZONE
- **Calibration:** W2=15, AI=15 - đồng thuận, không cần điều chỉnh
- **Mitigation:**
  1. Safety Layer chạy TRƯỚC LLM, keyword list lưu trong database được versioned, chỉ bác sĩ ký duyệt được update
  2. Promptfoo automated test 50+ ca cấp cứu, CI block nếu bất kỳ ca nào fail, $0/tháng
  3. LangFuse alert real-time khi phát hiện emergency keyword trong output mà không có escalation - $0–$49/tháng

---

### RISK 3 - Regulatory: Bộ Y tế yêu cầu giấy phép
- **Type:** Regulatory
- **If:** Bộ Y tế classify MedRoute là "phần mềm hỗ trợ chẩn đoán y tế" trước khi pilot go-live
- **Then:** Toàn bộ pilot bị đình chỉ vô thời hạn chờ xét duyệt hồ sơ (ước tính 6–12 tháng)
- **Leading to:** 0 doanh thu trong thời gian chờ - **3-6 tháng runway mất**
- **Likelihood:** 3 | **Impact:** 5 | **Score: 15** 🔴 KILL ZONE
- **Mitigation:**
  1. Reframe ngay trong tài liệu pháp lý: "chatbot điều hướng hành chính", không đưa kết luận bệnh lý, $0
  2. Thêm disclaimer bắt buộc trong mọi response: "Đây không phải tư vấn y tế, vui lòng gặp bác sĩ để chẩn đoán"
  3. Pre-consult 1 luật sư y tế trước khi ký MOU bệnh viện đầu tiên, budget dự trù 7 triệu VND một lần

---

### RISK 4  Prompt Injection Attack
- **Type:** Reputational
- **If:** Bệnh nhân hoặc bên thứ 3 nhập prompt injection để override Safety Layer hoặc khiến AI output nội dung nguy hiểm.
- **Then:** Screenshot viral, AI nói nội dung không kiểm soát được, bệnh viện partner panic hủy hợp đồng ngay.
- **Leading to:** Toàn bộ pipeline bệnh viện đóng băng - **~4 tháng runway mất**
- **Likelihood:** 3 | **Impact:** 4 | **Score: 12** 🟠 WATCH
- **Mitigation:**
  1. Input sanitization layer: strip/flag các pattern injection phổ biến trước khi vào LLM, 1-2 ngày build, $0
  2. Output validation: LLM response phải match whitelist chuyên khoa, bất kỳ output ngoài whitelist → fallback
  3. Rate limiting per session: >10 turns bất thường → auto-flag cho human review

---

### RISK 5 - Single Hospital Dependency: Key Contact Rời Đi
- **Type:** Founder-bandwidth
- **If:** Giám đốc / trưởng khoa tiếp nhận đã ký MOU tại bệnh viện pilot chuyển công tác hoặc nghỉ hưu
- **Then:** Người mới không biết về dự án, không có quan hệ với founder, phải restart BD từ đầu
- **Leading to:** Mất pilot duy nhất, trễ fundraising, **~4 tháng runway mất**
- **Likelihood:** 3 | **Impact:** 4 | **Score: 12** 🟠 WATCH
- **Mitigation:**
  1. Ký MOU với ít nhất 2 người từ phía bệnh viện (giám đốc + trưởng khoa tiếp nhận)
  2. Xây quan hệ với IT department song song, họ ít bị rotate hơn lãnh đạo
  3. Document monthly pilot result gửi cho cả ban giám đốc, không chỉ 1 người

---

### RISK 6 - Data Privacy Breach: Rò rỉ Log Bệnh Nhân
- **Type:** Regulatory
- **If:** Conversation log chứa triệu chứng + tên bệnh nhân bị rò rỉ (SQL injection, misconfigured DB)
- **Then:** Vi phạm Nghị định 13/2023 về bảo vệ dữ liệu cá nhân, bệnh viện bị liên đới pháp lý
- **Leading to:** Bệnh viện hủy hợp đồng ngay + tiền phạt + báo chí - **~5 tháng runway mất**
- **Likelihood:** 2 | **Impact:** 5 | **Score: 10** 🟠 WATCH
- **Mitigation:**
  1. Không lưu tên/SĐT bệnh nhân trong conversation log, chỉ lưu `session_id` anonymous
  2. Encrypt at rest toàn bộ database, PostgreSQL pgcrypto, $0 thêm
  3. Retention policy: tự động xóa log sau 30 ngày, không giữ dài hơn cần thiết

---

### RISK 7 - HIS Không Có API: Booking NEXT Bị Block
- **Type:** Vendor
- **If:** Bệnh viện pilot dùng HIS nội bộ đóng, IT từ chối mở API ngoài vì policy bảo mật
- **Then:** Tính năng booking slot real-time (NEXT milestone) không triển khai được đúng hạn
- **Leading to:** Mất differentiator so với BookingCare, trễ revenue, **~3 tháng runway mất**
- **Likelihood:** 4 | **Impact:** 3 | **Score: 12** 🟠 WATCH
- **Mitigation:**
  1. Plan B sẵn sàng từ ngày 1: cấp số thứ tự khám local (không cần HIS), $0 build thêm
  2. Đàm phán với IT department trước khi ký MOU, có API không là điều kiện cần
  3. Target bệnh viện tư nhân trước (ít hơn bệnh viện công về IT policy)

---

### RISK 8 - Vendor: OpenAI Thay Đổi Pricing / Rate Limit
- **Type:** Vendor
- **If:** OpenAI tăng giá 3× hoặc giảm rate limit đột ngột trong giờ cao điểm bệnh viện
- **Then:** Agent bị timeout, team dừng service khẩn để đổi provider
- **Leading to:** 1-2 tuần downtime, bệnh viện mất tin tưởng, **~2 tháng runway mất**
- **Likelihood:** 2 | **Impact:** 2 | **Score: 4** 🟢 ACCEPT
- **Calibration:** W2=4, AI=4, đồng thuận, Plan B đã có sẵn (swap provider 1-2 ngày)
- **Mitigation:**
  1. Abstract LLM layer: chỉ cần đổi `base_url` + `api_key` để swap sang Claude Haiku / Gemini Flash, 1 ngày
  2. Monitor spending daily bằng OpenAI dashboard alert - $0
  3. Giữ sẵn API key của provider thứ 2 trong môi trường staging, test hàng tuần

---

### RISK 9 - LLM Hallucination Phi Cấp Cứu: Routing Sai Hệ Thống
- **Type:** Customer-facing
- **If:** LLM consistently routing sai một nhóm triệu chứng thông thường (không phải cấp cứu) sang chuyên khoa sai
- **Then:** Nhân viên tiếp tân phải xử lý làn sóng bệnh nhân đến nhầm khoa, complain với ban giám đốc
- **Leading to:** Bệnh viện không renew contract - **~3 tháng runway mất**
- **Likelihood:** 3 | **Impact:** 3 | **Score: 9** 🟡 MITIGATE
- **Mitigation:**
  1. Weekly accuracy audit: sample 20 conversation, bác sĩ review routing decision khoảng 1h/tuần
  2. Đo tỷ lệ bệnh nhân đến đúng khoa (từ dữ liệu nhân viên tiếp tân), KR2 trong OKR
  3. Fine-tune prompt với feedback từ bác sĩ sau mỗi 2 tuần pilot

---

### RISK 10 - Key Engineer Nghỉ: Safety Layer Không Ai Maintain
- **Type:** Founder-bandwidth
- **If:** Backend engineer duy nhất nghỉ (equity dispute, better offer từ big tech)
- **Then:** Không ai maintain Safety Layer code, critical bug không được fix trong vài tuần
- **Leading to:** Hệ thống không ổn định, pilot phải tạm dừng - **~3 tháng runway mất**
- **Likelihood:** 3 | **Impact:** 3 | **Score: 9** 🟡 MITIGATE
- **Mitigation:**
  1. Viết documentation đầy đủ cho Safety Layer ngay tuần này — bất kỳ dev nào đọc trong 2h là hiểu
  2. Vesting cliff 1 năm với engineer, không cliff thì không bắt đầu
  3. Giữ quan hệ với 2 freelance dev quen biết, có thể onboard trong 1 tuần nếu cần
