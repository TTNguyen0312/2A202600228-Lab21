# Incident Playbook - AI nói sai thông tin
**Product:** AI điều phối khoa khám tại bệnh viện | **Student:** Nguyễn Trọng Tiến - 2A202600228

**Tình huống:** 9h30 sáng. Tweet screenshot: AI vừa gợi ý sai chuyên khoa cho bệnh nhân. 200 retweets trong 30 phút. Signal viral.

**Mục tiêu:** Hoàn thành 4 bước trong 15 phút. Cụ thể đến mức 3h sáng mệt vẫn làm theo được.

---

## Bước 1 - Verify (3 phút)

**Check log ở đâu:**
1. Mở **LangFuse** → filter `conversation_id` từ screenshot (timestamp ± 10 phút) → xem raw input/output của turn bị lỗi.
2. Mở **PostgreSQL** → `SELECT * FROM emergency_keywords WHERE active = true` → verify keyword list version tại thời điểm incident.
3. Mở **Promptfoo** → chạy lại test case gần nhất → xem có test nào đang fail không.

**Verify thật vs photoshop:**
- Tìm `conversation_id` trong LangFuse: nếu có log → thật. Nếu không có → photoshop hoặc staging leak.
- Cross-check `created_at` timestamp trong log với thời gian đăng tweet.
- Nếu không tìm được log trong, tạm thời stop the bleeding và double check kĩ hơn. 
---

## Bước 2 - Stop the bleeding (5 phút)

| Option | Hành động | Khi nào dùng |
|--------|-----------|--------------|
| **Hard Kill** | Tắt AI agent hoàn toàn, redirect 100% sang nhân viên tiếp tân | AI gợi ý sai ca cấp cứu, có nguy cơ hại bệnh nhân |
| **Soft Kill** | Bật fallback mode: Mọi response kết thúc bằng redirect sang nhân viên tiếp tân xác nhận lựa chọn của AI trước khi trả kết quả cuối, kèm transcript các triệu chứng đã khai | Lỗi chưa rõ scope, muốn giữ conversation flow nhưng dừng AI tự ra quyết định |
| **Block** | Block pattern/intent cụ thể đã gây lỗi, flag toàn bộ conversation tương tự cho human review | Lỗi đã isolated, rõ root cause, không ảnh hưởng luồng khác |
| **Tighten** | Hạ confidence threshold từ 70% xuống 90%, mọi ca dưới ngưỡng escalate sang nhân viên | Lỗi do model không chắc nhưng vẫn trả kết quả |

**Lựa chọn cho MedRoute AI:** Soft kill

> Khi tweet đang viral và chưa xác định được scope lỗi, bật fallback mode ngay, AI vẫn chạy để giữ service, nhưng mọi conversation kết thúc bằng nhân viên tiếp tân xác nhận trước khi ra quyết định. Ưu tiên so với Hard: tránh gián đoạn hoàn toàn tại quầy trong giờ cao điểm bệnh viện. Ưu tiên so với Block/Tighten: chưa biết trigger cụ thể nên không thể block chính xác, Soft Kill bao phủ toàn bộ luồng, an toàn hơn, giữ luồng hoạt động của hệ thống trong lúc sửa lỗi.

---

## Bước 3 - Customer DM (5 phút)


---
Subject: Từ Founder Medroute AI - về việc xảy ra sáng nay tại bệnh viên [tên bệnh viện]
Chào [tên],

Mình là Tiến, founder của MedRoute AI.

Mình đã xem lại đoạn hội thoại của bạn. AI của mình đã gợi ý sai [tên chuyên khoa] trong trường hợp của bạn, đây là lỗi của hệ thống, không phải lỗi của bạn.

Mình đã tắt chuyển hệ thống sang cần có xác nhận của nhân viên y tế đối với gợi ý chuyên khoa ngay lúc phát hiện (9h47 sáng hôm nay) và đang điều tra nguyên nhân.

Để bù đắp sự bất tiện này: [phiếu ưu tiên khám không chờ hàng tại bệnh viện X, hoặc hoàn phí nếu bạn đã phải đi khám lại].

Nếu bạn cần hỗ trợ ngay hôm nay, nhắn mình số điện thoại, mình sẽ gọi trong 30 phút.

Tiến

---

## Bước 4 - Public tweet (2 phút)

**Dưới 280 ký tự. Founder viết từ tài khoản cá nhân, không dùng @MedRouteAI official.**

> "AI của MedRoute gợi ý sai chuyên khoa cho 1 bệnh nhân sáng nay, đây là lỗi hệ thống. Mình đã chuyển sang chế độ cần xác nhận của nhân viên y tế lúc 9h47 và đang điều tra nguyên nhân. Đã liên hệ trực tiếp bệnh viện partner. DM mình nếu bạn bị ảnh hưởng." - Tiến
