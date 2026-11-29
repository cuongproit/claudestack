# Kiểm kê tính năng — "100% Yahoo! Messenger"

> Đi kèm [README.md](./README.md) và [ARCHITECTURE.md](./ARCHITECTURE.md). Bản v0.2, 29/11/2026.
>
> **Cột Phase:**
> - **1** MVP (01–03/2027)
> - **2** Chat đầy đủ (04–06/2027)
> - **3** Voice/Video (06–07/2027)
> - **4** Tính năng mạng xã hội: phòng chat, bảng tin (08–10/2027, chờ giấy phép)
> - **5** Mở rộng sau launch
> - **✗** Không làm (có lý do)
>
> **Ký hiệu:**
> - 🆕 YM gốc không có, nhưng năm 2026 bắt buộc hoặc nên có.
> - 💜 Đặc sản hoài niệm, chỉ app này có.
> - ⚠︎ Chi tiết lịch sử chưa xác minh được, phải kiểm lại trước khi chốt spec.
>
> "Bản x.y" là phiên bản YM có tính năng đó. Nguồn ở README Phụ lục A–B.
>
> **Nguyên tắc chung:** mọi hình, âm thanh và tên tính năng thương hiệu đều là **sáng tác gốc** (README §2). Bảng này mô tả *hành vi*, không mô tả *asset*.

---

## Tổng quan theo phase

| Phase | Số hạng mục | Điểm nhấn |
|---|---|---|
| 1 | 51 | Nick, buddy list, presence, ẩn nick, stealth, chat 1:1 có BUZZ + emoticon, push, desktop Windows |
| 2 | 30 | Conference/nhóm, file, phông chat, sticker có tiếng, import archive, gợi ý bạn cũ, macOS |
| 3 | 4 | Gọi thoại, video, webcam kiểu YM, voice trong nhóm |
| 4 | 10 | Phòng chat công khai, voice room, bảng tin tâm trạng, kiểm duyệt, adapter VNeID |
| 5 | 13 | Mini-game, avatar toàn thân, nhạc đang nghe, widget website, E2EE, phòng do user tạo |
| ✗ | 7 | SMS, voicemail, gọi ra số thường, liên thông MSN/Facebook, radio, báo mail, panel tin tức |

---

## A. Tài khoản và đăng nhập

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| A1 | Nick là danh tính | Mọi người biết nhau qua nick, không qua số điện thoại | Handle duy nhất 3–32 ký tự `[a-z0-9._]`, không phân biệt hoa thường. Số điện thoại chỉ để xác thực, mặc định **không** dùng để tìm | 1 |
| A2 | 💜 Lấy lại nick Yahoo cũ | — | Xác minh qua OIDC Yahoo hoặc OTP email → giữ đúng nick + huy hiệu "Nick gốc" (ARCHITECTURE §6). Mở từ Phase 0 dưới dạng waitlist | 1 |
| A3 | Đăng ký tài khoản | Đăng ký ID mới | OTP số điện thoại (**bắt buộc**: NĐ 163/2024 yêu cầu xác thực từng người dùng) + mật khẩu; email tùy chọn. OTP qua Zalo ZNS, fallback SMS brandname (ARCHITECTURE §9) | 1 |
| A4 | Nhớ ID/mật khẩu, tự đăng nhập | Hai checkbox ở màn hình đăng nhập | Giữ nguyên trên desktop; mobile mặc định nhớ | 1 |
| A5 | Đăng nhập ẩn | Checkbox "đăng nhập ở chế độ ẩn" | Giữ nguyên | 1 |
| A6 | Bị thoát khi đăng nhập nơi khác | Mỗi tài khoản chỉ một phiên: đăng nhập máy khác thì máy cũ bị ngắt kèm thông báo. Từ bản 11 mới cho nhiều thiết bị cùng lúc | Mặc định **đa thiết bị**. Có tùy chọn vui "Chế độ 1 thiết bị kiểu 2008" | 2 |
| A7 | Profile | Tên, tuổi, giới tính, nơi ở, sở thích | Profile card: tên hiển thị, avatar, giới thiệu, "dùng nick từ năm…" (nếu là nick gốc). Trường nhạy cảm mặc định ẩn | 1 |
| A8 | Ảnh đại diện (display image) | Hiện ở buddy list và cửa sổ chat; tùy chọn có chia sẻ hay không | Ảnh tĩnh | 1 |
| A9 | Ảnh đại diện động | ⚠︎ Chưa rõ bản gốc có hỗ trợ | GIF/WebP, giới hạn dung lượng | 2 |
| A10 | Nhiều profile/alias trong một tài khoản | ⚠︎ Một tài khoản có thêm vài tên phụ | Không làm ở bản đầu | 5 |
| A11 | 🆕 Quên mật khẩu, 2FA, quản lý thiết bị, cảnh báo đăng nhập lạ | — | Bắt buộc, vì nick gốc là tài sản có giá | 1 |
| A12 | 🆕 Xóa tài khoản, tải dữ liệu của tôi | — | Theo Luật BVDLCN và yêu cầu của store | 1 |
| A13 | 🆕 Xác nhận đủ tuổi | — | Khai năm sinh khi đăng ký; phòng chat chỉ cho 18+ | 1 |
| A14 | 🆕 Adapter VNeID / xác thực điện tử | — | Bắt buộc cho tính năng mạng xã hội từ 01/07/2027 (README §6.2). Không thu ảnh CCCD | 4 |

## B. Danh sách bạn (buddy list)

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| B1 | Nhóm bạn | Nhóm mặc định + tự tạo, đổi tên, thu gọn/mở rộng, kéo thả; mời cả nhóm vào conference. Giới hạn 300 bạn, bản 8.0 nâng lên 1.000 | Giữ nguyên; giới hạn 2.000 bạn | 1 |
| B2 | Thêm bạn cần đồng ý | Lời mời kèm lời nhắn; bên kia đồng ý hoặc từ chối, từ chối cũng có thể kèm lời nhắn | Giữ nguyên + chống spam lời mời (rate limit, giới hạn tài khoản mới) | 1 |
| B3 | Ignore list | Người bị ignore không nhắn được, không thấy mình online | Tương đương block | 1 |
| B4 | **Stealth: ẩn/hiện với từng người** | Chuột phải vào một bạn, hoặc cả nhóm (từ bản 6.0): hiện online với người này, offline với người kia; lưu trên server. Đã xác nhận có lựa chọn "Appear Permanently Offline"; ⚠︎ tên các lựa chọn còn lại | Ba chế độ: hiện online / hiện offline / luôn offline, theo người hoặc theo nhóm (ARCHITECTURE §4.4) | 1 |
| B5 | Tùy chọn hiển thị | Danh sách gọn hoặc chi tiết (bản 9); nút chat/gọi nhanh khi rê chuột; ảnh to/nhỏ; hiện tâm trạng; sắp xếp; ⚠︎ ẩn bạn offline | Giữ nguyên | 1 |
| B6 | Tên gợi nhớ | Đổi tên hiển thị của bạn trong list của mình | Giữ nguyên | 1 |
| B7 | Ghi chú liên hệ | Sổ địa chỉ: điện thoại, email, ghi chú | Ghi chú riêng tư cho từng bạn | 2 |
| B8 | Tìm bạn | Tìm theo ID | Theo nick (rate limit). Theo số điện thoại chỉ khi người kia bật | 1 |
| B9 | Gửi danh sách bạn | "Send My Messenger List" (Ctrl+Shift+M) | Gửi danh thiếp một nick hoặc cả nhóm | 2 |
| B10 | 💜 Gợi ý bạn cũ | — | Từ archive `.dat` và file CSV xuất từ danh bạ Yahoo Mail; đối chiếu kiểu k-anonymity (ARCHITECTURE §7) | 2 |
| B11 | 💜 Mời bạn cũ qua email Yahoo | — | User tự bấm; mỗi người chỉ nhận 1 email; có link từ chối nhận (NĐ 91/2020, README §6.1) | 2 |

## C. Trạng thái và tâm trạng

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| C1 | Trạng thái dựng sẵn | Mã trạng thái trong protocol: Available, Be Right Back, Busy, Not at Home, Not at My Desk, Not in the Office, On the Phone, On Vacation, Stepped Out, Invisible (cộng Custom, Idle). ⚠︎ Menu bản 9–11 còn hiện những mục nào | Bản tiếng Việt tương đương: Sẵn sàng, Quay lại ngay, Bận, Không ở nhà, Không ở bàn, Không ở văn phòng, Đang nghe điện thoại, Đang đi nghỉ, Ra ngoài một lát. Icon gốc | 1 |
| C2 | Tâm trạng tự gõ | Dòng chữ hiện dưới nick trong buddy list của mọi người | Giữ nguyên, tối đa khoảng 100 ký tự | 1 |
| C3 | Cờ "bận" cho tâm trạng | Tâm trạng tự gõ đi kèm cờ bận/không bận (hiện icon bận) | Giữ nguyên | 1 |
| C4 | Nhớ tâm trạng đã dùng | Dropdown lịch sử tâm trạng | Giữ nguyên, đồng bộ giữa các thiết bị | 1 |
| C5 | **Ẩn nick** | Invisible: với người khác y hệt offline | Giữ nguyên. Lỗi lộ người đang ẩn là lỗi nghiêm trọng nhất | 1 |
| C6 | Idle tự động | Chuyển idle sau số phút user tự đặt; có tùy chọn ẩn thời gian idle | Desktop theo input; mobile theo background | 1 |
| C7 | Icon đang dùng mobile | ⚠︎ Biểu tượng điện thoại cạnh nick | Giữ nguyên | 1 |
| C8 | Báo bạn online/offline | Âm thanh + toast | Bật/tắt cho từng bạn | 1 |
| C9 | Tâm trạng kèm link | ⚠︎ | Link có preview an toàn | 2 |
| C10 | 💜 Bảng tin tâm trạng | Yahoo! 360° (bản 7), tab "Updates" (bản 10), Pulse (bản 11) | Dòng thời gian tâm trạng của bạn bè; thả tim, bình luận. **Có thể bị coi là mạng xã hội, nên để Phase 4 chờ giấy phép** (README §6.3) | 4 |
| C11 | Bài hát đang nghe | YM được ghi nhận là IM lớn đầu tiên có trạng thái nhạc; có radio LAUNCHcast (bản 6) | Kết nối Spotify / YouTube Music nếu API cho phép | 5 |

## D. Chat 1:1

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| D1 | Cửa sổ chat | Mỗi người một cửa sổ rời; nhấp nháy taskbar khi có tin | Desktop: cửa sổ rời. Mobile: màn hình chat | 1 |
| D2 | Gộp tab hội thoại | Bản Vista (12/2007) có tab; client Windows chính chỉ có từ bản 11.5 (11/2011) | Desktop: bật/tắt gộp tab | 2 |
| D3 | Định dạng cơ bản | Đậm, nghiêng, gạch chân, màu chữ | Giữ nguyên | 1 |
| D4 | Font và cỡ chữ | Chọn font, cỡ chữ cho tin gửi đi | Font trong allowlist | 2 |
| D5 | Chữ chuyển màu | Thẻ `<FADE>` (chuyển màu) và `<ALT>` (màu xen kẽ), tức "chữ 7 màu" | Span `fade`/`alt` (ARCHITECTURE §4.6) | 2 |
| D6 | Emoticon chuẩn | Bản 5.5 có 35 hình trong menu; cộng mọi phiên bản khoảng 119 hình | Bộ gốc 60 hình ở Phase 1, khoảng 100 hình ở Phase 2 | 1 |
| D7 | Emoticon ẩn | Bản 5.5 có 25 hình ẩn: không có trong menu, phải gõ mã mới hiện | Bộ ẩn gốc 20 hình ở Phase 1 | 1 |
| D8 | 💜 "Săn emoticon ẩn" | — | Gamification: nhận huy hiệu khi tìm ra mã ẩn | 2 |
| D9 | **BUZZ!!!** | Ctrl+G; rung cửa sổ người nhận + âm thanh. ⚠︎ Giới hạn tần suất (một diễn đàn nói khoảng 13 giây/lần) | Giữ nguyên, kể cả phím tắt. Mobile: rung máy + rung màn hình. Rate limit theo hội thoại; lưu như một tin để người offline vẫn thấy | 1 |
| D10 | Đang gõ… | Gói tin "bắt đầu gõ / dừng gõ" | Giữ nguyên | 1 |
| D11 | Tin nhắn offline | Nhận khi đăng nhập lần sau | Sync theo seq + push | 1 |
| D12 | Hiện giờ gửi | Bật/tắt timestamp | Giữ nguyên | 1 |
| D13 | Nhắn người ngoài list | Được, trừ khi bật "Ignore anyone who is not on my Messenger List" | 🆕 Người lạ vào hộp "Tin nhắn chờ"; có tùy chọn chặn hẳn (L1) | 1 |
| D14 | Gửi ảnh | Bản 7: kéo thả ảnh để trình chiếu cho bạn xem; bản 9: xem ảnh ngay trong cửa sổ chat | Gửi nhiều ảnh, thumbnail, xem toàn màn hình | 1 |
| D15 | 🆕 Sync đa thiết bị | Bản cổ điển chỉ một phiên (xem A6) | Bắt buộc | 1 |
| D16 | 🆕 Thu hồi tin | App 2015: thu hồi ở cả hai phía | Giữ | 2 |
| D17 | 🆕 Trả lời/trích dẫn, thả cảm xúc | App 2015 có "like" | Giữ | 2 |
| D18 | 🆕 Tin nhắn thoại | — | Người VN dùng nhiều; thay luôn voicemail cũ | 2 |
| D19 | "Đã xem" | YM cổ điển không có; app mới chỉ thêm vào 01/2017 | **Mặc định tắt**, có đi có lại | 2 |
| D20 | Xem nội dung ngay trong chat | Bản 9: xem YouTube, bản đồ, ảnh ngay trong cửa sổ chat | Link preview an toàn (chặn link độc hại), phát video nhúng | 2 |
| D21 | GIF/sticker search | App 2015: tìm GIF (Tumblr) | — | 5 |

## E. "Đồ chơi"

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| E1 | Phông chat (thay IMVironments) | Có từ bản 5.0; mình và bạn chat **cùng thấy** phông | Phông gốc; là thuộc tính của hội thoại | 2 |
| E2 | Phông chat tương tác | ⚠︎ Có phông cho vẽ chung, chơi trò nhỏ | Bảng vẽ chung | 5 |
| E3 | Sticker có tiếng (thay Audibles) | Bản 6.0 (2004): hoạt hình ngắn có tiếng nói | Lottie + audio, mascot gốc | 2 |
| E4 | Avatar toàn thân (thay Yahoo! Avatars) | Bản 6.0 (2004): nhân vật tùy biến quần áo, phụ kiện, nền | Avatar creator + vật phẩm IAP | 5 |
| E5 | 🆕 Hiệu ứng BUZZ đặc biệt | — | IAP hoặc rewarded | 5 |

## F. File và chia sẻ

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| F1 | Gửi file | Có từ bản 5.0. Giới hạn 100 MB, bản 8.0 nâng lên 1 GB, bản 9 lên 2 GB (nguồn mâu thuẫn). ⚠︎ Bên nhận chấp nhận/từ chối | Free 100 MB, Plus 2 GB; quét virus; desktop có hộp chấp nhận/từ chối kiểu retro | 2 |
| F2 | Xem ảnh cùng nhau | Bản 7: trình chiếu ảnh cho bạn xem đồng bộ | "Xem album cùng nhau" | 5 |
| F3 | SMS tới điện thoại | Bản 5.5 có chat tới mobile ⚠︎ (qua SMS) | ✗ Thay bằng push | ✗ |
| F4 | Voicemail | Bản 7 có hộp thư thoại | ✗ Thay bằng tin nhắn thoại (D18) | ✗ |

## G. Conference và nhóm

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| G1 | Conference nhanh | Chủ conference mời bạn (mời được cả nhóm), chọn có cho voice hay không; cuộc chat chỉ tạm thời | Giữ kiểu tạm thời | 2 |
| G2 | 🆕 Nhóm bền vững | — | Tối đa 200 người, có admin, có lịch sử | 2 |
| G3 | Voice trong conference/nhóm | Chủ conference bật/tắt voice | LiveKit | 3 |

## H. Phòng chat (tính năng mạng xã hội: chờ giấy phép)

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| H1 | Danh mục và phòng đánh số | Danh mục → phòng → các "lobby" đánh số; mỗi lobby hiện số người, số người đang voice, số webcam. ⚠︎ Sức chứa tối đa | Khu vực / Chủ đề / 18+; tự mở số mới khi đầy; hiện số người và số người đang nói | 4 |
| H2 | Danh sách người trong phòng | Cột người dùng bên phải | Giữ nguyên | 4 |
| H3 | Voice trong phòng | Biểu tượng voice trong phòng. ⚠︎ Chế độ bấm để nói / rảnh tay | LiveKit; hàng chờ phát biểu cho phòng đông | 4 |
| H4 | Mời bạn vào phòng | | Giữ nguyên | 4 |
| H5 | Ignore trong phòng | | Giữ nguyên | 4 |
| H6 | Người vào sau không thấy lịch sử | | Giữ nguyên. Server chỉ lưu log cho moderation, có thời hạn | 4 |
| H7 | 🆕 Kiểm duyệt | YM: CAPTCHA từ 08/2007 nhưng bot vẫn thường đông hơn người; Yahoo phải liên tục xáo giao thức đăng nhập để chặn bot; từ 10/2005 phòng chỉ cho 18+; đóng toàn bộ phòng công khai ngày 14/12/2012 | **Điều kiện bắt buộc** trước khi mở (ARCHITECTURE §4.10), cộng giấy phép mạng xã hội | 4 |
| H8 | Phòng do user tạo | Yahoo tắt tính năng này 06/2005, sau một phóng sự truyền hình và việc nhà quảng cáo rút đi | Chỉ mở khi có chủ phòng đã xác minh + kiểm duyệt | 5 |

## I. Voice và webcam

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| I1 | Gọi thoại máy-máy | Có từ 1999 (kiểu bấm để nói); gọi 2 chiều liên tục từ bản 7.0 (2005) | VoIP 1:1; CallKit / ConnectionService | 3 |
| I2 | **Webcam kiểu YM** | Có từ 06/2001, một chiều. Chủ webcam chọn: cho mọi người xem / chỉ một nhóm / hỏi từng lần; có thể chủ động mời người xem | Giữ nguyên nhưng **chỉ giữa bạn bè**; bỏ lựa chọn "mọi người" | 3 |
| I3 | Video call hai chiều | Từ bản 10 (2009), toàn màn hình | Giữ | 3 |
| I4 | Gọi ra số điện thoại thường | Bản 7.5 (2006) "Phone Out / Phone In"; từ 2008 do Jajah vận hành | ✗ Chi phí viễn thông, không phải giá trị cốt lõi | ✗ |

## J. Thông báo, âm thanh, khay hệ thống

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| J1 | Âm thanh theo sự kiện | Âm riêng cho từng sự kiện: bạn online/offline, tin mới, BUZZ, lời mời, cuộc gọi… ⚠︎ danh sách đầy đủ | **Bộ âm thanh gốc**; bật/tắt và đổi âm cho từng sự kiện | 1 |
| J2 | Toast góc màn hình | Thông báo trượt lên ở góc phải dưới | Desktop | 1 |
| J3 | Icon khay theo trạng thái | Màu icon đổi theo trạng thái; menu nhanh | Desktop | 1 |
| J4 | 🆕 Push mobile | — | FCM / APNs | 1 |
| J5 | Báo mail mới | Cảnh báo Yahoo Mail (trong cài đặt "Alerts & Sounds") | ✗ Không có mail | ✗ |

## K. Lưu trữ và lịch sử

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| K1 | Lưu lịch sử | Mỗi bạn một file `.dat` trên máy, xáo trộn nhẹ bằng ID; bản 11 thêm lưu trên server | Cloud sync + cache trên máy; tắt được lưu trên máy | 1 |
| K2 | Trình xem lịch sử | Duyệt theo bạn, theo ngày | Giữ nguyên | 2 |
| K3 | Xuất lịch sử | | HTML / TXT | 2 |
| K4 | Tìm trong lịch sử | | Full-text search trên máy | 2 |
| K5 | 💜 Import archive YM cũ (`.dat`) | — | Chỉ trên desktop; gồm cả thư mục `Conferences` và `Mobile Messages` (ARCHITECTURE §7) | 2 |
| K6 | 💜 "Ngày này năm xưa" | — | Chạy trên máy, từ archive đã import | 2 |

## L. Riêng tư và cài đặt

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| L1 | Chỉ nhận tin từ người trong list | "Ignore anyone who is not on my Messenger List" | Giữ nguyên | 1 |
| L2 | Tắt lưu lịch sử | | Giữ nguyên | 1 |
| L3 | 🆕 Report và block | — | **Bắt buộc** theo chính sách UGC của Google Play và App Store: report và block cả nội dung lẫn người dùng | 1 |
| L4 | 🆕 Ai tìm được tôi bằng số điện thoại | — | Mặc định tắt | 1 |
| L5 | 🆕 Tin nhắn tự hủy | — | | 5 |
| L6 | 🆕 Chat bí mật (E2EE) | — | MLS / OpenMLS, chờ ý kiến luật sư (ARCHITECTURE §8) | 5 |

## M. Tùy biến giao diện

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| M1 | 💜 Chế độ Retro / Hiện đại | — | Hai lớp hiển thị trên cùng một dữ liệu | 1 |
| M2 | Font/màu mặc định khi chat | Cài đặt mặc định cho tin gửi đi | Giữ nguyên | 1 |
| M3 | Skin/theme | Có từ bản 9 | Skin retro gốc nhiều màu + dark mode; một phần là IAP | 2 |
| M4 | Cửa sổ luôn nằm trên | | Desktop | 2 |

## N. Tích hợp và mở rộng

| # | Tính năng | Hành vi gốc cần giữ | Cách làm năm 2026 | Phase |
|---|---|---|---|---|
| N1 | Mời chơi game trong chat | Từ bản 6.0: mời chơi game 2 người ngay từ cửa sổ chat; bản 11 có game Zynga; gỡ hẳn 18/04/2014 | Mini-game gốc: cờ caro, cờ vua, oẳn tù tì | 5 |
| N2 | Blog / updates | Yahoo! 360° (bản 7), Updates (bản 10), Pulse (bản 11) | Thay bằng Bảng tin tâm trạng (C10) | 4 |
| N3 | Plugins | Bản 8.0: SDK plug-in, hơn 180 plug-in | Nền tảng bot / mini-app sau này | 5 |
| N4 | 💜 Widget trạng thái cho website | Ảnh trạng thái `opi.yahoo.com` kèm link mở chat; Pingbox (widget để khách trên website nhắn tin, đóng 12/2012). ⚠︎ Mức độ phổ biến ở shop VN | Widget nhúng + chat qua web, không cần cài app | 5 |
| N5 | Radio | LAUNCHcast (bản 6) | ✗ (xem C11) | ✗ |
| N6 | Liên thông IM khác | Windows Live Messenger (2006–12/2012), Facebook chat (bản 11) | ✗ | ✗ |
| N7 | Panel tin tức / thời tiết | Tab Insider: tin tức, thời tiết, chứng khoán, lịch | ✗ | ✗ |

## O. Hệ thống và vận hành 🆕

| # | Tính năng | Ghi chú | Phase |
|---|---|---|---|
| O1 | Admin console | Tra cứu user, khóa tài khoản, xử lý report, thống kê | 1 |
| O2 | Hàng đợi moderation + AI triage | Cơ bản ở Phase 1; đầy đủ cho phòng chat ở Phase 4 | 1 |
| O3 | Analytics, feature flag, remote config | Event `activated` (≥ 3 bạn trong 72h) phải có từ ngày đầu | 1 |
| O4 | Auto-update desktop, crash reporting | | 1 |
| O5 | IAP + entitlement | Xác thực hóa đơn phía server | 2 |
| O6 | Quảng cáo (mediation) | Theo README §7.2 | 2 |

---

## Hành vi "khó thấy" quyết định cảm giác YM

QA viết test case riêng cho từng mục:

1. Mất mạng mà không đăng xuất thì **chờ 45 giây** mới báo offline. Đổi 4G↔Wi-Fi không làm bạn bè nghe tiếng báo online/offline liên tục.
2. Bật ẩn nick thì phía bạn bè phải **giống hệt** người đăng xuất thật: không còn typing, không có "đã nhận" lộ thời gian thực, không có toast.
3. Stealth "hiện online với X" phải thắng ẩn nick toàn cục. "Luôn offline với Y" phải thắng mọi thứ.
4. BUZZ gửi lúc người kia offline vẫn hiện "BUZZ!!!" khi họ online lại, nhưng **không rung lại**.
5. Mã emoticon nằm trong URL thì không bị biến thành hình.
6. Tâm trạng mới hiện ở buddy list của bạn bè trong vòng 1 giây.
7. Cửa sổ chat rời trên desktop nhớ vị trí và kích thước cho từng người.
8. Ctrl+G là BUZZ; Enter là gửi.

## Cố ý không clone

| Hạng mục | Lý do |
|---|---|
| Hình, âm thanh, tên, logo của Yahoo | IP (README §2) |
| SMS tới điện thoại, voicemail, gọi ra số thường | Chi phí viễn thông; push và tin nhắn thoại đã thay thế |
| Liên thông MSN/Windows Live, Facebook chat | Các dịch vụ đó không còn hoặc không mở |
| Radio, panel tin tức/thời tiết, báo mail | Không còn giá trị năm 2026 |
| Nhận file từ bất kỳ ai mà không quét | Rủi ro bảo mật |
| Phòng chat không kiểm duyệt | Chính thứ đã giết phòng chat YM |
| Patch client YM cũ để kết nối server mới | Vi phạm bản quyền phần mềm. Các dự án cộng đồng như Escargot cũng chỉ chạy được client bản 5–6 |
