# Kiến trúc kỹ thuật — Project Buzz

> Tài liệu kỹ thuật đi kèm [README.md](./README.md) (kế hoạch tổng) và [FEATURES.md](./FEATURES.md) (kiểm kê tính năng).
> Đối tượng đọc: dev backend/mobile/web, DevOps, QA, PO.
> Trạng thái: **bản nháp v0.2 (29/11/2026)**, cần review sau POC ở Phase 0.

---

## 1. Nguyên tắc thiết kế

1. **Presence là sản phẩm.** Người ta mở YM để xem *ai đang online, đang "tâm trạng" gì*. Hệ presence (online / ẩn nick / ẩn với từng người / idle) phải **nhanh** (lan tới bạn bè < 1 giây), **kín** (không bao giờ lộ người đang ẩn) và **rẻ**.
2. **Một kết nối realtime cho mọi thứ tương tác.** Tin nhắn, BUZZ, typing, status, lời mời kết bạn đi qua **một WebSocket** duy nhất. REST chỉ dùng cho việc không realtime: upload, profile, cài đặt, thanh toán, admin.
3. **Một giao thức, bốn client.** Giao thức định nghĩa bằng **Protobuf**, sinh code cho TypeScript (server, web, desktop), Kotlin (Android), Swift (iOS). Không client nào tự chế format.
4. **Modular monolith trước, microservices sau.** Ban đầu chỉ tách theo đặc tính scale: *giữ kết nối*, *worker nền*, *media*. Mọi logic nghiệp vụ là module trong cùng một codebase TypeScript.
5. **Phần khó thì dùng đồ đã được kiểm chứng:** PostgreSQL, Redis/Valkey, LiveKit (voice/video), coturn, object storage chuẩn S3. Không tự viết SFU, không tự viết database.
6. **Dữ liệu người dùng lưu tại Việt Nam** (xem README §6). Toàn bộ production chạy trên cloud đặt tại VN. Log hệ thống giữ ≥ 12 tháng.
7. **Chi phí trên mỗi user phải thấp**, vì doanh thu chủ yếu là IAA ở thị trường VN. Mục tiêu hạ tầng lõi (chưa tính media và OTP) **< $0.02/DAU/tháng**.

---

## 2. Sơ đồ tổng thể

```
 ┌──────────────────────────── CLIENTS ─────────────────────────────┐
 │  Android (Kotlin/Compose)   iOS (Swift/SwiftUI)                   │
 │  Web (Next.js — repo này)   Desktop Windows/macOS (Tauri 2)       │
 └───────┬───────────────────────┬──────────────────────┬───────────┘
         │ WSS + Protobuf        │ HTTPS/REST           │ WebRTC (UDP/TCP)
         ▼                       ▼                      ▼
 ┌──────────────────┐   ┌──────────────────┐   ┌────────────────────┐
 │ App node × N      │   │ App node (role:  │   │ LiveKit SFU × N    │
 │ role: gateway     │   │ api) — REST,     │   │ + TURN (coturn/    │
 │ giữ kết nối WS,   │   │ upload presign,  │   │   LiveKit TURN)    │
 │ chạy module core  │   │ admin, IAP verify│   └────────────────────┘
 └───┬──────────┬───┘   └───┬──────────┬───┘
     │ pub/sub  │ SQL        │          │
     ▼          ▼            ▼          ▼
 ┌──────────────────┐  ┌──────────────────┐  ┌─────────────────────┐
 │ Redis / Valkey    │  │ PostgreSQL 17    │  │ Object storage (S3) │
 │ presence, routing │  │ primary + replica│  │ ảnh, file, avatar,  │
 │ rate limit, queue │  │ users, roster,   │  │ voice note, asset   │
 └──────────────────┘  │ messages, rooms  │  └─────────────────────┘
                        └──────────────────┘
 Worker × N (role: worker, BullMQ): push FCM/APNs · quét virus · thumbnail ·
 moderation (rule + AI) · email (OTP, lời mời) · export dữ liệu (luật BVDLCN)
```

**Một codebase, ba "role" khi chạy:** `gateway` (giữ WebSocket + xử lý frame), `api` (REST), `worker` (job nền). Giai đoạn đầu có thể gộp `gateway + api` trong cùng process. Scale ngang bằng cách thêm node: node nào cũng stateless, trừ các kết nối nó đang giữ.

---

## 3. Thành phần

### 3.1 Client

| Client | Công nghệ | Vì sao | Vai trò |
|---|---|---|---|
| **Web** | Next.js 15 + React 19 + Tailwind (chính repo ClaudeStack) | Đã có sẵn auth, landing, UI kit. Dùng ngay không cần cài, như Yahoo Web Messenger ngày xưa | Landing, giữ nick, web messenger, admin console |
| **Desktop** (Windows trước, macOS sau) | **Tauri 2** (vỏ Rust + WebView2/WKWebView), dùng lại UI React | Có sẵn đa cửa sổ, tray icon, thông báo, autostart, auto-update, đọc file local. Bộ cài khoảng 10 MB, Electron khoảng 100 MB | Nơi "cảm giác YM" mạnh nhất: cửa sổ buddy list dọc, cửa sổ chat rời, toast góc màn hình, **import archive .dat cũ** |
| **Android** | Kotlin + Jetpack Compose, Room, OkHttp WebSocket, FCM, Telecom/ConnectionService, LiveKit Android SDK | Đúng skill team. Stack ads mediation native đã chạy ổn | Nền tảng reach và doanh thu chính |
| **iOS** | Swift + SwiftUI, GRDB, URLSessionWebSocketTask, APNs + **PushKit + CallKit**, LiveKit Swift SDK | Đúng skill team. CallKit là bắt buộc nếu muốn gọi VoIP tử tế | |

**Đã cân nhắc nhưng không chọn:** React Native/Expo (chia sẻ được code TS nhưng team là native, ads SDK native sẵn), Flutter (desktop đa cửa sổ còn yếu, team không dùng), Kotlin Multiplatform (tốt nhưng tăng độ khó cho dev iOS; để dành khi cần chia sẻ sync engine giữa Android và iOS).

**Package TS dùng chung cho web + desktop:**
- `protocol`: code sinh từ `.proto`.
- `client-core`: quản lý kết nối, reconnect có backoff, sync engine, local store (IndexedDB trên web, SQLite qua plugin Tauri trên desktop).
- `ui-retro`: design system "retro 2008".

### 3.2 Backend (Node.js 22 LTS, TypeScript strict)

| Module | Trách nhiệm |
|---|---|
| `auth` | Better Auth (có sẵn trong repo), cộng plugin: OTP số điện thoại, OIDC "Đăng nhập bằng Yahoo" (plugin genericOAuth), 2FA TOTP; adapter xác thực VNeID (Phase 4). Access token 15 phút, refresh token theo thiết bị |
| `account` | Profile, avatar, nick (handle), **claim nick Yahoo cũ** (§6), xóa tài khoản / xuất dữ liệu |
| `roster` | Buddy list, nhóm, lời mời kết bạn (cần đồng ý), ignore list, stealth từng người, alias |
| `presence` | Trạng thái, tâm trạng, ẩn nick, idle, fan-out (§4.4) |
| `messaging` | Tin nhắn 1:1 và nhóm: seq, ack, sync, receipts, BUZZ, typing, phông chat (IMVironment), thu hồi |
| `rooms` | Danh mục phòng chat, tự tách phòng `Hà Nội:1..n`, thành viên tạm thời, broadcast, moderation |
| `calls` | Signaling gọi thoại/video/webcam qua WS, cấp token LiveKit, ghi log cuộc gọi |
| `files` | Presigned upload, quét virus (ClamAV), thumbnail, hạn lưu trữ theo gói |
| `notify` | Push FCM/APNs (kể cả VoIP push), email |
| `moderation` | Rule engine (từ khóa có chuẩn hóa teencode), report, hành động xử lý, AI triage, audit log |
| `billing` | Xác thực IAP (Google Play Developer API, App Store Server API), entitlement, chặn quảng cáo cho gói Plus |
| `admin` | API cho admin console: tra cứu user, khóa, xử lý report, thống kê |

**Data:**
- **PostgreSQL 17** là nguồn sự thật. Bảng `messages` partition theo tháng; index `(conversation_id, seq)`. Có read replica cho truy vấn lịch sử, backup PITR.
- **Redis/Valkey 8**: presence, định tuyến kết nối (user/thiết bị → node), pub/sub giữa các node, rate limit, hàng đợi job (BullMQ), thành viên phòng chat (tạm thời).
- **Object storage S3-compatible** của nhà cung cấp VN, có lifecycle rule theo gói.
- **Để sau, khi cần:** ScyllaDB/Cassandra cho `messages` khi vượt khoảng 5–10 TB hoặc 20k ghi/giây; OpenSearch/Meilisearch cho tìm user nếu `pg_trgm` không đủ.

**Media:**
- **LiveKit** (open source, Apache 2.0) làm SFU, có SDK cho cả 4 nền tảng.
- Bản đầu: **mọi cuộc gọi đi qua LiveKit** (một đường code, dễ vận hành).
- Khi chi phí băng thông media vượt ngưỡng (đặt alarm), chuyển **gọi 1:1 sang P2P WebRTC + TURN fallback**. P2P cắt được phần lớn băng thông server.
- Đặt media node ở nơi có băng thông rẻ (băng thông nội địa VN thường rẻ hơn quốc tế).

**Push:** FCM (Android), APNs (iOS, kể cả VoIP push qua PushKit cho cuộc gọi). Desktop dùng thông báo native của OS khi app đang chạy (YM ngày xưa cũng vậy).

**Observability:** OpenTelemetry → Grafana stack (Prometheus/Mimir, Loki, Tempo); Sentry cho crash client; status page.

**Deploy:**
- Docker image cho mọi role.
- Giai đoạn đầu: Docker Compose/Nomad trên 4–6 VM ở cloud VN, PostgreSQL managed nếu nhà cung cấp có (không thì Patroni).
- Lên k8s (k3s/RKE2) khi số node vượt khoảng 10.
- CI/CD bằng GitHub Actions; IaC bằng Terraform hoặc Ansible tùy nhà cung cấp.

### 3.3 Repo ClaudeStack hiện tại thay đổi gì

| Hiện tại | Đổi thành | Lý do |
|---|---|---|
| Turso/libsql (SQLite) | PostgreSQL đặt tại VN | Chat cần ghi đồng thời cao; dữ liệu phải lưu tại VN |
| Deploy Vercel (serverless) | Self-host Docker (`output: 'standalone'`) trên cloud VN | Serverless không giữ được WebSocket; dữ liệu phải ở VN. Riêng landing tĩnh có thể để CDN |
| Better Auth email/password | Giữ, thêm plugin phone OTP, genericOAuth (Yahoo), twoFactor, username | Tái sử dụng tối đa |
| `lib/claude.ts` (Claude API) | Dùng cho **moderation triage** (nội dung bị report, phòng chat công khai) và bot hỗ trợ | **Không** đưa tin nhắn riêng tư 1:1 cho AI đọc nếu không có report |
| Một app Next.js | Monorepo (§11) | Thêm server realtime, desktop, các package dùng chung |

---

## 4. Giao thức realtime (Protocol v1)

### 4.1 Khung (envelope)

```proto
syntax = "proto3";
package buzz.v1;

message Frame {
  uint32 v  = 1;              // phiên bản protocol
  string id = 2;              // ULID do client sinh: khớp request/response + chống gửi trùng
  oneof body {
    Hello hello = 10;  Ack ack = 11;  Error error = 12;  Ping ping = 13;  Pong pong = 14;
    PresenceSet presence_set = 20;  PresenceEvent presence_event = 21;  PrivacySet privacy_set = 22;
    RosterSnapshot roster = 30;  BuddyRequest buddy_request = 31;  BuddyResponse buddy_response = 32;
    RosterChange roster_change = 33;
    MessageSend msg_send = 40;  MessageEvent msg_event = 41;  Receipt receipt = 42;
    SyncRequest sync_req = 43;  SyncBatch sync_batch = 44;  MessageRevoke revoke = 45;
    Typing typing = 50;  Buzz buzz = 51;  ThemeSet theme_set = 52;
    GroupInvite group_invite = 60;  GroupChange group_change = 61;
    RoomJoin room_join = 70;  RoomLeave room_leave = 71;  RoomEvent room_event = 72;
    CallSignal call = 80;
    Kicked kicked = 90;  Notice notice = 91;
  }
}
```

Có chế độ JSON (cùng schema, mã hóa JSON) để debug trên web/desktop, bật bằng query param khi handshake.

### 4.2 Ánh xạ hành vi YM → protocol

| Hành vi YM | Frame | Ghi chú triển khai |
|---|---|---|
| Đăng nhập, kể cả "đăng nhập ẩn" | `Hello{token, device, initial_presence}` | Server trả `RosterSnapshot` + presence của những bạn **được phép thấy** |
| Đổi trạng thái / tâm trạng | `PresenceSet{state, text, busy, link}` | Fan-out `PresenceEvent` tới bạn đang online (§4.4) |
| Ẩn nick | `PresenceSet{state=INVISIBLE}` | Bạn bè nhận `PresenceEvent{OFFLINE}`, **y hệt người thoát thật** |
| Ẩn / hiện với từng người (stealth) | `PrivacySet{target, mode}` | Áp dụng ở bước tính "ai thấy gì" |
| Thêm bạn, chờ đồng ý | `BuddyRequest{to, note}` → `BuddyResponse{accept, add_back}` | Chưa đồng ý thì không thấy presence của nhau |
| Gửi tin | `MessageSend` → `Ack{seq}` → `MessageEvent` tới mọi thiết bị của người nhận | Chống trùng theo `client_msg_id` |
| Tin nhắn offline | `SyncRequest{cursors}` khi online lại | Không cần hàng đợi offline riêng, chỉ cần sync theo `seq` |
| "X đang gõ…" | `Typing{conv, on}` | Không lưu. Throttle 3 giây, tự hết hạn sau 6 giây |
| **BUZZ!!!** | `Buzz{conv}` | Lưu như message `kind=BUZZ` để người offline vẫn thấy. Rate limit theo hội thoại. Client rung cửa sổ và phát âm thanh |
| Phông chat (IMVironment) | `ThemeSet{conv, theme_id}` | Thuộc tính của hội thoại, **cả hai bên cùng thấy** |
| Mời xem webcam | `CallSignal{type=WEBCAM_VIEW_REQUEST}` | Chủ webcam phải đồng ý từng người xem (§4.9) |
| Bị thoát vì đăng nhập nơi khác | `Kicked{reason=OTHER_LOCATION}` | Chỉ khi user bật **"Chế độ 1 thiết bị (kiểu 2008)"**. Mặc định là đa thiết bị |

### 4.3 Ngữ nghĩa gửi/nhận tin

1. Client gửi `MessageSend{client_msg_id (ULID), conv_id, content}`.
2. Server chống trùng theo `(sender, client_msg_id)`, cấp `seq` tăng dần **theo từng hội thoại**, ghi PostgreSQL, rồi trả `Ack{client_msg_id, seq, server_ts}`.
3. Fan-out `MessageEvent` tới các thiết bị đang online của thành viên. Thiết bị offline nhận push.
4. Client giữ `last_seq` cho từng hội thoại. Khi reconnect thì `SyncRequest` để lấy phần thiếu. Server giao at-least-once, client hiển thị idempotent, nên với người dùng là exactly-once.
5. **Receipts:** "đã nhận" bật mặc định. **"Đã xem" tắt mặc định** (YM không có "đã xem"; đây cũng là điểm định vị so với Zalo/Messenger). Bật hay không là quyền của user, và theo nguyên tắc có đi có lại.
6. Sửa / thu hồi tin: sự kiện `MessageRevoke` tạo tombstone (bản app YM 2015 đã có unsend).

### 4.4 Thuật toán presence

**Khi người xem V nhìn user U**, presence hiển thị được tính theo thứ tự:

1. Nếu U và V **chưa là bạn đã chấp thuận**: V không thấy gì.
2. Nếu U đã ignore/block V: V thấy U **offline**.
3. Nếu U có luật stealth cho V:
   - `PERM_OFFLINE`: luôn thấy offline.
   - `APPEAR_OFFLINE`: thấy offline.
   - `APPEAR_ONLINE`: thấy **trạng thái thật**, kể cả khi U đang ẩn nick toàn cục.
4. Nếu U đang ẩn nick toàn cục: V thấy offline.
5. Còn lại: trạng thái thật (online / bận / idle / tâm trạng / icon mobile).

**Fan-out khi U đổi trạng thái:**
- Lấy danh sách bạn đang online của U (Redis).
- Nhóm theo presence hiển thị (đa số giống nhau, chỉ các ngoại lệ stealth là khác).
- Publish tới kênh `node:{id}` của các node đang giữ kết nối của họ.

**Chống "nhấp nháy" trên mobile:** mất kết nối mà không có sign-out chủ động thì chờ **45 giây** rồi mới báo offline. Đổi mạng 4G↔Wi-Fi không làm bạn bè nghe tiếng "cửa đóng/mở" liên tục.

**Idle:**
- Desktop: báo idle sau N phút không có input (YM hiện "Idle" kèm thời gian).
- Mobile: app xuống background quá 5 phút thì chuyển "📱 trên điện thoại, vắng mặt".

**Redis keys:**
```
presence:{uid}   HASH {state, text, busy, link, idle_since, devices, updated_at}  TTL 90s, làm mới bằng heartbeat
conn:{uid}       SET  {"{nodeId}:{deviceId}", ...}
online_buddies   tính từ roster cache ∩ conn:*  (cache roster: roster:{uid} SET, invalidate khi thay đổi)
node:{nodeId}    kênh pub/sub tới từng gateway node
```

### 4.5 Loại hội thoại

| Loại | Hành vi YM | Bản 2026 |
|---|---|---|
| **DM 1:1** | Cửa sổ chat, archive lưu local | Lưu server + sync đa thiết bị; user tắt được lưu local |
| **Conference** | Mời nhiều người, **tạm thời**: đóng là mất | Hai kiểu: **Nhóm** (bền vững, tối đa 200 người) và **Conference nhanh** (tạm thời, kiểu cũ) |
| **Phòng chat** | Công khai, không có lịch sử với người mới vào, có voice | Giữ nguyên: không cho người mới xem lịch sử. Server chỉ lưu log **cho moderation**, có hạn (ví dụ 30 ngày, chờ luật sư chốt). Tối đa khoảng 100 người/phòng, đầy thì tự mở `Tên:2`, `Tên:3`… |

### 4.6 Định dạng rich text

Nội dung tin nhắn là một mảng các span:

```json
[
  {"t": "chào ", "b": true, "color": "#C00000"},
  {"t": "cả nhà", "fade": ["#FF0000", "#0000FF"]},
  {"emo": ":))"},
  {"t": " xem cái này "},
  {"link": "https://..."}
]
```

- Thuộc tính: `b`, `i`, `u`, `color`, `font`, `size`, `fade` (gradient nhiều màu, "chữ 7 màu" ngày xưa), `alt` (màu xen kẽ từng ký tự).
- Giới hạn: 2.000 ký tự hiển thị; 16 span màu mỗi tin.
- Font chỉ nhận trong allowlist. Màu chữ được kiểm tra tương phản ở dark mode.
- **Chế độ Retro** hiển thị đúng font/màu người gửi chọn. **Chế độ Hiện đại** có thể chuẩn hóa để dễ đọc.

### 4.7 Emoticon engine

- Client parse text theo bảng shortcut, ưu tiên chuỗi dài nhất (`:))` trước `:)`), bỏ qua phần nằm trong URL.
- Emoticon ẩn có trong bảng parse nhưng **không hiện trong picker**. "Săn emoticon ẩn" là một trò chơi.
- Pack có phiên bản (`pack_id@version`), phát qua CDN.
- Tin nhắn **lưu text thô**. Client cũ hoặc thiếu pack vẫn hiện được text.
- Định dạng: APNG/WebP động (bản retro khoảng 20 px và bản HD 48–64 px). Sticker có tiếng (kiểu Audibles) dùng Lottie + audio.
- **Toàn bộ hình và tiếng là sáng tác gốc của mình** (xem README §2). Bảng shortcut chỉ giữ các mặt cười text phổ thông mà ai cũng gõ; phần còn lại là bộ mã riêng.

### 4.8 File và ảnh

- Presigned PUT lên object storage. Giới hạn: gói Free 100 MB/file, gói Plus 2 GB/file.
- Quét ClamAV bất đồng bộ (trạng thái "đang kiểm tra" → "sẵn sàng"). Ảnh có thumbnail và blurhash.
- Ảnh tự tải. File khác thì chạm mới tải. Desktop có tùy chọn retro: hộp "Chấp nhận / Từ chối" như YM.
- Hạn lưu: Free giữ file khoảng 1 năm, Plus giữ vĩnh viễn (chốt ở phần monetization).

### 4.9 Gọi thoại, video, webcam

- Signaling qua WS: `CallSignal{INVITE | ACCEPT | REJECT | END | WEBCAM_VIEW_REQUEST | WEBCAM_VIEW_GRANT}`. Server tạo room LiveKit và cấp token theo quyền (publish/subscribe).
- **Webcam kiểu YM (một chiều):** chủ webcam là publisher duy nhất. Người xem gửi yêu cầu, chủ duyệt từng người, người được duyệt chỉ có quyền subscribe.
- **iOS:** VoIP push → báo ngay cho CallKit (bắt buộc từ iOS 13). **Android:** FCM high-priority + self-managed ConnectionService.
- **An toàn:** video và webcam **chỉ giữa hai người đã là bạn của nhau**. Phòng chat công khai không có video (ít nhất tới Phase 5).

### 4.10 Phòng chat

- **Danh mục:** Khu vực (Hà Nội, Sài Gòn, Đà Nẵng, Hải Phòng, Cần Thơ…), Chủ đề (Âm nhạc, Bóng đá, Game, Hội 8x-9x, Tâm sự, Học tiếng Anh…), Độ tuổi (**chỉ 18+**).
- **Instance:** `Hà Nội:1..n` tự mở khi đầy, đúng kiểu đánh số ngày xưa.
- **Broadcast:** pub/sub theo phòng. Danh sách thành viên giữ trong Redis.
- **Voice trong phòng:** room LiveKit, hai chế độ mic: *bấm để nói* và *rảnh tay*. Phòng đông thì có hàng chờ phát biểu.
- **Pháp lý:** phòng chat là tính năng mạng xã hội. Chỉ mở khi đã có giấy phép thiết lập mạng xã hội và luồng xác thực đã đáp ứng yêu cầu định danh điện tử (README §6).
- **Moderation** (điều kiện bắt buộc trước khi mở phòng):
  - Bắt buộc đã xác thực số điện thoại; tài khoản mới không được gửi link.
  - Slow mode, tự mute khi bị report vượt ngưỡng.
  - Lọc từ khóa có chuẩn hóa teencode và dấu.
  - AI triage cho nội dung bị flag; shadow-ban cho bot.
  - Có mod của staff trước, sau đó mới thêm mod cộng đồng.

---

## 5. Data model (tóm tắt)

```sql
users(id uuid pk, handle citext unique, display_name, avatar_key, phone_e164 unique null,
      phone_verified_at, email citext null, birth_year, status, created_at)

legacy_claims(legacy_id citext, legacy_domain text, user_id fk, method,  -- 'oidc' | 'email_otp'
              verified_at, primary key (legacy_id, legacy_domain))

devices(id, user_id, platform, push_token, voip_token, app_version, last_seen_at, revoked_at)

contact_groups(id, owner_id, name, position)
contacts(owner_id, buddy_id, group_id, alias, state,   -- pending_out | pending_in | accepted
         request_note, created_at, primary key (owner_id, buddy_id))
blocks(owner_id, target_id, created_at)                -- ignore list
stealth_rules(owner_id, target_id, mode)               -- appear_online | appear_offline | perm_offline

conversations(id, kind, title, avatar_key, theme_id, created_at)  -- kind: dm | group | conference
conversation_members(conversation_id, user_id, role, joined_at,
                     last_delivered_seq, last_read_seq, muted_until)
messages(conversation_id, seq bigint, id ulid, sender_id, kind, body jsonb,
         client_msg_id, created_at, edited_at, revoked_at,
         primary key (conversation_id, seq))  PARTITION BY RANGE (created_at)
  -- kind: text | buzz | image | file | voice | sticker | system | call

attachments(id, owner_id, storage_key, mime, size, sha256, scan_status, width, height, duration_ms)
status_posts(id, user_id, text, busy, link, created_at)      -- lịch sử "tâm trạng" cho feed

room_categories(id, name, position)
rooms(id, category_id, slug, instance_no, capacity, voice_enabled, age_gate, state)
room_bans(room_id, user_id, until, reason, actor_id)
reports(id, reporter_id, target_type, target_id, reason, evidence jsonb, status, created_at)
moderation_actions(id, actor_id, target_type, target_id, action, reason, created_at)

entitlements(user_id, sku, source, purchase_token, starts_at, expires_at, state)
```

---

## 6. Lấy lại nick Yahoo cũ (claim nick)

**Mục tiêu:** người từng dùng YM lấy lại **đúng nick cũ** và có huy hiệu "Nick gốc".

**Cách xác minh (song song hai cách):**
- **A — "Đăng nhập bằng Yahoo" (OAuth 2.0 / OpenID Connect):**
  - Tạo app trên developer.yahoo.com: bật quyền OpenID Connect *Email* và *Profile*, khai redirect URL HTTPS.
  - Xin scope `openid profile email`, rồi đọc `email` và `email_verified` từ id_token (hoặc endpoint userinfo).
  - Chỉ chấp nhận khi `email_verified = true` và domain thuộc nhóm Yahoo (`yahoo.com`, `yahoo.com.vn`, `ymail.com`, `rocketmail.com`). `legacy_id` là phần trước `@`.
  - Triển khai bằng plugin genericOAuth của Better Auth, đọc discovery document OIDC của Yahoo.
  - ⚠︎ Kiểm tra trạng thái dịch vụ năm 2026 trong spike Phase 0 (README §6.6).
- **B — OTP qua email:** gửi mã 6 số tới `<nick>@yahoo.com` (hoặc domain user chọn). Ai đọc được hộp thư đó thì sở hữu nick. Cách này không phụ thuộc vào việc Yahoo duyệt app.

**Lưu trữ:** chỉ lưu `legacy_id`, `legacy_domain`, phương thức và thời điểm xác minh. **Không lưu** token Yahoo.

**Xung đột và chính sách (PO + luật sư chốt):**
- Cùng nick ở hai domain (`abc@yahoo.com` và `abc@yahoo.com.vn`): ai xác minh trước lấy `abc`, người sau nhận `abc.vn` + huy hiệu. Hoặc bỏ phiếu ưu tiên `yahoo.com`.
- Trước ngày launch, **chỉ nick đã xác minh mới được giữ chỗ**. Sau launch, nếu nick đã bị người chưa xác minh lấy mất, chủ nick gốc được **đòi lại trong 12 tháng đầu**, có báo trước cho người đang giữ. Điều này ghi rõ trong Điều khoản sử dụng.
- **Rủi ro:** từ 15/07/2013, Yahoo thu hồi và cấp lại các ID không dùng ≥ 12 tháng. Vì vậy người đang giữ email chưa chắc là người dùng YM ngày xưa. Chính sách hiện nay không cấp lại username đã xóa vĩnh viễn. Chấp nhận rủi ro này và có quy trình khiếu nại.

**Chống lạm dụng:** rate limit OTP theo IP/thiết bị/nick; cấm giữ hàng loạt; nick "đẹp" ngắn (≤ 3 ký tự) để riêng, không cho claim tự do.

---

## 7. Import lịch sử chat YM cũ (.dat) — chỉ có trên desktop

**Vì sao đáng làm:** rất nhiều người còn ổ cứng hoặc máy cũ chứa thư mục archive của YM. Mở lại được tin nhắn năm 2009 là "khoảnh khắc wow" mạnh nhất của sản phẩm. Đây là dữ liệu của chính user, nên không có vấn đề bản quyền.

**Luồng:**
1. App desktop dò các đường dẫn mặc định của YM (§7.1), hoặc cho user chọn thư mục (ổ cứng cũ, file backup).
2. Đọc `Profiles/<nick>/Archive/` (gồm `Messages`, `Conferences`, `Mobile Messages`) rồi giải mã theo đặc tả ở §7.1.
3. Ghi vào **SQLite local** trong thư mục dữ liệu của app → màn hình **"Nhật ký chat cũ"**: duyệt theo bạn và ngày, tìm kiếm, xuất HTML/TXT.
4. **Tìm lại bạn cũ:** tên các thư mục con chính là danh sách người từng chat. Client đối chiếu với nick đã claim theo kiểu **k-anonymity**: gửi 5 ký tự đầu của SHA-256(nick), server trả các hậu tố khớp, client tự so. Server **không biết** toàn bộ danh sách bạn của user.
5. Người chưa có tài khoản: user **tự bấm** "Mời" thì gửi một email mời duy nhất tới `<nick>@yahoo.com` (tuân thủ luật chống thư rác, có link từ chối nhận).
6. Lịch sử cũ **chỉ người import thấy**. Không chèn vào hội thoại chung với người kia.
7. Tùy chọn (user đồng ý rõ ràng): sao lưu "Nhật ký chat cũ" lên cloud, mã hóa.

### 7.1 Đặc tả định dạng .dat

> Tổng hợp từ mã nguồn của 4 decoder mở và một nghiên cứu pháp y năm 2011 (nguồn ở README Phụ lục B). **Chưa kiểm bằng file thật**: spike Phase 0 phải xin vài bộ archive thật từ người trong công ty để làm test vector.

**Vị trí file:**
- Windows XP: `C:\Program Files\Yahoo!\Messenger\Profiles\<nick>\Archive\Messages\<nick_bạn>\YYYYMMDD-<nick>.dat`
- Vista/7: UAC chuyển hướng ghi sang `C:\Users\<user>\AppData\Local\VirtualStore\Program Files (x86)\Yahoo!\Messenger\Profiles\...` (máy 32-bit là `Program Files`).
- Cùng cấp với `Messages` còn có `Conferences` và `Mobile Messages`.

**Một file là chuỗi các record. Mỗi record gồm:**

| Byte | Kiểu | Ý nghĩa |
|---|---|---|
| 0–3 | uint32 little-endian | Unix timestamp |
| 4–7 | uint32 little-endian | Chưa rõ (thường được gọi là "type"; mọi decoder đều bỏ qua) |
| 8–11 | uint32 little-endian | Chiều gửi: 0 = chủ máy gửi, khác 0 = bạn gửi |
| 12–15 | uint32 little-endian | Độ dài nội dung N |
| 16 … 16+N−1 | bytes | Nội dung, XOR từng byte với nick của chủ máy (nick lặp lại làm khóa) |
| 4 byte tiếp theo | — | Trailer, chưa rõ ý nghĩa, bỏ qua |

**Ghi chú khi parse:**
- Record có N = 0 rất phổ biến; một decoder coi đó là "bắt đầu hội thoại".
- Nội dung sau khi giải mã còn mã định dạng (escape code) và thẻ `<font>`. Chuyển chúng sang span (§4.6), để tin cũ hiện đúng màu chữ ngày xưa.
- **Encoding:** UTF-8 hoặc Windows-1252. Với tiếng Việt, thêm heuristic phát hiện VNI/TCVN3 (thời đó nhiều người gõ bằng font VNI/TCVN3) rồi chuyển sang Unicode.
- **Khác biệt giữa các bản:** chưa thấy tài liệu nào nói về khác biệt ở mức byte giữa bản 8, 9 và 10. Bản 11 thêm lưu lịch sử trên server; ⚠︎ chưa rõ bản 11 còn ghi `.dat` trên máy hay không.
- **Decoder tham khảo** (kiểm tra license trước khi dùng lại code):
  - alexandrujuncu/yahoo-messenger-decoder (Python)
  - wizardstein/ymarchive.chat (chạy trên trình duyệt, MIT)
  - cristi8/ym-log-decoder (C)
  - dino001/YourDecoder (C#, port của Yammy)

Yêu cầu cho package `ym-archive`:
- Parser chạy được ở cả TS (web/desktop) và Rust (vỏ Tauri, khi cần quét nhanh nhiều GB).
- Fuzz test với file hỏng hoặc thiếu byte. Không bao giờ crash, bỏ qua record lỗi và đếm số record lỗi.
- Không gửi bất kỳ nội dung nào ra mạng nếu user chưa bật sao lưu.

---

## 8. Bảo mật

- **Mã hóa đường truyền:** TLS 1.3 + HSTS; certificate pinning tùy chọn trên mobile.
- **Tài khoản:** token ngắn hạn + refresh token theo thiết bị; danh sách thiết bị và đăng xuất từ xa; 2FA TOTP; cảnh báo đăng nhập lạ. Nick gốc là tài sản có giá, nên **chống chiếm tài khoản là ưu tiên cao**.
- **Rate limit mọi nơi:** đăng nhập, OTP, thêm bạn, nhắn người lạ, vào phòng, BUZZ.
- **Chống dò tìm:** không tiết lộ một số điện thoại đã đăng ký hay chưa; giới hạn tìm theo nick.
- **Mã hóa khi lưu** (volume DB, SSE cho object storage); quản lý secret bằng SOPS/Vault.
- **E2EE:** chưa có trong MVP (cần lịch sử server, đa thiết bị, xử lý report). Lộ trình: tùy chọn "Chat bí mật" 1:1 dùng **MLS (RFC 9420) qua OpenMLS (MIT)**. **Tránh libsignal (AGPL-3.0)** nếu không muốn mở mã nguồn client. Phải qua luật sư trước, vì có rủi ro pháp lý ở VN (README §6).
- **Chống spam/bot:** chấm điểm vận tốc gửi, giới hạn tài khoản mới, uy tín link, captcha khi nghi vấn. Bot spam là thứ từng giết phòng chat YM.
- **Nội dung xâm hại trẻ em:** hash-matching ảnh trong phòng công khai và ảnh bị report, cộng AI classifier, cộng quy trình báo cáo cơ quan chức năng.
- **Trước public launch:** pentest bên thứ ba. Sau launch: chương trình bug bounty.

---

## 9. Năng lực và chi phí hạ tầng (ước tính bậc độ lớn)

**Giả định ở mốc 200k DAU:**
- CCU đỉnh = 25% DAU = 50k.
- Trung bình 120 bạn/người, 20% online lúc cao điểm.
- 15 lần đổi trạng thái/người/ngày; 40 tin/người/ngày.

| Chỉ số | Tính | Kết quả |
|---|---|---|
| Sự kiện presence | 200k × 15 × 24 bạn online | khoảng 72 triệu/ngày ≈ 830/s trung bình, đỉnh khoảng 5k/s |
| Tin nhắn | 200k × 40 | 8 triệu/ngày ≈ 93/s, đỉnh khoảng 1k/s |
| Dung lượng tin | 8 triệu × khoảng 400 B (×2 cho index) | khoảng 2,5 TB/năm, PostgreSQL partition vẫn ổn 1–2 năm |
| Kết nối | 50k CCU / khoảng 50k mỗi node | 2 node là đủ tải, chạy 3–4 node để HA |

**Chi phí ước tính theo giai đoạn (USD/tháng, cloud VN; chưa tính băng thông media và OTP):**

| Giai đoạn | Quy mô | Cấu hình chính | Ước tính |
|---|---|---|---|
| Beta | ≤ 10k DAU | 2 app node, PG 4 vCPU/16 GB + replica, Redis 2 GB, 1 TB storage, 1 LiveKit | $300–600 |
| Launch | ≤ 50k DAU | 3 app node, PG 8/32 + replica, Redis HA, 5 TB, 2 LiveKit | $1.2k–2.5k |
| Scale | ≤ 200k DAU | 4–6 app node, PG 16/64 + 2 replica, Redis cluster, 20 TB, 4+ LiveKit | $3k–6k |

**Hai khoản biến đổi lớn nhất (theo dõi riêng):**
- **Băng thông media.** Ví dụ: 5% DAU gọi video 10 phút/ngày, đi qua SFU khoảng 4 Mbps/cuộc, ra khoảng 90 TB/tháng ở mốc 200k DAU. Giá có thể chênh từ **vài trăm tới vài nghìn USD/tháng** tùy nhà cung cấp. Chuyển 1:1 sang P2P giảm phần lớn con số này.
- **OTP xác thực số điện thoại** (bắt buộc theo luật, README §6):

  | Kênh | Giá tham khảo |
  |---|---|
  | SMS brandname | khoảng ₫650–950/tin (Viettel khoảng 785, MobiFone/VinaPhone khoảng 820, Vietnamobile khoảng 1.600), cộng phí đăng ký brandname theo từng nhà mạng |
  | Zalo ZNS | khoảng ₫250–440/tin ⚠︎ (chưa có bảng giá chính thức 2026) |
  | Firebase Phone Auth | khoảng $0,13/SMS cho VN, **đắt gấp 4–10 lần**, không dùng cho thị trường VN |

  - Ví dụ: 500k đăng ký × 1,3 tin/lượt (tính cả gửi lại) ≈ ₫550 triệu qua SMS, ≈ ₫230 triệu qua ZNS.
  - Cách làm: **ưu tiên ZNS, fallback SMS**. ZNS là kênh của đối thủ, nên luôn phải có fallback.
  - Rate limit chặt; chỉ gửi OTP lại khi đăng nhập trên thiết bị mới.

---

## 10. Kiểm thử và vận hành

- **Load test:** k6 (WebSocket) mô phỏng 50k client với hành vi thật (online/offline, chat, BUZZ, typing).
- **Chaos:** tắt node, failover Redis, failover PostgreSQL.
- **Mô phỏng mạng mobile:** 3G, mất gói 5%, đổi mạng liên tục.
- **E2E:** Playwright (web/desktop), Maestro (mobile). Kịch bản đa thiết bị: A trên desktop ẩn nick, B trên mobile; A BUZZ B; A stealth với C…
- **Contract test protocol:** cả 4 client chạy cùng một bộ test vector (encode/decode) sinh từ `.proto`.

**SLO:**

| SLO | Mục tiêu |
|---|---|
| Độ trễ giao tin (cùng region) | p99 < 500 ms |
| Lan truyền presence | p95 < 1 s |
| Uptime | 99,9% |
| Crash-free sessions | ≥ 99,5% |

**Vận hành:** on-call luân phiên, runbook cho 10 sự cố thường gặp, postmortem không đổ lỗi.

---

## 11. Cấu trúc monorepo đề xuất

```
apps/
  web/            Next.js: landing, giữ nick, web messenger, admin console (ClaudeStack hiện tại chuyển vào đây)
  desktop/        Vỏ Tauri 2 (Windows/macOS); bundle UI từ packages/ui-retro + client-core
  server/         Node.js: role gateway | api | worker (modular monolith)
packages/
  protocol/       *.proto + codegen (buf) → TS / Kotlin / Swift
  client-core/    TS: kết nối, sync engine, store (web + desktop)
  ui-retro/       Design system "retro 2008" (React)
  assets/         Emoticon, âm thanh, phông chat, skin (100% sáng tác gốc, có hồ sơ nguồn gốc)
  ym-archive/     Parser .dat (TS + Rust) + test vector
infra/            Docker, Terraform/Ansible, dashboard Grafana, runbook
docs/             Tài liệu này
```

Mobile (Android, iOS) nên đặt ở **repo riêng** theo thói quen của team native. Hai repo này kéo `packages/protocol` qua artifact codegen (Maven/SPM package) để luôn đồng bộ schema.

---

## 12. Các quyết định kỹ thuật đã cân nhắc (ADR tóm tắt)

| Vấn đề | Chọn | Phương án khác | Lý do |
|---|---|---|---|
| Lõi messaging | **Tự viết bằng TypeScript** | ejabberd/XMPP, Matrix, Tinode, SaaS (Stream, Sendbird) | XMPP khớp YM rất sát (roster có nhóm, presence kèm status text, xin phép kết bạn, privacy list ≈ stealth, MUC ≈ phòng chat, XEP-0224 "Attention" ≈ BUZZ), nhưng cần người biết Erlang và XML nặng cho mobile. Matrix nặng và presence yếu. SaaS tính tiền theo MAU, phá unit economics của app IAA. **Phương án B:** nếu không tuyển được backend dev thì dựng ejabberd |
| Định dạng wire | Protobuf qua WSS | JSON | Payload nhỏ hơn cho mobile; codegen 3 ngôn ngữ; vẫn có chế độ JSON để debug |
| Desktop | Tauri 2 | Electron, Flutter, WinUI | Dùng lại UI web; nhẹ; đa cửa sổ, tray, updater có sẵn |
| Mobile | Native | React Native, Flutter, KMP | Skill team + ads SDK native |
| Database | PostgreSQL | MongoDB, Scylla ngay từ đầu | Đủ cho 1–2 năm; có đường chuyển `messages` sang Scylla |
| Media | LiveKit OSS | Jitsi, tự code mediasoup, Agora (SaaS) | Open source, SDK đủ 4 nền tảng; Agora tính tiền theo phút |
| Hosting | Cloud tại VN | AWS/GCP Singapore | Luật lưu trữ dữ liệu tại VN; băng thông nội địa rẻ hơn; độ trễ thấp |
