# Project Buzz — Kế hoạch hồi sinh trải nghiệm Yahoo! Messenger

> Tài liệu nội bộ · v0.2 · 29/11/2026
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
   - (b) **Mở lại lịch sử chat những năm 2000–2010** từ file archive trên ổ cứng cũ.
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
   | 2 | 04–06/2027 | Chat đầy đủ như YM 9/10, cộng import archive |
   | 3 | 06–07/2027 | Gọi thoại, video, webcam → **public launch 17/07/2027, tròn 9 năm ngày YM đóng cửa** |
   | 4 | 08–10/2027 | Phòng chat, voice room, bảng tin tâm trạng. Chỉ mở khi đã có giấy phép mạng xã hội và hệ thống kiểm duyệt đã sẵn sàng |

5. **Stack:**
   - Backend TypeScript tự viết (WebSocket + Protobuf, PostgreSQL, Redis), LiveKit cho voice/video.
   - Web chính là repo ClaudeStack này (Next.js). Desktop dùng Tauri. Mobile native Kotlin/Swift, đúng skill team.
   - Toàn bộ hạ tầng đặt tại VN.
6. **Team khoảng 11–13 người.**
   - Phải **tuyển mới 2 backend realtime + 1 DevOps**, vì UmaxSoft chưa có năng lực này. Thêm 1–2 người kiểm duyệt khi mở phòng chat.
   - Chi phí ước tính: tới public launch khoảng **₫3,1–4,2 tỷ**, tới 100% khoảng **₫4,5–5,8 tỷ**, chưa tính marketing launch (§8).
7. **Pháp lý VN định hình cả lộ trình (§6):**
   - Chat và gọi là dịch vụ OTT: phải thông báo với Cục Viễn thông trước khi chạy, và xác thực từng user bằng số điện thoại (NĐ 163/2024).
   - Phòng chat công khai (và có thể cả bảng tin) là mạng xã hội: cần giấy phép khi vượt 1.000 người dùng thường xuyên/tháng (NĐ 147/2024). Từ 01/07/2027, tài khoản mạng xã hội phải xác thực bằng định danh điện tử.
   - Dữ liệu lưu tại VN, log giữ ≥ 12 tháng (Luật An ninh mạng 2025). Luật BVDLCN 2025 phạt tới 5% doanh thu.
   - Vì vậy **bản launch chỉ có chat và gọi**. Tính năng mạng xã hội để Phase 4, khi đã có giấy phép.
   - Telegram bị chặn 05/2025 với lý do "không hợp tác". Đây là tiền lệ phải nhìn thẳng.
8. **Hòa vốn vận hành sau launch ở khoảng 85k–250k DAU**, tùy ARPDAU (giả định ở §7.4). MO điền số thật để chốt.

---

## 1. Bối cảnh và cơ hội

- YM đóng cửa ngày **17/07/2018** (thông báo từ 08/06/2018). Ở VN, YM từng gần như độc quyền:
  - Năm 2007, hơn 80% người dùng IM ở VN dùng Yahoo (comScore).
  - Năm 2009, khoảng 17 triệu trong 23,2 triệu người dùng Internet VN dùng YM.
  - YM là "hạ tầng giao tiếp" của cả một thế hệ: chat bạn bè, chat công việc, shop online gắn nick hỗ trợ trực tuyến, phòng chat theo vùng. Chi tiết ở Phụ lục A.
- **Tín hiệu năm 2026: nhu cầu có thật, và đã có người đi trước ở mức "đồ chơi".**
  - 04/2026: một lập trình viên VN tung bản "Yahoo Chat Comeback" chạy trên trình duyệt, được báo chí đưa tin.
  - Một công cụ mã nguồn mở đọc archive YM chạy trên web (ymarchive.chat) vẫn được cập nhật tới 11/2026.
  - Lợi thế của mình: sản phẩm thật (mobile + desktop), có nick gốc, có import archive, đúng pháp lý, không dùng thương hiệu Yahoo. Nhưng **tốc độ quan trọng**, nên Phase 0 (giữ nick) phải chạy ngay.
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

**Bản tham chiếu là YM 8.x–10 (2006–2009)**, đúng giai đoạn YM gần như độc quyền ở VN. Lấy thêm vài thứ hay của bản 11 (đăng nhập nhiều thiết bị, lưu lịch sử trên server, tab hội thoại) và của app 2015 (thu hồi tin, like, album ảnh). Timeline đầy đủ ở Phụ lục A.

### 3.2 "Con người trước, hội thoại sau"

- Zalo/Messenger mở ra là **danh sách hội thoại**. YM mở ra là **danh sách bạn bè kèm trạng thái**: ai đang online, ai đang ẩn (mà mình không biết), ai đổi tâm trạng.
- Đó là lý do người ta mở YM ngay cả khi không định chat với ai.
- Mobile: tab mặc định là **Bạn bè** (buddy list), sau đó là Tin nhắn và Tôi. Tab Tâm trạng (feed) và Phòng chat thêm vào ở Phase 4.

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
| **Bảng tin tâm trạng** (Phase 4, chờ giấy phép mạng xã hội) | Thay cho status Facebook, nhỏ và thân hơn |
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
| **1. MVP "chat như 2008"** | 04/01 – 09/04/2027 | Chat 1:1 đủ "cảm giác YM" | Android, iOS, Web, Windows (beta). **Nộp thông báo dịch vụ OTT (Mẫu 27) trước closed beta** | Closed beta với người đã claim nick |
| **2. Chat đầy đủ** | 12/04 – 18/06/2027 | Ngang YM 9/10 về chat | Conference/nhóm, file, phông chat, sticker có tiếng, import archive, gợi ý bạn cũ, macOS, IAA/IAP v1. **Nộp hồ sơ giấy phép mạng xã hội** | Open beta |
| **3. Voice/Video** | 21/06 – 17/07/2027 | Gọi thoại, video, webcam kiểu YM | VoIP 1:1, video, "mời xem webcam", voice trong nhóm; pentest; hardening | **Public launch 17/07/2027** |
| **4. Phòng chat + bảng tin** | 20/07 – 31/10/2027 | Tính năng mạng xã hội, an toàn và đúng luật | Danh mục phòng, voice room, bảng tin tâm trạng, kiểm duyệt AI + người, 18+, adapter VNeID | **Có giấy phép MXH + qua gate T&S** rồi mới mở |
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
- **Pháp lý:** phân loại dịch vụ (OTT hay mạng xã hội), hồ sơ thông báo Mẫu 27, lộ trình xin giấy phép mạng xã hội, yêu cầu VNeID / Luật Định danh, Luật BVDLCN (hồ sơ đánh giá tác động), chính sách nick, ToS và Privacy (§6).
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

> Tóm tắt định hướng từ nguồn công khai (tháng 11/2026), **không phải ý kiến pháp lý**. Các điểm ⚠︎ chưa đối chiếu được với văn bản gốc. Phase 0 bắt buộc có luật sư xác nhận. Nguồn ở Phụ lục B.

### 6.1 Phân loại dịch vụ quyết định nghĩa vụ

**Chat 1:1, nhóm, gọi thoại/video** là "dịch vụ viễn thông cơ bản trên Internet" (OTT).
- Căn cứ: Luật Viễn thông 24/2023/QH15 (Đ.3 k.8, Đ.41) và NĐ 163/2024/NĐ-CP.
- **Không cần giấy phép.** Phải **thông báo với Cục Viễn thông trước khi cung cấp dịch vụ** (Mẫu 27).
- Phải đăng ký, lưu và quản lý thông tin người dùng; **xác thực từng người dùng trước khi cung cấp dịch vụ**, bằng số điện thoại nếu số điện thoại là định danh (Đ.26 NĐ 163).

**Phòng chat công khai** (và có thể cả **bảng tin tâm trạng**) là "mạng xã hội".
- Căn cứ: NĐ 147/2024/NĐ-CP (hiệu lực 25/12/2024). Định nghĩa mạng xã hội ở Đ.3 k.10; nhóm, trang, kênh cộng đồng ở Đ.36.
- **Cần giấy phép thiết lập mạng xã hội** khi đạt ≥ 10.000 lượt truy cập/tháng (trung bình 6 tháng) **hoặc ≥ 1.000 người dùng thường xuyên/tháng**. Dưới ngưỡng thì chỉ cần thông báo. Ngưỡng này thấp, nên coi như chắc chắn phải xin giấy phép.
- **Tài khoản phải xác thực bằng số điện thoại VN** (hoặc số định danh cá nhân nếu không có số VN). Chỉ tài khoản đã xác thực mới được đăng, bình luận, livestream, chia sẻ (Đ.23 k.3 điểm e).
- Phải đặt server tại VN; phải khóa tài khoản/nhóm vi phạm nhiều lần.

**Dữ liệu cá nhân** (mọi tính năng).
- Căn cứ: Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15 + NĐ 356/2025/NĐ-CP, cùng hiệu lực 01/01/2026, thay NĐ 13/2023. Xử phạt theo NĐ 330/2026/NĐ-CP.
- Sự đồng ý phải rõ ràng và kiểm chứng được; không dùng ô tick sẵn.
- Phải lập hồ sơ đánh giá tác động xử lý dữ liệu, và hồ sơ chuyển dữ liệu ra nước ngoài nếu có.
- **Không được yêu cầu ảnh CCCD** để xác thực tài khoản.
- Phạt tới **5% doanh thu năm trước** (vi phạm chuyển dữ liệu xuyên biên giới), 3 tỷ đồng (các vi phạm khác).

**Lưu trữ tại VN** (mọi tính năng).
- Căn cứ: Luật An ninh mạng 116/2025/QH15 (hiệu lực 01/07/2026, Đ.25 k.3) + NĐ 333/2026/NĐ-CP.
- Doanh nghiệp trong nước **lưu dữ liệu người dùng VN tại VN**.
- **Log hệ thống giữ ≥ 12 tháng.**

**Email/SMS mời bạn cũ** (chống tin rác).
- Căn cứ: NĐ 91/2020/NĐ-CP. Có dự thảo thay thế (09/2026) mở rộng sang cả app nhắn tin.
- Cách làm thận trọng: **coi email mời như tin quảng cáo**. Chỉ gửi 1 lần, có link từ chối nhận, không nhắc lại, đối chiếu danh sách không nhận quảng cáo. Thiết kế ở ARCHITECTURE §7 đã theo hướng này.

### 6.2 Các mốc mới phải theo dõi sát

| Mốc | Nội dung |
|---|---|
| **NĐ 320/2026/NĐ-CP** (hiệu lực 28/09/2026) | Một số loại tài khoản, trong đó có mạng xã hội, phải liên kết VNeID trước **31/12/2026**. ⚠︎ Các nguồn mô tả phạm vi khác nhau |
| **Luật Định danh và xác thực điện tử** (thông qua 20/11/2026, hiệu lực **01/07/2027**, đúng 2 tuần trước mốc launch) | Tài khoản mạng xã hội phải xác thực với định danh điện tử quốc gia. ⚠︎ Chưa có số hiệu luật |
| Dự thảo sửa NĐ 147 (lấy ý kiến 07/2026) | Chưa ban hành |

Kết luận: luồng xác thực phải có **adapter cho VNeID / xác thực điện tử** ngay từ thiết kế, dù MVP chỉ dùng OTP số điện thoại.

### 6.3 Ảnh hưởng tới lộ trình (đã đưa vào §5)

1. **Bản launch 17/07/2027 chưa có tính năng mạng xã hội.** Phase 1–3 chỉ có chat và gọi (OTT). Nộp **thông báo Mẫu 27 trước closed beta** (tháng 03/2027).
2. **Bảng tin tâm trạng chuyển xuống Phase 4**, đi cùng phòng chat. Chỉ kéo lên sớm nếu luật sư xác nhận bản "chỉ bạn bè thấy" không bị coi là mạng xã hội.
3. **Nộp hồ sơ giấy phép mạng xã hội từ Phase 2**, để có giấy phép trước khi mở phòng chat. Thời gian xử lý: luật sư ước tính.
4. **Xác thực:** OTP số điện thoại từ MVP; adapter VNeID xong trước Phase 4.
5. **Vận hành:** hạ tầng đặt tại VN, log ≥ 12 tháng, có đầu mối phối hợp với cơ quan chức năng, có quy trình gỡ nội dung có SLA.

### 6.4 Tiền lệ Telegram (2025)

- **Sự việc:** ngày 21/05/2025, Cục Viễn thông (Bộ KH&CN), theo đề nghị của Bộ Công an, ra công văn 2312/CVT-CS yêu cầu nhà mạng chặn Telegram và báo cáo trước 02/06.
- **Lý do được nêu:** 68% trong khoảng 9.600 kênh/nhóm Telegram tại VN vi phạm pháp luật, và Telegram không hợp tác.
- **Thực tế:** OONI ghi nhận bị chặn từ 25/05/2025 trên Viettel và VNPT (một phần trên FPT); có dấu hiệu được gỡ từ 10/07/2025 ⚠︎.
- **Bài học cho mình:**
  1. Nhóm và kênh công khai là thứ bị soi.
  2. "Không hợp tác" là lý do để chặn, nên phải có quy trình tiếp nhận yêu cầu hợp pháp và kiểm duyệt chủ động.
  3. **Không định vị** là "Telegram thay thế" hay "chat ẩn danh".

### 6.5 Chính sách store

- **Google Play:**
  - Các chính sách Impersonation, Intellectual Property, Metadata: không có chữ "Yahoo" trong tên, icon, mô tả; không ngụ ý là sản phẩm chính thức.
  - **Chính sách UGC:** Điều khoản sử dụng phải định nghĩa nội dung bị cấm; report và block **cả nội dung lẫn người dùng**, là hai chức năng riêng, ghi nhãn rõ; kiểm duyệt liên tục; gỡ nhanh nội dung vi phạm.
- **App Store:**
  - 1.2: lọc nội dung, report có phản hồi kịp thời, block, thông tin liên hệ công khai. App chat ẩn danh có thể bị gỡ.
  - 5.2.1: sở hữu trí tuệ.
- Tất cả đã nằm trong phạm vi MVP (FEATURES L3, O1, O2).

### 6.6 Dùng được gì từ phía Yahoo

- **"Sign in with Yahoo" (OIDC):**
  - Scope `openid`, `profile`, `email` không cần Yahoo duyệt riêng; id_token/userinfo trả về `email` + `email_verified`. Firebase, Auth0, Appwrite vẫn hỗ trợ đăng nhập Yahoo.
  - ⚠︎ Chưa mở được trang developer của Yahoo để kiểm tra trạng thái năm 2026. Việc này nằm trong spike Phase 0.
  - Scope mail và danh bạ bị hạn chế, **không dựa vào**.
- **Xuất danh bạ Yahoo Mail ra CSV:** vẫn có (Contacts → More → Export). Import CSV để tìm bạn cũ. ⚠︎ Chưa rõ file xuất hiện nay còn cột Messenger ID không.
- **Rủi ro ID tái cấp:** năm 2013, Yahoo giải phóng các ID không dùng ≥ 12 tháng. Vì vậy người đang giữ email chưa chắc là chủ nick ngày xưa. Chính sách hiện nay: hộp thư không dùng ≥ 12 tháng bị xóa nội dung; username đã xóa vĩnh viễn không cấp lại cho ai.
- **Lịch sử chat năm 2018:** khi đóng cửa, Yahoo cho tải lịch sử chat qua email trong khoảng 6 tháng (⚠︎ định dạng). Một số người còn giữ file này, nên importer có thể hỗ trợ ở Phase 5.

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
| Bảng tin tâm trạng | Native | Phase 4 | Tối đa 1 native / 8–10 item |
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

Bảng này **chưa tính** khoản đầu tư ₫4,5–5,8 tỷ để làm sản phẩm. Muốn thu hồi khoản đó thì DAU phải duy trì trên ngưỡng hòa vốn đủ lâu. Vì vậy Phase 0 phải đo được quy mô nhu cầu thật.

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
| Nhân sự | khoảng 90 người-tháng → ₫2,7–3,2 tỷ | khoảng 130 người-tháng → ₫3,9–4,6 tỷ |
| Asset (emoticon, phông, âm thanh, mascot, skin) | ₫150–350 triệu | ₫200–400 triệu |
| Pháp lý (nhãn hiệu, ToS/Privacy, thông báo OTT, hồ sơ dữ liệu cá nhân; cột phải có thêm hồ sơ giấy phép MXH) | ₫80–200 triệu | ₫150–300 triệu |
| Hạ tầng (beta → launch) | ₫80–150 triệu | ₫120–250 triệu |
| Pentest, chứng thư ký code, tài khoản developer | ₫70–180 triệu | ₫70–180 triệu |
| Test UA ở Phase 0 | ₫50–75 triệu | ₫50–75 triệu |
| **Tổng (chưa tính marketing launch)** | **≈ ₫3,1–4,2 tỷ** | **≈ ₫4,5–5,8 tỷ** |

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

### Gate mở phòng chat và bảng tin (Phase 4)

- **Đã có giấy phép thiết lập mạng xã hội.** Luồng xác thực đáp ứng Luật Định danh và xác thực điện tử (hiệu lực 01/07/2027).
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
| 4 | Pháp lý VN (§6): thiếu thông báo OTT, mở phòng chat khi chưa có giấy phép MXH, sai luật dữ liệu cá nhân | Trung bình | Rất cao (bị chặn; phạt tới 5% doanh thu) | Luật sư từ Phase 0; thông báo Mẫu 27 trước beta; tính năng MXH chỉ mở khi có giấy phép; xác thực SĐT + adapter VNeID; hạ tầng tại VN; đầu mối phối hợp với cơ quan chức năng; quy trình gỡ nội dung có SLA |
| 5 | An toàn nội dung (phòng chat, webcam, trẻ vị thành niên) | Cao nếu mở sớm | Rất cao | Phòng chat chỉ 18+ và chỉ mở sau gate T&S; video chỉ giữa bạn bè; AI + người kiểm duyệt |
| 6 | Spam/bot (thứ từng giết phòng chat YM) | Cao | Cao | OTP SĐT, rate limit, giới hạn tài khoản mới, chấm điểm hành vi |
| 7 | Thiếu năng lực backend/SRE | Cao | Cao | Tuyển từ Phase 0; dùng OSS đã kiểm chứng; load test trước launch; phương án B là ejabberd |
| 8 | Chi phí media/OTP vượt kế hoạch | Trung bình | Trung bình | Alarm chi phí; P2P cho gọi 1:1; OTP qua kênh rẻ hơn; giới hạn video cho gói Free |
| 9 | Chiếm tài khoản nick gốc | Trung bình | Cao (uy tín) | 2FA, cảnh báo đăng nhập lạ, khóa đổi SĐT 7 ngày, quy trình khôi phục |
| 10 | Yahoo không duyệt OAuth | Trung bình | Thấp | Đã có phương án OTP qua email |
| 11 | Chi phí cơ hội của team mobile | Chắc chắn | Trung bình | Mobile chỉ vào sau gate; sau launch còn 1+1 |
| 12 | Store policy (UGC, ads gây khó chịu) | Trung bình | Cao | Report/block/kiểm duyệt có từ MVP; không ads trong khung chat; không app-open ad |
| 13 | Bản sao hoài niệm khác ra trước, hoặc bị nhầm với các dự án dùng tên Yahoo (đã có "Yahoo Chat Comeback" 04/2026) | Trung bình | Trung bình | Chạy Phase 0 (giữ nick) ngay; brand riêng rõ ràng; khác biệt bằng nick gốc, import archive, app mobile + desktop đầy đủ |

---

## 11. Các quyết định CEO cần chốt

| # | Quyết định | Đề xuất |
|---|---|---|
| 1 | Làm hay không làm Phase 0 (khoảng ₫200–300 triệu, 4–5 tuần) | **Làm.** Rẻ, nhanh, trả lời được câu hỏi lớn nhất: có đủ người muốn quay lại không |
| 2 | Vận hành dưới pháp nhân nào, account developer nào | UmaxSoft vận hành trên **account developer riêng, sạch**; tách pháp nhân nếu định gọi vốn |
| 3 | Tên và brand | Chốt trong 2 tuần, sau khi tra cứu nhãn hiệu (§3.6) |
| 4 | Nền tảng cho MVP | Android + iOS + Web + Windows desktop (beta); macOS ở Phase 2 |
| 5 | Khi nào mở phòng chat và bảng tin tâm trạng | Phase 4, sau khi có giấy phép MXH và qua gate T&S; năm đầu không có phòng do user tự tạo |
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
- [ ] **BOD:** hẹn luật sư. Nội dung: phân loại dịch vụ (OTT hay MXH), hồ sơ thông báo Mẫu 27, lộ trình giấy phép MXH, VNeID / Luật Định danh và xác thực điện tử, Luật BVDLCN, chính sách nick, ToS, chữ "BUZZ".
- [ ] **PO:** tìm hiểu các dự án cộng đồng ("Yahoo Chat Comeback", ymarchive.chat). Họ làm được gì, cộng đồng phản ứng ra sao; tác giả có thể là ứng viên tuyển dụng hoặc đối tác.
- [ ] **HR:** đăng tuyển 2 backend realtime + 1 DevOps.
- [ ] **UA + Graphic:** 10–20 video TikTok/Reels hoài niệm, chạy test CPL nhỏ.

---

## Phụ lục A. Sự thật lịch sử về Yahoo! Messenger

> Tổng hợp ngày 29/11/2026 từ kết quả tìm kiếm. Mốc nào các nguồn mâu thuẫn thì có ghi chú.

### A.1 Các mốc chính

| Thời gian | Mốc |
|---|---|
| 1997–1999 | Yahoo! Chat (01/1997); Yahoo! Pager (03/1998), đổi tên thành Yahoo! Messenger năm 1999 ⚠︎ (có nguồn ghi 2000); gọi thoại máy-máy từ 1999 |
| 06/2001 | Webcam |
| 10–11/2001 | Bản 5.0: IMVironments, gửi file |
| 08/2002 | Bản 5.5: webcam 320×240, chat tới mobile, emoticon mới (35 trong menu + 25 ẩn) |
| 05/2004 | Bản 6.0: Avatars, Audibles, stealth theo từng người và nhóm, radio LAUNCHcast, game từ cửa sổ chat |
| 06/2005 | Đóng phòng chat do user tạo; từ 10/2005 phòng chat chỉ cho 18+ |
| 08/2005 | Bản 7.0 "with Voice": gọi thoại hai chiều, voicemail, trình chiếu ảnh, tích hợp Yahoo! 360° |
| 2006 | Bản 7.5: gọi ra/vào số điện thoại. Bản 8.0: plug-in, tối đa 1.000 bạn, file 1 GB. Liên thông Windows Live Messenger |
| 2007 | Messenger trong Yahoo Mail (02); Messenger for the Web (05, **VN nằm trong nhóm thị trường ra mắt đầu tiên**); CAPTCHA cho phòng chat (08); bản Vista có tab (12) |
| 09/2008 | Bản 9.0: xem YouTube/ảnh ngay trong chat, skin, danh sách gọn/chi tiết |
| 11/2009 | Bản 10: video call hai chiều toàn màn hình, tab "Updates" |
| 2011 | Bản 11: liên thông Facebook chat, lưu lịch sử trên server, đăng nhập nhiều thiết bị. Bản 11.5 (11/2011): tab hội thoại |
| 14/12/2012 | Đóng toàn bộ phòng chat công khai, Pingbox, liên thông Windows Live Messenger |
| 18/04/2014 | Gỡ game |
| 12/2015 – 07/2016 | App mới (thu hồi tin, like, GIF, album ảnh, chat nhóm); bản desktop mới 07/2016 |
| 05/08/2016 | Client cổ điển ngừng hoạt động |
| 01/2017 | App mới thêm "đã xem", "đang gõ", emoji lớn |
| 08/06/2018 → **17/07/2018** | Thông báo đóng cửa, rồi ngừng hoạt động; cho tải lịch sử chat trong khoảng 6 tháng |
| 10/2018 – 04/2019 | Yahoo Together, sản phẩm kế nhiệm, rồi cũng đóng |

### A.2 Việt Nam

- **Năm 2007:** hơn 80% người dùng IM ở VN dùng Yahoo (comScore).
- **Năm 2009:** khoảng 17 triệu trong 23,2 triệu người dùng Internet VN dùng YM.
- **Năm 2010:** 95% người dùng Internet VN dùng dịch vụ của Yahoo (TechWire Asia). YM lên di động qua Viettel (09/2010).
- **Các mốc đóng cửa:** Yahoo! 360° đóng 13/07/2009; Yahoo Blog VN đóng 17/01/2013; văn phòng TP.HCM đóng quý 3/2014.
- **Văn hóa riêng:** tâm trạng; ẩn nick (kèm cả tool "soi" người đang ẩn); BUZZ; phòng chat; gắn ảnh trạng thái nick lên website (⚠︎ chưa rõ mức độ phổ biến).
- **2018:** ngày đóng cửa được VnExpress, Znews, Genk, Tuổi Trẻ đưa tin.
- **04/2026:** bản "Yahoo Chat Comeback" chạy trên trình duyệt của một lập trình viên VN được báo chí đưa tin.

### A.3 Các dự án hồi sinh client cũ (chỉ để tham khảo, không đi theo hướng này)

- **Escargot:** server hỗ trợ giao thức YMSG9/10, chỉ chạy với client YM bản 5–6. Bản 11 không chạy.
- **PhoenixIM** (GPLv2) và **NINA:** cũng chỉ chạy client bản 5–6.
- **Tài liệu giao thức:** ymsg-9.txt, libyahoo2, jYMSG, Wireshark YMSG, IM Freedom KB. Pidgin bỏ plugin Yahoo từ bản 2.12.0 (2017).
- **Kết luận:** hướng này chỉ hợp làm sở thích. Sản phẩm thương mại không thể phát hành lại client của Yahoo (§2).

## Phụ lục B. Nguồn tham khảo

> Tra cứu ngày 29/11/2026, chủ yếu qua trích đoạn kết quả tìm kiếm. Mạng của môi trường làm việc chặn Wikipedia, web.archive.org và developer.yahoo.com, nên chưa đọc trực tiếp các trang đó. Mọi điểm ⚠︎ phải kiểm lại.

**Lịch sử YM**
- [TechCrunch: YM đóng cửa 17/07/2018](https://techcrunch.com/2018/06/08/yahoo-messenger-is-shutting-down-on-july-17-redirects-users-to-group-messaging-app-squirrel/)
- [Engadget: client cổ điển ngừng 2016](https://www.engadget.com/2016/06/10/goodbye-old-yahoo-messenger)
- [BetaNews: bản 6.0](https://betanews.com/2004/04/26/yahoo-messenger-revamped-for-version-6-0/) · [BetaNews: bản 8](https://betanews.com/2006/07/28/yahoo-messenger-8-final-launches) · [TechCrunch: bản 9.0](https://techcrunch.com/2007/10/29/yahoo-messenger-for-windows-gets-a-tune-up-with-v90/) · [Softpedia: bản 11.5 có tab](https://news.softpedia.com/news/Yahoo-Messenger-11-5-Debuts-Tabbed-Conversations-Now-Available-in-Romanian-237774.shtml)
- [The Next Web: đóng phòng chat 2012](https://thenextweb.com/news/yahoo-messenger-gets-trimmed-on-dec-14-bye-bye-public-chat-rooms-pingbox-windows-live-messenger-interoperability) · [BetaNews: đóng phòng do user tạo 2005](https://betanews.com/2005/06/23/yahoo-shutters-user-chat-rooms)
- [Tài liệu giao thức YMSG9](https://sources.debian.org/data/main/liby/libyahoo2/0.7.6-1/doc/ymsg-9.txt) · [Emoticon bản 5.5](https://wink.messengergeek.com/t/yahoo-messenger-5-5-0-1214-emoticons/7032) · [Escargot](https://gitlab.com/escargot-chat/server/-/tree/master)

**Việt Nam**
- [comScore 2007, qua Fox News](https://www.foxnews.com/story/yahoo-unveils-instant-messaging-inside-web-browser) · [Campaign Asia 2009](https://www.campaignasia.com/article/yahoo-messenger-goes-mobile-in-vietnam/233566) · [TechWire Asia 2010](https://techwireasia.com/2010/10/analysing-yahoos-dominance-in-vietnam/)
- [VnExpress 2018](https://vnexpress.net/hom-nay-yahoo-messenger-chinh-thuc-ngung-hoat-dong-3779107.html) · [Báo Hà Tĩnh 2026: "Yahoo Chat Comeback"](https://baohatinh.vn/tv/yahoo-chat-bat-ngo-tai-xuat-khi-ky-uc-8x-va-9x-duoc-danh-thuc-boi-lap-trinh-vien-viet-37937.html)

**Archive và danh tính Yahoo**
- [Levendoski, Datar, Rogers (2011): pháp y archive YM](https://www.cerias.purdue.edu/assets/pdf/bibtex_archive/2011-11.pdf)
- Decoder mã nguồn mở: [yahoo-messenger-decoder](https://github.com/alexandrujuncu/yahoo-messenger-decoder) · [ymarchive.chat](https://github.com/wizardstein/ymarchive.chat) · [ym-log-decoder](https://github.com/cristi8/ym-log-decoder) · [YourDecoder](https://github.com/dino001/YourDecoder)
- [Sign in with Yahoo](https://developer.yahoo.com/sign-in-with-yahoo) · [Auth0: thay đổi API Yahoo](https://auth0.com/docs/troubleshoot/product-lifecycle/past-migrations/yahoo-api-changes) · [Xuất danh bạ Yahoo Mail](https://help.yahoo.com/kb/SLN28070.html) · [Thu hồi ID năm 2013](https://thenextweb.com/news/yahoo-starts-resetting-ids-of-inactive-accounts-lets-you-build-a-wish-list-of-up-to-five-usernames)

**Pháp lý Việt Nam**
- NĐ 147/2024: [LuatVietnam](https://luatvietnam.vn/tin-van-ban-moi/tu-25-12-2024-tai-khoan-mang-xa-hoi-da-xac-thuc-bang-so-dien-thoai-moi-duoc-dang-bai-186-99855-article.html) · [KPMG](https://kpmg.com/vn/en/insights/2025/02/understanding-vietnam-new-internet-regulations.html) · [Tilleke](https://www.tilleke.com/?p=67509)
- [NĐ 163/2024 (KPMG)](https://assets.kpmg.com/content/dam/kpmgsites/vn/pdf/Legal-Update/2024/12/new-telecoms-decree-en.pdf) · [Luật BVDLCN + NĐ 356/2025 (PwC)](https://www.pwc.com/vn/vn/publications/2026/20260128-new-rules-personal-data-protection.pdf) · [NĐ 333/2026 (EY)](https://www.ey.com/en_vn/technical/tax/tax-and-law-updates/legal-alert-decree-no-333-2026-nd-cp-providing-detailed-guidance-on-a-number-of-articles-of-the-law-on-cybersecurity)
- [NĐ 320/2026, liên kết VNeID (VnExpress)](https://vnexpress.net/tai-khoan-chung-khoan-mang-xa-hoi-livestream-ban-hang-phai-lien-ket-vneid-truoc-31-12-5130918.html) · [Luật Định danh và xác thực điện tử (VnEconomy)](https://vneconomy.vn/quoc-hoi-thong-qua-luat-dinh-danh-va-xac-thuc-dien-tu-co-hieu-luc-tu-172027.htm)
- Telegram 2025: [VnExpress](https://e.vnexpress.net/news/tech/tech-news/vietnam-orders-telecom-operators-to-block-telegram-4889832.html) · [OONI](https://explorer.ooni.org/findings/382823169800)

**Store**
- Google Play: [Impersonation](https://support.google.com/googleplay/android-developer/answer/9888374) · [Intellectual Property](https://support.google.com/googleplay/android-developer/answer/9888072) · [User Generated Content](https://support.google.com/googleplay/android-developer/answer/9876937)
- [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)

**Giá OTP**
- SMS brandname: [MISA AMIS](https://amis.misa.vn/?p=72850) · [VNBA](https://vnba.org.vn/vi/nha-mang-can--va-lo-hong--bao-mat-tin-nhan-sms-dich-vu-ngan-hang-2627.htm) · [Firebase Phone Auth (SuperTokens, bên thứ ba)](https://supertokens.com/blog/firebase-pricing)
