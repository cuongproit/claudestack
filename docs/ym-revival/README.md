# Project Buzz — Kế hoạch hồi sinh trải nghiệm Yahoo! Messenger

> Tài liệu nội bộ · v0.1 · 29/11/2026
>
> | File | Nội dung |
> |---|---|
> | **README.md** (file này) | Kế hoạch tổng: phạm vi, lộ trình, team, ngân sách, kiếm tiền, rủi ro, các quyết định cần chốt |
> | [FEATURES.md](./FEATURES.md) | Kiểm kê toàn bộ tính năng YM và phase làm từng cái |
> | [ARCHITECTURE.md](./ARCHITECTURE.md) | Kiến trúc kỹ thuật, protocol, data model, chi phí hạ tầng |
>
> "Project Buzz" chỉ là tên mã nội bộ, không phải tên sản phẩm.

---

## 0. Tóm tắt điều hành

1. **Clone 100% được, nhưng là 100% tính năng và cảm giác, không phải 100% tài sản của Yahoo.**
   - Làm lại được toàn bộ cơ chế: buddy list, tâm trạng, ẩn nick, ẩn với từng người, BUZZ, emoticon, phông chat, tin offline, conference, phòng chat, voice, webcam.
   - **Không dùng** tên "Yahoo", logo, bộ emoticon, âm thanh hay tên tính năng thương hiệu của họ. Tất cả vẽ và thu mới.
   - Dùng asset gốc thì app sẽ bị takedown và tài khoản developer gặp rủi ro.
2. **Thứ quyết định thắng thua không phải tính năng, mà là 3 "vũ khí hoài niệm" chỉ app này có:**
   - (a) Lấy lại **đúng nick Yahoo cũ**, xác minh qua Yahoo.
   - (b) **Mở lại lịch sử chat 2005–2012** từ file archive trên ổ cứng cũ.
   - (c) **Tìm lại bạn cũ** từ chính archive đó.

   Ba thứ này giải luôn bài toán chết người của mọi app chat: **cold start** (vào app mà không có ai để chat).
3. **Đây không phải app D0/D7.**
   - App chat sống bằng network effect. User cài một mình, không có bạn, thì churn ngay. Mua UA kiểu D0 vào một app trống bạn bè là đốt tiền.
   - Growth phải đến từ claim nick, mời bạn cũ và PR/TikTok hoài niệm.
   - UA chỉ dùng để mồi theo cụm, và tối ưu theo sự kiện **"kết nối được ≥ 3 bạn"**, không theo install hay ad revenue.
4. **Lộ trình khoảng 11 tháng tới 100% tính năng, có cổng go/no-go sau 4 tuần đầu:**

   | Phase | Thời gian | Nội dung |
   |---|---|---|
   | 0 | 12/2026 | Validate bằng landing "giữ nick", rồi **gate** |
   | 1 | 01–03/2027 | MVP chat 1:1 "như 2008" trên Android, iOS, Web, Windows → closed beta |
   | 2 | 04–05/2027 | Chat đầy đủ như YM 9/10, cộng import archive |
   | 3 | 06–07/2027 | Gọi thoại, video, webcam → **public launch 17/07/2027, tròn 9 năm ngày YM đóng cửa** |
   | 4 | 08–10/2027 | Phòng chat + voice room, chỉ mở khi hệ thống kiểm duyệt đã sẵn sàng |

5. **Stack:**
   - Backend TypeScript tự viết (WebSocket + Protobuf, PostgreSQL, Redis), LiveKit cho voice/video.
   - Web chính là repo ClaudeStack này (Next.js). Desktop dùng Tauri. Mobile native Kotlin/Swift, đúng skill team.
   - Toàn bộ hạ tầng đặt tại VN.
6. **Team khoảng 11–13 người.**
   - Phải **tuyển mới 2 backend realtime + 1 DevOps**, vì UmaxSoft chưa có năng lực này. Thêm 1–2 người kiểm duyệt khi mở phòng chat.
   - Chi phí ước tính: tới public launch khoảng **₫3,2–4,2 tỷ**, tới 100% khoảng **₫4,2–5,4 tỷ**, chưa tính marketing launch (§8).
7. **Pháp lý VN là ràng buộc kiến trúc, không phải việc để làm sau.**
   - Xác thực tài khoản bằng số điện thoại cho tính năng mạng xã hội.
   - Lưu dữ liệu tại VN.
   - Luật Bảo vệ dữ liệu cá nhân có hiệu lực từ 2026.
   - Nghĩa vụ của dịch vụ OTT theo Luật Viễn thông 2023.
   - Telegram bị chặn ở VN năm 2025 là tiền lệ phải nhìn thẳng (§6).
8. **Hòa vốn vận hành sau launch ở khoảng 85k–250k DAU**, tùy ARPDAU (giả định ở §7.4). MO điền số thật để chốt.

---

## 1. Bối cảnh và cơ hội

- YM đóng cửa ngày **17/07/2018**. Ở VN, YM từng là "hạ tầng giao tiếp" của cả một thế hệ: chat bạn bè, chat công việc, shop online gắn nick hỗ trợ trực tuyến, phòng chat theo vùng. Chi tiết ở Phụ lục A.
- **Tệp mục tiêu: 8x–9x, nay 30–45 tuổi.** Có thu nhập, nhiều người làm văn phòng (ngồi máy tính cả ngày), nhu cầu hoài niệm cao. Nội dung "hồi đó chat Yahoo" vẫn viral định kỳ trên mạng xã hội.
- **Khoảng trống so với Zalo/Messenger:**
  - Hai app này lấy số điện thoại hoặc Facebook làm danh tính, có "đã xem", có "hoạt động 5 phút trước".
  - Không có **nick** làm danh tính, không có **ẩn nick**, không có văn hóa **tâm trạng**, không có BUZZ.
- **Định vị:** *"Messenger thứ hai của thế hệ từng chat Yahoo. Có nick, có ẩn nick, có BUZZ, không có 'đã xem'."* Không đối đầu Zalo. Đây là "phòng khách riêng" của nhóm bạn cũ.
- **Nói thẳng:** hoài niệm tạo ra một cơn sóng cài đặt, nhưng không tự tạo retention. Kế hoạch phải có lý do để người dùng ở lại (§4.3), nếu không thì D30 sẽ sập.

---

## 2. "Clone 100%": làm được gì, không được làm gì

| Hạng mục | Clone? | Cách làm |
|---|---|---|
| Tính năng và cơ chế (BUZZ, ẩn nick, stealth, tâm trạng, phòng chat…) | ✅ Clone đủ | Ý tưởng và chức năng không được bảo hộ bản quyền |
| Luồng UX, bố cục (buddy list dọc, cửa sổ chat rời, toast góc màn hình) | ✅ Clone đủ | Đây là pattern chung của mọi IM thời đó |
| Mã gõ emoticon phổ thông (`:)` `:D` `:((` `=))` `:x`) | ✅ Giữ | Chuỗi ký tự ai cũng gõ, là phản xạ của người dùng |
| **Hình** emoticon, phông chat (IMVironments), Audibles, avatar | ❌ → 🔁 | Vẽ bộ mới hoàn toàn theo quy trình clean-room (§3.5) |
| **Âm thanh** (báo bạn online, tin nhắn, BUZZ) | ❌ → 🔁 | Thu/thiết kế âm thanh mới, cùng *vai trò*, không cùng *bản ghi* |
| Tên "Yahoo", "Yahoo! Messenger", logo, màu nhận diện, tên tính năng thương hiệu ("IMVironments", "Audibles") | ❌ → 🔁 | Brand riêng, tên tính năng riêng |
| File cài đặt gốc, patch client cũ để kết nối server mới | ❌ | Vi phạm bản quyền phần mềm; client cũ cũng có lỗ hổng bảo mật |
| Chữ "Yahoo" trên store (tên app, icon, screenshot, mô tả) | ❌ | Chỉ xuất hiện ở nút **"Đăng nhập bằng Yahoo"** theo guideline của Yahoo. PR có thể nhắc YM ở mức mô tả, phải qua luật sư |

**Vì sao chuyện này sống còn với UmaxSoft:**
- Một khiếu nại IP là app bị gỡ.
- Strike tích lũy ảnh hưởng tới cả tài khoản developer.
- Phải publish trên một **account riêng, sạch**, không đặt chung với portfolio app D0/D7.

---

## 3. Trải nghiệm cốt lõi

### 3.1 Bản tham chiếu

**Bản tham chiếu là YM 8.x–10 (khoảng 2006–2010)**, giai đoạn đỉnh cao ở VN. Lấy thêm vài điểm hay của bản app 2015 (thu hồi tin, ảnh nhiều tấm). Timeline đầy đủ ở Phụ lục A.

### 3.2 "Con người trước, hội thoại sau"

- Zalo/Messenger mở ra là **danh sách hội thoại**. YM mở ra là **danh sách bạn bè kèm trạng thái**: ai đang online, ai đang ẩn (mà mình không biết), ai đổi tâm trạng.
- Đó là lý do người ta mở YM ngay cả khi không định chat với ai.
- Mobile: tab mặc định là **Bạn bè** (buddy list). Các tab còn lại: Tin nhắn, Tâm trạng (feed), Phòng chat, Tôi.

### 3.3 Mười khoảnh khắc làm nên "cảm giác YM" (QA phải test đủ)

1. Bạn vừa online: **âm báo đặc trưng** + toast trượt lên ở góc phải dưới màn hình.
2. **BUZZ!!!** làm cửa sổ rung, có âm thanh, chữ BUZZ đậm đỏ hiện trong khung chat. Trên mobile: rung máy và rung màn hình.
3. Gõ `:))` là hiện ngay mặt cười động.
4. **Ẩn nick** mà không ai biết, vì không có "last seen".
5. **Tâm trạng** đổi là cả buddy list thấy ngay; dropdown nhớ các tâm trạng cũ.
6. Cửa sổ chat rời bật lên hoặc nhấp nháy trên taskbar khi có tin.
7. "X đang gõ…" ở đáy cửa sổ chat.
8. **Chữ màu, chữ 7 màu** (gradient).
9. Đăng nhập là thấy "Bạn có N tin nhắn offline".
10. Phông chat đổi là **cả hai bên cùng thấy**.

### 3.4 Hai chế độ giao diện

- **Retro:** skin kiểu 2008, font và màu theo người gửi, cửa sổ rời, âm thanh cổ điển.
- **Hiện đại:** sạch, dễ đọc, dark mode.
- Cùng dữ liệu, chỉ đổi lớp hiển thị. Người dùng tự bật/tắt.

### 3.5 Sản xuất asset gốc (clean-room)

| Asset | Số lượng | Ghi chú |
|---|---|---|
| Emoticon động | 60 chuẩn + 20 ẩn (MVP) → khoảng 100 (Phase 2) | Bản retro khoảng 20 px và bản HD |
| Phông chat | 15–20 (5 miễn phí) | Thuộc tính của hội thoại, hai bên cùng thấy |
| Sticker có tiếng (thay Audibles) | 10–20 | Dùng mascot gốc |
| Âm thanh sự kiện | 15–20 | Bạn online/offline, tin nhắn, BUZZ, lời mời, cuộc gọi… |
| Mascot | 1–3 nhân vật | **Tài sản IP của mình**, giống cách LINE làm với Brown & Cony |
| Skin, icon trạng thái, icon app/khay | 3–5 skin, khoảng 12 icon | |

**Quy trình bắt buộc:**
1. Brief bằng lời mô tả cảm xúc và chức năng. **Không đưa hình hay âm thanh của Yahoo cho người làm tham khảo.**
2. Phong cách và palette riêng.
3. Lưu hồ sơ nguồn gốc: file gốc, tác giả, ngày tạo, hợp đồng chuyển giao quyền tác giả.
4. Nếu dùng AI hỗ trợ: không prompt bằng "Yahoo" hay nhân vật có bản quyền; designer phải chỉnh sửa đáng kể; lưu lại prompt.
5. Review IP trước khi phát hành mỗi pack.

### 3.6 Tên sản phẩm (ứng viên để khởi động, phải tra cứu nhãn hiệu)

| Tên | Ý | Ghi chú |
|---|---|---|
| **Hú** | "Hú tao cái" = gọi nhau | BUZZ có thể đặt là "Hú!": hành động đặc trưng trùng với tên sản phẩm |
| **Ới** | Tiếng gọi thân mật | Domain có dấu, cần biến thể không dấu |
| **Onl** | Teencode "đang onl" của chính thế hệ đó | Gợi đúng tệp |
| **Nick** | Đúng tinh thần | Từ thông dụng, khó bảo hộ |

Chữ "BUZZ" giữ làm nhãn tính năng nếu luật sư xác nhận không vướng. Nếu vướng thì dùng động từ của brand (ví dụ "Hú!").

---

## 4. Tăng trưởng

### 4.1 Ba vũ khí hoài niệm

| Vũ khí | Cơ chế | Vì sao mạnh |
|---|---|---|
| **Lấy lại nick cũ** | Xác minh qua "Đăng nhập bằng Yahoo" hoặc OTP gửi tới hộp thư Yahoo, rồi giữ đúng nick + huy hiệu "Nick gốc" ([ARCHITECTURE §6](./ARCHITECTURE.md#6-lấy-lại-nick-yahoo-cũ-claim-nick)) | Chạy được **trước khi có app** (waitlist); tạo FOMO "giữ nick kẻo mất"; ai cũng muốn khoe |
| **Mở lại chat cũ** | App desktop đọc file archive `.dat` trên ổ cứng cũ, hiện "Nhật ký chat cũ", "Ngày này năm xưa" ([ARCHITECTURE §7](./ARCHITECTURE.md#7-import-lịch-sử-chat-ym-cũ-dat--chỉ-có-trên-desktop)) | Khoảnh khắc cảm xúc mạnh nhất; chỉ app này có; cực dễ thành content |
| **Tìm lại bạn cũ** | Tên các thư mục trong archive chính là danh sách người từng chat → đối chiếu với nick đã claim → gợi ý kết bạn; người chưa có thì mời qua email Yahoo của họ | Giải cold start: mỗi người vào kéo theo bạn cũ của họ |

### 4.2 Vòng lặp viral

```
Thấy content "lấy lại nick Yahoo" → vào landing → claim nick → nhận thẻ chia sẻ
   "Tao lấy lại nick [abc] rồi — mày còn nhớ nick mày không?"
        → bạn cũ thấy → claim → …
Cài app desktop → import archive → thấy 50 nick bạn cũ → mời → họ claim → …
```

Theo dõi **k-factor** hằng tuần, tách riêng nguồn: thẻ chia sẻ, email mời, gợi ý từ archive.

### 4.3 Lý do để ở lại sau cơn hoài niệm

| Lý do | Cho ai |
|---|---|
| **Riêng tư kiểu cũ:** ẩn nick, ẩn với từng người, không "đã xem" bắt buộc, không "last seen" | Người ngại áp lực của Zalo/Messenger |
| **Desktop cho dân văn phòng:** nhẹ, cửa sổ rời, BUZZ đồng nghiệp | 8x–9x ngồi máy tính cả ngày |
| **Nhóm bạn cũ** (lớp, cơ quan, hội chat ngày xưa) | Nhóm đã kéo nhau vào từ đợt claim nick |
| **Bảng tin tâm trạng** | Thay cho status Facebook, nhỏ và thân hơn |
| **Phòng chat theo tỉnh/sở thích** (Phase 4) | Người muốn gặp người lạ có kiểm soát |
| **Mini-game trong chat** (cờ caro, cờ vua… ở Phase 5) | Tăng thời gian phiên |
| **"Ngày này năm xưa"** từ archive cũ | Kéo quay lại định kỳ, không cần push spam |

### 4.4 Go-to-market

- **Phase 0:** landing "Giữ nick" + referral; 10–20 video TikTok/Reels hoài niệm (âm thanh tự làm); test UA nhỏ trên Meta và TikTok để đo CPL.
- **Creative hoài niệm là "TikTok-native".** Đây là cơ hội để scale TikTok Ads, kênh team đang chi rất ít.
- **PR:** báo chí VN thích chuyện hoài niệm. Mốc **17/07/2027 (9 năm ngày YM đóng cửa)** là cái hook tự nhiên.
- **UA sau launch:**
  - Không tối ưu theo install hay ROAS D0/D7.
  - Tối ưu theo **custom event `activated` (≥ 3 bạn được chấp nhận trong 72h)**.
  - Mua theo **cụm**: cùng thành phố, cùng độ tuổi, lookalike của người đã mời bạn thành công. Bạn bè phải vào cùng lúc thì mới có network.
- **Launch theo đợt:** mở cho người đã claim nick trước; ai mời được nhiều bạn cũ thì được vào sớm.

---

## 5. Lộ trình chi tiết

> Đã tính Tết Nguyên đán 2027 (khoảng 06/02, nghỉ khoảng 1,5 tuần) và nghỉ 30/4–1/5.
> Hệ số tăng tốc nhờ AI áp cho client/UI. Backend, hạ tầng và kiểm duyệt tính thận trọng, vì đây là chỗ không được phép sai.

| Phase | Thời gian | Mục tiêu | Đầu ra chính | Cổng ra |
|---|---|---|---|---|
| **0. Validate** | 01/12 – 31/12/2026 | Chứng minh có nhu cầu; chốt brand, kiến trúc, pháp lý | Landing + claim nick + referral; design system v0; POC realtime; ý kiến luật sư | **Gate go/no-go** (§9) |
| **1. MVP "chat như 2008"** | 04/01 – 09/04/2027 | Chat 1:1 đủ "cảm giác YM" | Android, iOS, Web, Windows (beta) | Closed beta với người đã claim nick |
| **2. Chat đầy đủ** | 12/04 – 18/06/2027 | Ngang YM 9/10 về chat | Conference/nhóm, file, phông chat, sticker có tiếng, import archive, bảng tin tâm trạng, macOS, IAA/IAP v1 | Open beta |
| **3. Voice/Video** | 21/06 – 17/07/2027 | Gọi thoại, video, webcam kiểu YM | VoIP 1:1, video, "mời xem webcam", voice trong nhóm; pentest; hardening | **Public launch 17/07/2027** |
| **4. Phòng chat** | 20/07 – 31/10/2027 | Phòng chat công khai an toàn | Danh mục phòng, voice room, kiểm duyệt AI + người, 18+ | **Gate T&S** trước khi mở |
| **5. Mở rộng** | Từ 11/2027 | Tăng retention và doanh thu | Mini-game, avatar toàn thân, nhạc đang nghe, widget website, E2EE tùy chọn, phòng do user tạo | Theo KPI |

### Phase 0 (4–5 tuần): làm gì cụ thể

- **Brand:** 3–5 tên → tra cứu nhãn hiệu tại Cục Sở hữu trí tuệ và WIPO → domain, handle mạng xã hội.
- **Landing "Giữ nick"** trên chính repo này: đăng nhập bằng Yahoo / OTP email → giữ nick → thẻ chia sẻ → referral → dashboard số liệu.
- **Thiết kế:** design system retro v0, 10 màn hình chính (login, buddy list, cửa sổ chat, picker emoticon, đổi tâm trạng, thêm bạn, cài đặt, profile, toast, tray), brief emoticon và âm thanh.
- **Spike kỹ thuật:**
  - Presence + BUZZ realtime cho 2 user trên web.
  - Tauri: đa cửa sổ, tray, toast.
  - Parser `.dat` với file archive thật.
  - Load test 10k kết nối.
  - So sánh 2–3 nhà cung cấp cloud VN.
- **Pháp lý:** tư vấn NĐ 147/2024, Luật Viễn thông 2023 / NĐ 163/2024, Luật BVDLCN, chính sách nick, ToS và Privacy.
- **Tuyển dụng:** mở tuyển 2 backend + 1 DevOps ngay (thường mất 4–8 tuần).
- **Content và UA test** để đo CPL.

### Phase 1: phạm vi MVP

Danh sách đầy đủ ở [FEATURES.md](./FEATURES.md), cột Phase = 1. Tóm tắt:

- **Tài khoản:** OTP số điện thoại, nick, claim nick, profile/avatar, 2FA, quản lý thiết bị.
- **Buddy list:** nhóm, thêm bạn cần đồng ý, ignore, **stealth từng người**, tên gợi nhớ.
- **Presence:** trạng thái dựng sẵn, tâm trạng (có cờ bận), **ẩn nick**, idle, icon mobile, báo online/offline bằng âm thanh + toast.
- **Chat 1:1:** đậm/nghiêng/gạch chân/màu, 80 emoticon (60 chuẩn + 20 ẩn), **BUZZ**, đang gõ, tin offline, sync đa thiết bị, push, gửi ảnh.
- **An toàn (bắt buộc theo store):** report, block, hộp "tin nhắn chờ" cho người lạ, admin console cơ bản.
- **Desktop Windows:** cửa sổ rời, tray, toast, autostart, auto-update.

---

## 6. Pháp lý và tuân thủ

> Phần này là **tóm tắt để định hướng**, không phải ý kiến pháp lý. Phase 0 bắt buộc có luật sư xác nhận.

*(Đang cập nhật từ nghiên cứu, xem các mục bên dưới.)*

---

## 7. Mô hình kiếm tiền

### 7.1 Nguyên tắc

1. **Không thu tiền phần lõi hoài niệm:** BUZZ, ẩn nick, stealth, tâm trạng, claim nick, import archive (trên máy) luôn miễn phí.
2. **Không bao giờ có quảng cáo trong khung chat 1:1.** Đó là nơi giữ retention.
3. **Chưa bật quảng cáo ở Phase 1** (closed beta). Chỉ bật khi chỉ số activation ổn định.

### 7.2 IAA: vị trí đặt quảng cáo

| Vị trí | Format | Bật từ | Quy tắc |
|---|---|---|---|
| Đáy buddy list (mobile) | Adaptive banner | Phase 2 | Ẩn khi bàn phím mở. Banner ở đáy danh sách bạn cũng là "chất" của các IM thời đó |
| Bảng tin tâm trạng | Native | Phase 2 | Tối đa 1 native / 8–10 item |
| Sảnh và danh sách phòng chat | Native/banner | Phase 4 | |
| Thoát mini-game, rời phòng chat | Interstitial | Phase 4–5 | Cap 1 lần / 10–15 phút; không bao giờ hiện khi mở app từ push |
| Mở khóa phông chat/emoticon premium 24h | Rewarded | Phase 2 | Cầu nối sang IAP |
| Cửa sổ chat 1:1 | — | **Không bao giờ** | |
| App open ad | — | Không khuyến nghị | User mở app để trả lời tin; chen quảng cáo vào là churn |
| Desktop/Web | — | — | Không có mediation chuẩn như AdMob cho desktop; dùng làm kênh retention và bán gói Plus |

### 7.3 IAP: phần team còn mỏng, nên đi sâu

**Catalog đề xuất:**

| SKU | Loại | Giá đề xuất | Ghi chú |
|---|---|---|---|
| Gói emoticon theo chủ đề (Tết, bóng đá, công sở, mascot…) | Non-consumable | ₫25k–49k | |
| Gói phông chat premium (5–10 phông) | Non-consumable | ₫29k–59k | **Bên kia cũng thấy** phông, nên mỗi lần dùng là một lần quảng cáo miễn phí ("phông này ở đâu?") |
| Skin retro / bộ âm thanh thông báo | Non-consumable | ₫29k–49k | |
| **Tặng quà:** mua gói tặng bạn ngay trong chat | Gift | Như giá gói | Mô hình sticker + quà tặng của LINE, nơi sticker là nguồn doanh thu lớn |
| **Nick đẹp** (≤ 4 ký tự, không trùng nick gốc đã claim) | Mua một lần | ₫199k–1,99 triệu theo độ ngắn | Giá niêm yết, **không đấu giá** (tránh rủi ro chính sách) |
| **Gói Plus** | Subscription tự gia hạn | ₫39k/tháng · ₫349k/năm (trial 7 ngày cho gói năm) | Không ads, lịch sử cloud không giới hạn, file 2 GB, video HD, toàn bộ pack cơ bản, khung avatar động, **sao lưu archive cũ lên cloud** |

**Thời điểm hiện paywall (lúc người dùng đang có cảm xúc):**
- **Ngay sau khi import archive:** "Sao lưu 10 năm chat lên cloud để không bao giờ mất nữa". Đây là upsell Plus có cảm xúc mạnh nhất của sản phẩm.
- **Xem thử phông chat** ngay trong hội thoại hiện tại (cả hai bên cùng thấy), hết lượt thử thì mua hoặc xem rewarded.
- **Tab "Cửa hàng"** trong picker emoticon.
- **Gửi file > 100 MB** hoặc gọi video HD.

**Hybrid IAA + IAP:**
- Người mua Plus thường là nhóm dùng nhiều nhất, nên tắt ads cho họ là mất nhiều impression.
- Đặt giá Plus ≥ doanh thu ads kỳ vọng của nhóm heavy user nhân với biên an toàn. MO đo ARPU theo cohort payer / non-payer.
- Rewarded "dùng thử 24h" là bước đệm tự nhiên từ IAA sang IAP. Đo tỉ lệ chuyển từ rewarded sang mua.
- Test 2–3 mức giá bằng price experiments của Play Console trước khi chốt.

### 7.4 Unit economics và điểm hòa vốn (giả định, MO thay số thật)

**Chi phí vận hành sau launch, khoảng $17–21k/tháng (≈ ₫440–550 triệu):**

| Khoản | Mỗi tháng |
|---|---|
| Team khoảng 9 người | ≈ $11,5k |
| Hạ tầng | $3–6k |
| OTP | $1–2k |
| 2 moderator | ≈ $1,2k |

**Điểm hòa vốn** (giả định IAP bằng 25% doanh thu IAA; chi phí lấy giữa khoảng ≈ $19k/tháng):

| ARPDAU IAA | Doanh thu / DAU / tháng (gồm IAP) | DAU để hòa vốn |
|---|---|---|
| $0,002 | $0,075 | khoảng 250k |
| $0,004 | $0,15 | khoảng 127k |
| $0,006 | $0,225 | khoảng 85k |

Bảng này **chưa tính** khoản đầu tư ₫4,2–5,4 tỷ để làm sản phẩm. Muốn thu hồi khoản đó thì DAU phải duy trì trên ngưỡng hòa vốn đủ lâu. Vì vậy Phase 0 phải đo được quy mô nhu cầu thật.

---

## 8. Team và ngân sách

### 8.1 Đội hình theo phase (đơn vị FTE)

| Vai trò | Nguồn | P0 | P1 | P2 | P3 | P4 |
|---|---|---|---|---|---|---|
| PO | Có sẵn | 1 | 1 | 1 | 1 | 1 |
| UI/UX | Có sẵn | 1 | 1 | 1 | 1 | 0,5 |
| Illustrator/animator (emoticon, phông, mascot) | Graphic team + freelance | 0,5 | 1 | 1 | 0,5 | 0,5 |
| Sound designer | Freelance | — | trọn gói | trọn gói | — | — |
| Android | Có sẵn | — | 2 | 2 | 2 | 1 |
| iOS | Có sẵn | — | 2 | 2 | 2 | 1 |
| Web/Desktop (TS, React, Tauri) | Có sẵn hoặc tuyển | 1 | 2 | 2 | 1 | 1 |
| Backend realtime (TS) | **Tuyển mới** | 0,5 (tech lead làm POC) | 2 | 2 | 2 | 2 |
| DevOps/SRE | **Tuyển mới / hợp đồng** | — | 1 | 1 | 1 | 1 |
| QA | Có sẵn | — | 1 | 1 | 1,5 | 1 |
| Trust & Safety / moderator | **Tuyển mới** | — | — | — | 0,5 | 2 |
| UA + MO | Có sẵn | 0,5 | — | 0,5 | 1 | 0,5 |
| Pháp lý | Thuê ngoài | trọn gói | — | — | trọn gói | trọn gói |

### 8.2 Ngân sách (ước tính, HR thay bằng số thật)

**Giả định:** chi phí bình quân ₫30–35 triệu/người-tháng (gồm lương, bảo hiểm, overhead).

| Khoản | Tới public launch (P0–P3) | Tới 100% (P0–P4) |
|---|---|---|
| Nhân sự | khoảng 90 người-tháng → ₫2,7–3,2 tỷ | khoảng 125 người-tháng → ₫3,75–4,4 tỷ |
| Asset (emoticon, phông, âm thanh, mascot, skin) | ₫150–350 triệu | ₫200–400 triệu |
| Pháp lý (nhãn hiệu, ToS/Privacy, tư vấn tuân thủ, hồ sơ dữ liệu cá nhân) | ₫80–200 triệu | ₫100–250 triệu |
| Hạ tầng (beta → launch) | ₫80–150 triệu | ₫120–250 triệu |
| Pentest, chứng thư ký code, tài khoản developer | ₫70–180 triệu | ₫70–180 triệu |
| Test UA ở Phase 0 | ₫50–75 triệu | ₫50–75 triệu |
| **Tổng (chưa tính marketing launch)** | **≈ ₫3,2–4,2 tỷ** | **≈ ₫4,2–5,4 tỷ** |

**Chi phí cơ hội lớn nhất không nằm trong bảng:** 4 dev mobile rời dây chuyền app D0/D7 khoảng 8 tháng. Cách giảm:
- Phase 0 không đụng tới team mobile.
- Mobile chỉ vào sau khi qua gate.
- Sau launch giảm còn 1 Android + 1 iOS.

---

## 9. KPI và các cổng quyết định

**North Star:** số **cặp bạn có tương tác trong tuần** (chat, BUZZ hoặc gọi). Chỉ số này đo đúng thứ app chat cần: network đang sống.

### Gate Phase 0 → 1 (cuối 12/2026)

Ngưỡng đề xuất, CEO chỉnh:

| Chỉ số | Ngưỡng |
|---|---|
| Lượt giữ nick trong 4 tuần | ≥ 30.000, trong đó ≥ 50% từ organic hoặc referral |
| Tỉ lệ xác minh được nick Yahoo cũ | ≥ 35% |
| Người mới / người đăng ký (qua link mời) | ≥ 0,4 |
| CPL quảng cáo test (Meta/TikTok) | ≤ $0,25 |

- Đạt ≥ 3/4 chỉ tiêu: **build**.
- Đạt ≤ 1/4: **dừng**. Thiệt hại khoảng 4 tuần và khoảng ₫200–300 triệu.
- Ở giữa: chỉnh định vị, chạy lại 2 tuần.

### Gate closed beta → public launch

| Chỉ số | Ngưỡng |
|---|---|
| Activation (≥ 3 bạn được chấp nhận trong 72h) | ≥ 50% user mới |
| D7 / D30 toàn bộ | ≥ 30% / ≥ 15% |
| D30 của user đã activation | ≥ 35% |
| Tin nhắn / DAU | ≥ 20 |
| Phiên / DAU | ≥ 3 |
| Crash-free sessions | ≥ 99,5% |
| Độ trễ giao tin | p99 < 500 ms |
| Lỗi lộ người đang ẩn nick | **0**, không có ngoại lệ |

### Gate mở phòng chat (Phase 4)

- Quy trình xử lý report có SLA và đáp ứng thời hạn gỡ nội dung theo luật.
- Có moderator trực giờ cao điểm.
- Bộ lọc teencode chạy ổn.
- 100% người vào phòng đã xác thực số điện thoại và đủ 18+.
- Đã diễn tập tình huống khẩn cấp (bot tràn phòng, nội dung xâm hại trẻ em).

---

## 10. Rủi ro và cách giảm

| # | Rủi ro | Khả năng | Tác động | Giảm thiểu |
|---|---|---|---|---|
| 1 | **Cold start:** vào app không có bạn nên churn | Cao | Rất cao | Claim nick trước launch; gợi ý bạn từ archive; mời qua email; launch theo cụm; UA tối ưu theo activation |
| 2 | Hoài niệm chỉ là cơn sóng 2–4 tuần | Cao | Cao | Các lý do ở lại (§4.3); đo D30 của user đã activation; giữ ngân sách cho tính năng retention |
| 3 | IP / thương hiệu Yahoo | Trung bình (nếu làm đúng) | Rất cao | Asset gốc có hồ sơ nguồn gốc; không có "Yahoo" trên store; luật sư review; account developer riêng |
| 4 | Pháp lý VN (§6) | Trung bình | Rất cao (bị chặn) | Luật sư từ Phase 0; xác thực SĐT; hạ tầng tại VN; đầu mối phối hợp với cơ quan chức năng; quy trình gỡ nội dung |
| 5 | An toàn nội dung (phòng chat, webcam, trẻ vị thành niên) | Cao nếu mở sớm | Rất cao | Phòng chat chỉ 18+ và chỉ mở sau gate T&S; video chỉ giữa bạn bè; AI + người kiểm duyệt |
| 6 | Spam/bot (thứ từng giết phòng chat YM) | Cao | Cao | OTP SĐT, rate limit, giới hạn tài khoản mới, chấm điểm hành vi |
| 7 | Thiếu năng lực backend/SRE | Cao | Cao | Tuyển từ Phase 0; dùng OSS đã kiểm chứng; load test trước launch; phương án B là ejabberd |
| 8 | Chi phí media/OTP vượt kế hoạch | Trung bình | Trung bình | Alarm chi phí; P2P cho gọi 1:1; OTP qua kênh rẻ hơn; giới hạn video cho gói Free |
| 9 | Chiếm tài khoản nick gốc | Trung bình | Cao (uy tín) | 2FA, cảnh báo đăng nhập lạ, khóa đổi SĐT 7 ngày, quy trình khôi phục |
| 10 | Yahoo không duyệt OAuth | Trung bình | Thấp | Đã có phương án OTP qua email |
| 11 | Chi phí cơ hội của team mobile | Chắc chắn | Trung bình | Mobile chỉ vào sau gate; sau launch còn 1+1 |
| 12 | Store policy (UGC, ads gây khó chịu) | Trung bình | Cao | Report/block/kiểm duyệt có từ MVP; không ads trong khung chat; không app-open ad |

---

## 11. Các quyết định CEO cần chốt

| # | Quyết định | Đề xuất |
|---|---|---|
| 1 | Làm hay không làm Phase 0 (khoảng ₫200–300 triệu, 4–5 tuần) | **Làm.** Rẻ, nhanh, trả lời được câu hỏi lớn nhất: có đủ người muốn quay lại không |
| 2 | Vận hành dưới pháp nhân nào, account developer nào | UmaxSoft vận hành trên **account developer riêng, sạch**; tách pháp nhân nếu định gọi vốn |
| 3 | Tên và brand | Chốt trong 2 tuần, sau khi tra cứu nhãn hiệu (§3.6) |
| 4 | Nền tảng cho MVP | Android + iOS + Web + Windows desktop (beta); macOS ở Phase 2 |
| 5 | Khi nào mở phòng chat | Phase 4, sau gate T&S; năm đầu không có phòng do user tự tạo |
| 6 | Mã hóa đầu cuối (E2EE) | Không có trong MVP; xem lại sau khi có ý kiến luật sư |
| 7 | Mô hình tiền | IAA nhẹ (banner, native, rewarded) + IAP cosmetic + gói Plus |
| 8 | Chính sách nick | Trước launch chỉ nick đã xác minh mới được giữ chỗ; chủ nick gốc được đòi lại trong 12 tháng đầu |
| 9 | Nhà cung cấp cloud VN | Chọn sau spike so sánh ở Phase 0 |
| 10 | Mốc public launch | 17/07/2027 |

---

## 12. Việc cần làm trong 2 tuần tới

- [ ] **CEO:** quyết làm Phase 0, duyệt ngân sách, giao PO phụ trách.
- [ ] **PO + Graphic:** 3–5 tên ứng viên → tra cứu nhãn hiệu → giữ domain và handle mạng xã hội.
- [ ] **Dev web:** đăng ký app với Yahoo Developer (OIDC); làm song song luồng OTP email.
- [ ] **Dev web:** landing "Giữ nick" trên repo này (claim nick, referral, dashboard).
- [ ] **UI/UX:** design system retro v0 + 10 màn hình chính; brief emoticon và âm thanh theo quy trình clean-room.
- [ ] **Tech lead:** spike presence + BUZZ realtime, Tauri đa cửa sổ, parser `.dat` (xin vài file archive thật từ người trong công ty).
- [ ] **BOD:** hẹn luật sư về NĐ 147/2024, Luật Viễn thông 2023 / NĐ 163/2024, Luật BVDLCN, chính sách nick, ToS.
- [ ] **HR:** đăng tuyển 2 backend realtime + 1 DevOps.
- [ ] **UA + Graphic:** 10–20 video TikTok/Reels hoài niệm, chạy test CPL nhỏ.

---

## Phụ lục A. Sự thật lịch sử về Yahoo! Messenger

*(Đang cập nhật từ nghiên cứu.)*

## Phụ lục B. Nguồn tham khảo

*(Đang cập nhật.)*
