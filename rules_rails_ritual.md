# Rules · Rails · Ritual
**Product:** AI điều phối khoa khám tại bệnh viện | **Student:** Nguyễn Trọng Tiến — 2A202600228

---

## Risk lớn nhất
AI triage agent bỏ sót ca cấp cứu: Gợi ý bệnh nhân đặt lịch khám thông thường thay vì chỉ đường đến khoa Cấp cứu ngay lập tức đối với ca nguy hiểm.

---

## R1 - RULES

| # | Rule |
|---|------|
| **Cấm cụ thể** | Nghiêm cấm để LLM (OpenAI / Claude / Gemini) xử lý và trả kết quả trực tiếp cho bất kỳ input nào trước khi Safety Rule Layer chạy keyword matching emergency. Không có ngoại lệ, không có "chỉ test thôi". |
| **Allowed alternative** | Safety Rule Layer tự build (Python regex + keyword list, $0/tháng) chạy **trước LLM**. Danh sách keyword (đau ngực, khó thở, đột quỵ, bất tỉnh, chảy máu không cầm, co giật, v.v.) lưu trong database nội bộ, chỉ bác sĩ cộng tác mới có quyền thêm/xóa, mọi thay đổi đều versioned và có log. |
| **Hậu quả vi phạm** | Engineer deploy bản production bỏ qua hoặc tắt Safety Layer → founder 1-on-1 ngay trong ngày. Tái diễn lần 2 → let go. |
| **Update mechanism** | Keyword list emergency lưu trong database nội bộ (PostgreSQL bảng `emergency_keywords`, versioned). Bác sĩ cộng tác review và commit thay đổi qua admin portal, mọi update tạo version mới, không overwrite, có timestamp + tên bác sĩ ký duyệt. Safety Layer load keyword từ database khi khởi động, không hardcode trong code. |

---

## R2 - RAILS

| Tool | Mục đích | Cost |
|------|----------|------|
| **LangFuse** (langfuse.com) | Trace & log toàn bộ conversation, tự động alert (Slack/email) khi phát hiện keyword cấp cứu trong output LLM mà không có emergency escalation | $0/tháng (Hobby) → $49/tháng (Pro, khi scale > 1 bệnh viện) |
| **Promptfoo** (promptfoo.dev) | Chạy automated test suite 50 ca cấp cứu trước mỗi lần deploy, nếu bất kỳ ca nào bị miss thì CI block, không được merge | $0/tháng (open-source, self-hosted) |

**Tổng cost Rails: $0–$49/tháng** 

---

## R3 — RITUAL

**Thời điểm:** Thứ Hai hàng tuần, 9:00-9:30 sáng (30 phút).

**Việc làm:**
1. Mở LangFuse dashboard → lọc 10 conversation ngẫu nhiên + toàn bộ conversation bị cảnh báo cấp cứu trong tuần.
2. Kiểm tra: có ca nào Safety Layer im lặng nhưng lẽ ra phải escalate không?
3. Nếu có → thêm keyword vào list, tạo test case mới trong Promptfoo ngay trong buổi đó.

**Question founder hỏi team (mỗi thứ Hai):**
> "Tuần này Promptfoo có test case nào fail không? LangFuse có alert nào bị bỏ qua không?"

**Question founder hỏi bệnh viện partner (mỗi thứ Sáu, 5 phút qua Zalo):**
> "Tuần này nhân viên tiếp nhận thấy ca nào AI routing sai hoặc không cảnh báo cấp cứu kịp không?"

---

## Self-check

| Tiêu chí | Kết quả |
|----------|---------|
| Tổng cost Rails ≤ $500/tháng? | $0-$49/tháng |
| Ritual implement được trong 1 tuần? | LangFuse setup ~2h, Promptfoo viết 50 test case ~1 ngày |
