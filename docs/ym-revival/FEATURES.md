# Kiểm kê tính năng — "100% Yahoo! Messenger"

> Đi kèm [README.md](./README.md) và [ARCHITECTURE.md](./ARCHITECTURE.md). Bản v0.1, 29/11/2026.
>
> **Cột Phase:**
> - **1** MVP (01–03/2027)
> - **2** Chat đầy đủ (04–05/2027)
> - **3** Voice/Video (06–07/2027)
> - **4** Phòng chat (08–10/2027)
> - **5** Mở rộng sau launch
> - **✗** Không làm (có lý do)
>
> **Ký hiệu:** 🆕 = YM gốc không có nhưng năm 2026 bắt buộc hoặc nên có · 💜 = đặc sản hoài niệm, chỉ app này có · ⚠︎ = chi tiết lịch sử cần xác minh lại trước khi chốt spec.
>
> **Nguyên tắc chung:** mọi hình, âm thanh, tên tính năng thương hiệu đều là **sáng tác gốc** (README §2). Bảng này mô tả *hành vi*, không mô tả *asset*.

---

## Tổng quan theo phase

| Phase | Số hạng mục | Điểm nhấn |
|---|---|---|
| 1 | 48 | Nick, buddy list, presence, ẩn nick, stealth, chat 1:1 có BUZZ + emoticon, push, desktop Windows |
| 2 | 31 | Nhóm/conference, file, phông chat, sticker có tiếng, import archive, bảng tin tâm trạng, macOS |
| 3 | 6 | Gọi thoại, video, webcam kiểu YM, voice trong nhóm |
| 4 | 8 | Phòng chat công khai, voice room, kiểm duyệt |
| 5 | 14 | Mini-game, avatar toàn thân, nhạc đang nghe, widget website, E2EE, phòng do user tạo |
| ✗ | 7 | SMS, PC-to-phone, liên thông MSN/Facebook, radio, báo mail, tin tức |

---

## A. Tài khoản và đăng nhập

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| A1 | Nick là danh tính | Mọi người biết nhau qua nick, không qua số điện thoại | Handle duy nhất 3–32 ký tự `[a-z0-9._]`, không phân biệt hoa thường. Số điện thoại chỉ để xác thực, mặc định **không** dùng để tìm | 1 |
| A2 | 💜 Lấy lại nick Yahoo cũ | — | Xác minh qua OIDC Yahoo hoặc OTP email, giữ đúng nick + huy hiệu "Nick gốc" (ARCHITECTURE §6). Mở từ Phase 0 dưới dạng waitlist | 1 |
| A3 | Đăng ký tài khoản | Đăng ký ID mới | OTP số điện thoại + mật khẩu; email tùy chọn | 1 |
| A4 | Nhớ ID/mật khẩu, tự đăng nhập | Hai checkbox ở màn hình đăng nhập | Giữ nguyên trên desktop; mobile mặc định nhớ | 1 |
| A5 | Đăng nhập ẩn | Checkbox "đăng nhập ở chế độ ẩn" | Giữ nguyên | 1 |
| A6 | Bị thoát khi đăng nhập nơi khác | Phiên cũ bị đá, kèm thông báo | Mặc định **đa thiết bị**. Có tùy chọn vui "Chế độ 1 thiết bị kiểu 2008" | 2 |
| A7 | Profile | Tên, tuổi, giới tính, nơi ở, sở thích | Profile card: tên hiển thị, avatar, giới thiệu, "dùng nick từ năm…" (nếu là nick gốc). Trường nhạy cảm mặc định ẩn | 1 |
| A8 | Ảnh đại diện (display image) | Hiện ở buddy list và cửa sổ chat; tùy chọn có chia sẻ hay không | Ảnh tĩnh ở Phase 1, ảnh động ở Phase 2 | 1 |
| A9 | Ảnh đại diện động | ⚠︎ | GIF/WebP, giới hạn dung lượng | 2 |
| A10 | Nhiều profile/alias trong một tài khoản | ⚠︎ Một tài khoản có thêm vài tên phụ | Không làm ở bản đầu | 5 |
| A11 | 🆕 Quên mật khẩu, 2FA, quản lý thiết bị, cảnh báo đăng nhập lạ | — | Bắt buộc: nick gốc là tài sản có giá | 1 |
| A12 | 🆕 Xóa tài khoản, tải dữ liệu của tôi | — | Theo luật dữ liệu cá nhân và yêu cầu của store | 1 |
| A13 | 🆕 Xác nhận đủ tuổi | — | Khai năm sinh khi đăng ký; phòng chat chỉ cho 18+ | 1 |

## B. Danh sách bạn (buddy list)

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| B1 | Nhóm bạn | Nhóm mặc định + tự tạo, đổi tên, thu gọn/mở rộng, kéo thả giữa các nhóm | Giữ nguyên | 1 |
| B2 | Thêm bạn cần đồng ý | Gửi lời mời kèm lời nhắn; bên kia đồng ý/từ chối, có thể thêm ngược lại vào list mình | Giữ nguyên + chống spam lời mời (rate limit, giới hạn tài khoản mới) | 1 |
| B3 | Ignore list | Người bị ignore không nhắn được, không thấy mình online | Tương đương block | 1 |
| B4 | **Stealth: ẩn/hiện với từng người** | Với từng bạn: hiện online / hiện offline / luôn offline, độc lập với trạng thái chung ⚠︎ (tên chính xác các lựa chọn) | Giữ nguyên, thuật toán ở ARCHITECTURE §4.4 | 1 |
| B5 | Tùy chọn hiển thị | Ảnh to/nhỏ/không ảnh; hiện tâm trạng; sắp theo tên/trạng thái/nhóm; ẩn bạn offline | Giữ nguyên | 1 |
| B6 | Tên gợi nhớ | Đổi tên hiển thị của bạn trong list của mình | Giữ nguyên | 1 |
| B7 | Ghi chú liên hệ | Sổ địa chỉ: điện thoại, email, ghi chú | Ghi chú riêng tư cho từng bạn | 2 |
| B8 | Tìm bạn | Tìm theo ID | Theo nick (rate limit). Theo số điện thoại chỉ khi người kia bật | 1 |
| B9 | Gửi danh bạ | Gửi danh sách liên hệ cho bạn | Gửi "danh thiếp" nick | 2 |
| B10 | 💜 Gợi ý bạn cũ | — | Từ archive `.dat` + danh bạ, đối chiếu kiểu k-anonymity (ARCHITECTURE §7) | 2 |
| B11 | 💜 Mời bạn cũ qua email Yahoo | — | User tự bấm; mỗi người chỉ nhận 1 email; có link từ chối nhận | 2 |

## C. Trạng thái và tâm trạng

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| C1 | Trạng thái dựng sẵn | Danh sách cố định: sẵn sàng, bận, quay lại ngay, không ở bàn, đang nghe điện thoại, đi ăn trưa, đi nghỉ… ⚠︎ (danh sách chính xác) | Bộ trạng thái tiếng Việt tương đương, icon gốc | 1 |
| C2 | Tâm trạng tự gõ | Dòng chữ hiện dưới nick trong buddy list của mọi người | Giữ nguyên, tối đa khoảng 100 ký tự | 1 |
| C3 | Cờ "bận" cho tâm trạng | Tâm trạng tự gõ có thể kèm icon bận | Giữ nguyên | 1 |
| C4 | Nhớ tâm trạng đã dùng | Dropdown lịch sử tâm trạng | Giữ nguyên, đồng bộ giữa các thiết bị | 1 |
| C5 | **Ẩn nick** | Invisible: với người khác y hệt offline | Giữ nguyên. Lỗi lộ người đang ẩn là lỗi nghiêm trọng nhất | 1 |
| C6 | Idle tự động | Chuyển idle sau N phút không dùng máy, hiện thời gian idle | Desktop theo input; mobile theo background | 1 |
| C7 | Icon đang dùng mobile | ⚠︎ Biểu tượng điện thoại cạnh nick | Giữ nguyên | 1 |
| C8 | Báo bạn online/offline | Âm thanh + toast | Bật/tắt cho từng bạn | 1 |
| C9 | Tâm trạng kèm link | ⚠︎ | Link có preview an toàn | 2 |
| C10 | 💜 Bảng tin tâm trạng | Tinh thần Yahoo! 360° / "updates" | Dòng thời gian tâm trạng của bạn bè; thả tim, bình luận; bật/tắt | 2 |
| C11 | Bài hát đang nghe | Tự hiện bài đang phát (từ trình phát nhạc trên máy) ⚠︎ | Kết nối Spotify / YouTube Music nếu API cho phép | 5 |

## D. Chat 1:1

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| D1 | Cửa sổ chat | Mỗi người một cửa sổ rời; nhấp nháy taskbar khi có tin | Desktop: cửa sổ rời. Mobile: màn hình chat | 1 |
| D2 | Gộp tab hội thoại | ⚠︎ (bản nào bắt đầu có tab) | Desktop: bật/tắt gộp tab | 2 |
| D3 | Định dạng cơ bản | Đậm, nghiêng, gạch chân, màu chữ | Giữ nguyên | 1 |
| D4 | Font và cỡ chữ | Chọn font, cỡ chữ cho tin gửi đi | Font trong allowlist | 2 |
| D5 | Chữ chuyển màu | Gradient và màu xen kẽ ("chữ 7 màu") | Giữ nguyên (span `fade`/`alt`, ARCHITECTURE §4.6) | 2 |
| D6 | Emoticon chuẩn | Bộ mặt cười động, picker, gõ mã là hiện hình ⚠︎ (số lượng gốc) | Bộ gốc 60 ở Phase 1, mở rộng khoảng 100 ở Phase 2 | 1 |
| D7 | Emoticon ẩn | ⚠︎ Không có trong picker, phải biết mã mới dùng được | Bộ ẩn gốc (20 ở Phase 1) | 1 |
| D8 | 💜 "Săn emoticon ẩn" | — | Gamification: huy hiệu khi tìm ra mã ẩn | 2 |
| D9 | **BUZZ!!!** | Rung cửa sổ người nhận + âm thanh + chữ BUZZ nổi bật; ⚠︎ có giới hạn tần suất | Giữ nguyên. Mobile: rung máy + rung màn hình. Rate limit theo hội thoại; lưu như một tin nhắn để người offline vẫn thấy | 1 |
| D10 | Đang gõ… | "X đang gõ" ở đáy cửa sổ | Giữ nguyên | 1 |
| D11 | Tin nhắn offline | Đăng nhập là nhận tin gửi lúc vắng | Sync theo seq + push | 1 |
| D12 | Hiện giờ gửi | Bật/tắt timestamp | Giữ nguyên | 1 |
| D13 | Nhắn người ngoài list | Được, trừ khi bật "chỉ nhận từ người trong list" | 🆕 Người lạ vào hộp "Tin nhắn chờ"; tùy chọn chặn hẳn | 1 |
| D14 | Gửi ảnh | ⚠︎ (photo sharing) | Gửi nhiều ảnh, thumbnail, xem toàn màn hình | 1 |
| D15 | 🆕 Sync đa thiết bị | Không có, vì YM là một phiên | Bắt buộc | 1 |
| D16 | 🆕 Thu hồi tin | Bản app 2015 có "unsend" ⚠︎ | Giữ | 2 |
| D17 | 🆕 Trả lời/trích dẫn, thả cảm xúc | ⚠︎ Bản 2015 có "like" | Giữ | 2 |
| D18 | 🆕 Tin nhắn thoại | — | Người VN dùng nhiều | 2 |
| D19 | 🆕 "Đã xem" | YM không có | **Mặc định tắt**, có đi có lại | 2 |
| D20 | 🆕 GIF/sticker search | ⚠︎ Bản 2015 có tìm GIF | Phase 5 | 5 |

## E. "Đồ chơi"

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| E1 | Phông chat (thay IMVironments) | Phông động trong cửa sổ chat; ⚠︎ cả hai bên cùng thấy | Phông gốc; là thuộc tính của hội thoại | 2 |
| E2 | Phông chat tương tác | ⚠︎ Có phông cho vẽ chung, trò chơi nhỏ | Bảng vẽ chung | 5 |
| E3 | Sticker có tiếng (thay Audibles) | Hoạt hình ngắn có tiếng nói | Lottie + audio, mascot gốc | 2 |
| E4 | Avatar toàn thân (thay Yahoo! Avatars) | ⚠︎ Nhân vật tùy biến quần áo, phụ kiện, nền, hiện trong cửa sổ chat | Avatar creator + vật phẩm IAP | 5 |
| E5 | 🆕 Hiệu ứng BUZZ đặc biệt | — | IAP hoặc rewarded | 5 |

## F. File và chia sẻ

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| F1 | Gửi file | Bên nhận chấp nhận/từ chối ⚠︎ (giới hạn dung lượng) | Upload qua server, quét virus, giới hạn theo gói (Free 100 MB, Plus 2 GB). Desktop có hộp chấp nhận/từ chối kiểu retro | 2 |
| F2 | Xem ảnh cùng nhau | ⚠︎ Hai bên cùng xem một bộ ảnh đồng bộ | "Xem album cùng nhau" | 5 |
| F3 | Gửi danh bạ | Gửi danh sách liên hệ | Xem B9 | 2 |
| F4 | SMS tới điện thoại | Nhắn SMS khi bạn offline | ✗ Thay bằng push | ✗ |

## G. Conference và nhóm

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| G1 | Conference nhanh | Mời nhiều bạn vào cuộc chat tạm thời; đóng là hết | Giữ kiểu tạm thời | 2 |
| G2 | 🆕 Nhóm bền vững | — | Tối đa 200 người, có admin, có lịch sử | 2 |
| G3 | Voice trong conference/nhóm | ⚠︎ | LiveKit | 3 |

## H. Phòng chat

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| H1 | Danh mục và phòng đánh số | ⚠︎ Phòng theo vùng/chủ đề, đánh số `Tên:1`, `Tên:2` | Khu vực / Chủ đề / 18+; tự mở số mới khi phòng đầy | 4 |
| H2 | Danh sách người trong phòng | Cột người dùng bên phải | Giữ nguyên | 4 |
| H3 | Voice trong phòng | ⚠︎ Bấm để nói / rảnh tay | LiveKit; hàng chờ phát biểu cho phòng đông | 4 |
| H4 | Mời bạn vào phòng | | Giữ nguyên | 4 |
| H5 | Ignore trong phòng | | Giữ nguyên | 4 |
| H6 | Người vào sau không thấy lịch sử | | Giữ nguyên; server chỉ lưu log cho moderation, có hạn | 4 |
| H7 | 🆕 Kiểm duyệt | YM gần như không có, nên bot và nội dung xấu tràn lan ⚠︎ | **Điều kiện bắt buộc** trước khi mở (ARCHITECTURE §4.10) | 4 |
| H8 | Phòng do user tạo | ⚠︎ Yahoo đã đóng tính năng này | Chỉ mở khi có chủ phòng đã xác minh + kiểm duyệt | 5 |

## I. Voice và webcam

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| I1 | Gọi thoại máy-máy | ⚠︎ (bản đầu có) | VoIP 1:1; CallKit / ConnectionService | 3 |
| I2 | **Webcam kiểu YM** | Một chiều: mời xem / xin xem, chủ webcam duyệt từng người | Giữ nguyên, **chỉ giữa bạn bè** | 3 |
| I3 | Video call hai chiều | ⚠︎ (bản nào có) | Giữ | 3 |
| I4 | Gọi ra số điện thoại thường | PC-to-phone | ✗ Chi phí viễn thông, không phải giá trị cốt lõi | ✗ |

## J. Thông báo, âm thanh, khay hệ thống

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| J1 | Âm thanh theo sự kiện | Bạn online/offline, tin mới, BUZZ, lời mời, file đến, cuộc gọi ⚠︎ (danh sách sự kiện đầy đủ) | **Bộ âm thanh gốc**; bật/tắt và đổi âm cho từng sự kiện | 1 |
| J2 | Toast góc màn hình | Thông báo trượt lên ở góc phải dưới | Desktop | 1 |
| J3 | Icon khay theo trạng thái | Màu icon đổi theo trạng thái; menu nhanh | Desktop | 1 |
| J4 | 🆕 Push mobile | — | FCM / APNs | 1 |
| J5 | Báo mail mới | Từ Yahoo Mail | ✗ Không có mail | ✗ |

## K. Lưu trữ và lịch sử

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| K1 | Lưu lịch sử | ⚠︎ Lưu trên máy (archive); bản sau có lưu trên server | Cloud sync + cache trên máy; tắt được lưu trên máy | 1 |
| K2 | Trình xem lịch sử | Duyệt theo bạn, theo ngày | Giữ nguyên | 2 |
| K3 | Xuất lịch sử | | HTML / TXT | 2 |
| K4 | Tìm trong lịch sử | | Full-text search trên máy | 2 |
| K5 | 💜 Import archive YM cũ (`.dat`) | — | Chỉ trên desktop (ARCHITECTURE §7) | 2 |
| K6 | 💜 "Ngày này năm xưa" | — | Chạy trên máy, từ archive đã import | 2 |

## L. Riêng tư và cài đặt

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| L1 | Chỉ nhận tin từ người trong list | | Giữ nguyên | 1 |
| L2 | Tắt lưu lịch sử | | Giữ nguyên | 1 |
| L3 | 🆕 Report và block | — | **Bắt buộc** theo chính sách UGC của Google Play và App Store | 1 |
| L4 | 🆕 Ai tìm được tôi bằng số điện thoại | — | Mặc định tắt | 1 |
| L5 | 🆕 Tin nhắn tự hủy | — | | 5 |
| L6 | 🆕 Chat bí mật (E2EE) | — | MLS / OpenMLS, chờ ý kiến luật sư (ARCHITECTURE §8) | 5 |

## M. Tùy biến giao diện

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| M1 | 💜 Chế độ Retro / Hiện đại | — | Hai lớp hiển thị trên cùng một dữ liệu | 1 |
| M2 | Font/màu mặc định khi chat | Cài đặt mặc định cho tin gửi đi | Giữ nguyên | 1 |
| M3 | Skin/theme | ⚠︎ Có các bộ giao diện màu | Skin retro gốc nhiều màu + dark mode; một phần là IAP | 2 |
| M4 | Cửa sổ luôn nằm trên | | Desktop | 2 |

## N. Tích hợp và mở rộng

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| N1 | Mời chơi game trong chat | ⚠︎ Mời bạn chơi game từ cửa sổ chat | Mini-game gốc: cờ caro, cờ vua, oẳn tù tì | 5 |
| N2 | Blog / updates | Yahoo! 360°, feed cập nhật ⚠︎ | Thay bằng Bảng tin tâm trạng (C10) | 2 |
| N3 | Plugins | ⚠︎ | Nền tảng bot / mini-app sau này | 5 |
| N4 | 💜 Widget trạng thái cho website | Shop online gắn icon trạng thái YM để hỗ trợ khách ⚠︎ | Widget nhúng + chat qua web, không cần cài app | 5 |
| N5 | Radio | ⚠︎ LAUNCHcast | ✗ (xem C11) | ✗ |
| N6 | Liên thông MSN/Windows Live, Facebook | ⚠︎ | ✗ | ✗ |
| N7 | Panel tin tức / thời tiết | ⚠︎ | ✗ | ✗ |

## O. Hệ thống và vận hành 🆕

| # | Tính năng | Ghi chú | Phase |
|---|---|---|---|
| O1 | Admin console | Tra cứu user, khóa tài khoản, xử lý report, thống kê | 1 |
| O2 | Hàng đợi moderation + AI triage | Cơ bản ở Phase 1, đầy đủ cho phòng chat ở Phase 4 | 1 |
| O3 | Analytics, feature flag, remote config | Event `activated` (≥ 3 bạn trong 72h) phải có từ ngày đầu | 1 |
| O4 | Auto-update desktop, crash reporting | | 1 |
| O5 | IAP + entitlement | Xác thực hóa đơn phía server | 2 |
| O6 | Quảng cáo (mediation) | Theo README §7.2 | 2 |

---

## Hành vi "khó thấy" quyết định cảm giác YM

QA viết test case riêng cho từng mục:

1. Mất mạng mà không đăng xuất thì **chờ 45 giây** mới báo offline. Đổi 4G↔Wi-Fi không làm bạn bè nghe tiếng báo online/offline liên tục.
2. Bật "ẩn nick" thì phía bạn bè phải **giống hệt** người đăng xuất thật: không còn typing, không có "đã nhận" lộ thời gian thực, không có toast.
3. Stealth "hiện online với X" phải thắng ẩn nick toàn cục. "Luôn offline với Y" phải thắng mọi thứ.
4. BUZZ gửi lúc người kia offline vẫn hiện "BUZZ!!!" khi họ online lại, nhưng **không rung lại**.
5. Mã emoticon nằm trong URL thì không bị biến thành hình.
6. Tâm trạng mới hiện ở buddy list của bạn bè trong vòng 1 giây.
7. Cửa sổ chat rời trên desktop nhớ vị trí và kích thước cho từng người.

## Cố ý không clone

| Hạng mục | Lý do |
|---|---|
| Hình, âm thanh, tên, logo của Yahoo | IP (README §2) |
| SMS tới điện thoại, gọi ra số thường | Chi phí viễn thông; push đã thay thế |
| Liên thông MSN/Windows Live, Facebook chat | Các dịch vụ đó không còn hoặc không mở |
| Radio, panel tin tức/thời tiết, báo mail | Không còn giá trị năm 2026 |
| Nhận file từ bất kỳ ai không qua quét | Rủi ro bảo mật |
| Phòng chat không kiểm duyệt | Chính thứ đã giết phòng chat YM |
