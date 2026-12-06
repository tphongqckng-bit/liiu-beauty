# LIIU Beauty – website (bàn giao cho Claude Code)

Website giới thiệu tiệm **LIIU Beauty – Phun xăm thẩm mỹ** của chị **Trang Linh** (Nguyễn Doãn Trang Linh).
Dự án được làm trong Claude chat, sau đó chuyển sang Claude Code để làm tiếp. File này là toàn bộ bối cảnh cần biết.

- **Website đang chạy:** https://tphongqckng-bit.github.io/liiu-beauty/
- **Repo:** https://github.com/tphongqckng-bit/liiu-beauty (tài khoản GitHub `tphongqckng-bit`)
- **Hosting:** GitHub Pages, nhánh `main`, thư mục gốc `/`. Push lên `main` → 1–2 phút sau site tự cập nhật.
- **Không đụng vào** repo `tphongqckng-bit/tphongqckng-bit.github.io` (site cá nhân có sẵn của chủ tài khoản).
- Người dùng giao tiếp bằng **tiếng Việt**, không chuyên kỹ thuật: trả lời bằng tiếng Việt, ngắn gọn, giải thích dễ hiểu.

---

## 1. Quy tắc làm việc (bắt buộc)

1. **Mỗi lần sửa = một version mới, không ghi đè bản cũ.** Người dùng yêu cầu rõ để luôn quay lại được.
   - Commit lên `main`, rồi lưu thêm một nhánh `version-N` trỏ đúng commit đó:
     `git push origin main` và `git push origin HEAD:refs/heads/version-N`
   - Các version hiện có: `version-1` → `version-7` (xem mục 6). **Version tiếp theo là `version-8`.**
   - Báo người dùng: version mới là số mấy, khác bản trước ở đâu.
   - Quay lại bản cũ: đưa nội dung của `version-N` về `main` bằng một commit mới (không xóa lịch sử), hoặc đổi Branch trong Settings → Pages.
   - (Trong phiên Claude chat, proxy không cho push tag nên dùng nhánh thay cho tag. Ở Claude Code có thể dùng thêm tag nếu muốn, nhưng vẫn giữ nhánh `version-N` cho thống nhất.)
2. **Kiểm tra responsive trước khi push:** không được có thanh cuộn ngang ở các khổ 300, 320, 360, 375, 390, 414, 768, 1024, 1440px. Người dùng xem trên điện thoại nhiều và từng phàn nàn trang bị kéo qua lại.
   - Lưới luôn viết dạng `repeat(auto-fit, minmax(min(NNNpx, 100%), 1fr))`, không dùng `minmax(NNNpx, 1fr)` trần.
   - Đã có `*{box-sizing:border-box}` và `body{overflow-x:hidden}` trong `<head>`.
3. **Sau khi push, mở trang thật để kiểm tra** (ảnh tải đủ, không tràn ngang, link/nút chạy). Nhắc người dùng tải lại trang hoặc mở tab ẩn danh nếu chưa thấy thay đổi.
4. **Không lấy ảnh trên mạng** gắn vào site (bản quyền). Chỉ dùng ảnh của tiệm (người dùng gửi hoặc từ fanpage của tiệm).
5. **Không bịa thông tin** (giá, giải thưởng, chính sách). Thiếu thì để placeholder và hỏi người dùng.
6. Nội dung y khoa/chăm sóc trong bài viết: giữ ghi chú "mang tính tham khảo, làm theo hướng dẫn chuyên viên".

## 2. Cấu trúc & kỹ thuật

```
index.html                         Trang chủ (từ version-7: làm lại bằng skill Scroll Craft; CSS trong <style>, JS cuối trang)
engine/scrollcraft.js, .css        Bộ máy cuộn Scroll Craft (MIT, LICENSE.txt). KHÔNG sửa; chỉ đổi token màu/font trong index.html
images/v7/                         Ảnh cắt từ album chân mày (trước/sau) cho hiệu ứng ở phần Chân mày
bai-viet/phun-may-giu-duoc-bao-lau.html
bai-viet/kieng-gi-sau-phun-moi.html
images/                            Toàn bộ ảnh (logo, chủ tiệm, không gian, album, ảnh bìa video, bản đồ, bài viết)
videos/noi-mi-ket-qua.mp4          Video nối mi (720×1280, ~2,5MB, đã +faststart)
README.md                          Hướng dẫn ngắn
CLAUDE.md                          File này
```

- Site tĩnh thuần, **không build step**, không framework. Sửa trực tiếp HTML.
- Style gần như toàn bộ là `style="..."` inline. CSS chung nằm trong `<style>` ở `<head>`.
- Font: Google Fonts **Be Vietnam Pro** (300/400/500/700).
- Màu:
  | Vai trò | Mã |
  |---|---|
  | Nền | `#131112` |
  | Chữ chính | `#F3EEEB` |
  | Màu nhấn (hồng phấn đúng màu logo) | `#F48FA4` |
  | Chữ phụ | `#B9AFAB`, `#8C8280` |
  | Đường kẻ / khối tối | `#2E2A2B`, `#241F20` |
  | Nền sáng (phần Album) | `#F3EEEB` + ảnh nền `#DDD3CE` |
- Logo: `images/logo.png` (bản cho nền tối, chữ BEAUTY màu sáng), `images/logo-sang.png` (màu gốc, dùng làm favicon).
- Thẻ `og:image` đang dùng URL tuyệt đối `https://tphongqckng-bit.github.io/liiu-beauty/images/...`. **Khi gắn tên miền riêng phải đổi lại** ở cả 3 file HTML.

### Thứ tự các phần trên trang chủ (từ version-7)
Trang dạng "phòng trưng bày": mỗi phần là một hiện vật có nhãn (Tên / Loại / Chi tiết). Thanh trên cùng là mục lục hiện vật.
1. `#nguoi-lam` Hero: "Đẹp tự nhiên. Tinh tế từng nét.", 3 lớp ảnh trượt lệch nhịp (parallax) + nhãn chị Trang Linh
2. `#dich-vu` Bảy dịch vụ (thời gian, giá thật)
3. `#chan-may` ĐIỂM NHẤN: ghim màn hình, cuộn tới đâu canvas vẽ từng sợi mày tới đó để lộ ảnh "sau" đè lên ảnh "trước". Code trong script cuối trang (canvas `#sig`). Không JS / giảm chuyển động: hiện 2 ảnh tĩnh `.peak__static`
4. `#bo-suu-tap` Bộ sưu tập kéo ngang: Xăm môi, Xóa mày cũ, Nối mi, Video nối mi (nút mở hộp video), Tốt nghiệp, Bylips – Pen, WULOP 2025
5. `#khong-gian` Không gian tiệm (ảnh lớn lộ ra bằng một đường gạt)
6. `#lien-he` Tấm nhãn đặt lịch: địa chỉ, SĐT/Zalo, email, giờ, các nút, bản đồ, 2 bài viết, footer
- Người dùng bật "giảm chuyển động": script đổi độ dài phần ghim (`#chan-may`, `#bo-suu-tap`) xuống 1.3 trước khi mount.
- Hồ sơ thiết kế (BRIEF, PLAN, ảnh kiểm tra) nằm ngoài repo: `../scrollcraft/builds/liiu-v7/`.

### Thứ tự các phần cũ (version-1 → version-6, để tham khảo)
1. Header: logo, menu (Dịch vụ, Không gian, Album, Video, Bài viết, Liên hệ), nút "Đặt lịch online"
2. Hero: "Đẹp tự nhiên. Tinh tế từng nét." + nút đặt lịch
3. Người sáng lập: ảnh chân dung đen trắng, giới thiệu chị Trang Linh, "2 năm kinh nghiệm", "Thái Lan"
4. `#thanh-tuu` Hành trình & thành tựu: chứng chỉ Tú Nguyễn Academy, Bylips – Pen, WULOP Thailand 2025, ảnh tốt nghiệp
5. `#dich-vu` Dịch vụ: 7 dòng (xem mục 3), mỗi dòng có giá + link "Đặt lịch"
6. `#khong-gian` Không gian tiệm: 3 ảnh
7. `#album` Album trước & sau: 4 ảnh
8. `#video` Video ngắn: 4 ô ảnh bìa 9:16
9. `#tin-tuc` Bài viết: 2 bài
10. `#lien-he` Liên hệ & đặt lịch (nền hồng): địa chỉ, SĐT, email, giờ mở cửa, nút Đặt lịch online / Gọi ngay / Zalo / Facebook / Instagram, bản đồ (ảnh, bấm mở Google Maps)
11. Footer

### Video
- Ô đầu tiên "Kết quả nối mi" là `<button data-video="videos/...mp4">`. Bấm vào mở `<dialog id="video-box">` phát video **đúng tỉ lệ gốc**, lớn tối đa theo màn hình (`max-width: calc(100vw - 32px); max-height: calc(100vh - 100px)`), tự phát, đóng bằng ×, bấm nền, hoặc Esc (đóng thì dừng video). Script nằm cuối `index.html`.
- Người dùng muốn: **ảnh bìa nhỏ như các video khác; bấm vào mới hiện đúng kích thước video**. Thêm video mới thì làm y hệt: thêm file vào `videos/`, ảnh bìa vào `images/`, một `<button data-video=...>`.
- 3 ô còn lại (Chân mày sợi tả thực, Xăm môi, Nối mi) vẫn là link mở Facebook vì chưa có file gốc.

## 3. Thông tin tiệm (đã xác nhận với người dùng)

- **Tên:** LIIU Beauty – Phun xăm thẩm mỹ
- **Chủ tiệm / chuyên viên:** chị Trang Linh (Nguyễn Doãn Trang Linh)
- **Địa chỉ:** 453/58 Lê Văn Sỹ, **P. Nhiêu Lộc**, TP.HCM (người dùng yêu cầu dùng phường Nhiêu Lộc, không ghi P.12 / Q.3)
- **Điện thoại / Zalo:** 098 332 59 49 (Linh) — `tel:0983325949`, `https://zalo.me/0983325949`
  - **Không** đưa số thứ hai của Loan (người dùng đã yêu cầu bỏ).
- **Email:** liiubeauty.realisticbrows@gmail.com
- **Facebook fanpage:** https://www.facebook.com/profile.php?id=61583358686761
- **Instagram:** https://www.instagram.com/liiubeauty.realisticbrows
- **Giờ mở cửa:** 09:00 – 18:00, Thứ 2 – Chủ nhật
- **Đặt lịch online:** https://calendar.app.google/KLJ7TQnn7QG9tqvp9 (Google Calendar appointment schedule, bản miễn phí = 1 trang đặt lịch; lịch tự cập nhật, không cần sửa site. Link chỉ đổi nếu xóa/tạo lại trang đặt lịch.)
- **Google Maps:** link tìm "LIIU Beauty 453/58 Lê Văn Sỹ"

### Dịch vụ (đúng 7 mục, theo thứ tự)
| # | Dịch vụ | Thời gian | Giá |
|---|---|---|---|
| 01 | Phun mày ombre | – | Liên hệ |
| 02 | Chân mày sợi tả thực (hairstroke) – thế mạnh của chị Linh | ~2,5 tiếng | Liên hệ |
| 03 | Xăm môi (Bylips) – thế mạnh của chị Linh | ~2 tiếng | Liên hệ |
| 04 | Khử thâm môi | – | Liên hệ |
| 05 | Xóa xăm & xóa chân mày cũ | – | Liên hệ |
| 06 | Nối mi (classic, volume 2D–8D, mi thiết kế Katun/Anime/sole) | – | Classic **250.000đ**; loại khác Liên hệ |
| 07 | Uốn mi | – | Liên hệ |

- **Đã bỏ theo yêu cầu:** Mini tattoo, Trang điểm dự tiệc, Phun mí, khối "Dặm lại miễn phí & bảo hành". Bài viết cũng không còn hứa "dặm lại miễn phí".
- Fanpage **không có bảng giá** cho phun xăm/nối mi (chỉ có giá trang điểm, nay đã bỏ). Không tự điền giá.

### Thành tựu chị Trang Linh
- Tốt nghiệp khóa **chân mày sợi tả thực** tại **Tú Nguyễn Academy** (thầy Tú Nguyễn, cô Nguyễn Kim Yến dẫn dắt). Tên khóa chính xác chưa đọc được trên chứng chỉ.
- Hoàn thành **khóa nâng cao Bylips – Pen** (xăm môi), Master Nguyễn Kim Yến cấp.
- Tham dự **WULOP Thailand & Grand PMU Asia 2025** tại Bangkok (06/2025). Video: https://www.facebook.com/1836256361/videos/a.10222419063145501/1899917097524569
- 2 năm kinh nghiệm.

## 4. Việc còn dang dở (TODO)

1. **Video chân mày & xăm môi:** chờ người dùng gửi file .mp4 gốc. Hai video này đăng trên Facebook **cá nhân** của chị Linh nên **không nhúng được** bằng trình phát Facebook (báo "Unavailable"). Có file thì làm giống ô "Kết quả nối mi". Lưu ý nhạc nền bản quyền (gợi ý tắt tiếng hoặc dùng bản không nhạc).
   - Video "Nối mi" (Reel trên fanpage, https://www.facebook.com/reel/2200590337155278/) **có** nhúng được, nhưng đang trùng chủ đề với video nối mi mới — hỏi người dùng có muốn bỏ.
2. **"Kỳ thi" hay "sự kiện":** phần Người sáng lập ghi "từng tham dự kỳ thi quốc tế tại Thái Lan", nhưng bài đăng gốc chỉ nói đi giao lưu/học hỏi. **Chưa được xác nhận** — hỏi lại, nếu không thi/không đạt giải thì sửa thành "sự kiện".
3. **Tên miền riêng** (vd. `liiubeauty.vn`): khi người dùng mua, gắn vào GitHub Pages và đổi `og:image` sang tên miền mới.
4. **Giá dịch vụ:** mới có giá nối mi classic (250.000đ, người dùng cung cấp 05/12/2026); các mục khác vẫn "Liên hệ", cập nhật khi người dùng đưa giá.
5. (Tùy chọn) Cân nhắc **Cloudflare Pages / Netlify** thay GitHub Pages: điều khoản GitHub Pages không dành cho site phục vụ giao dịch thương mại (site này chỉ giới thiệu nên rủi ro thấp) và gói free bắt buộc repo public.

## 5. Lưu ý kỹ thuật đã biết

- Nhiều ảnh lấy từ Facebook bằng cách chụp màn hình nên chỉ rộng ~480–600px (album, ảnh bìa video, khung WULOP ~336px). Có ảnh gốc thì thay cho nét hơn.
- Bản thiết kế gốc (Claude Design canvas) và các trang xem trước trên claude.ai **không còn đồng bộ** với repo. **Repo này là bản chính thức duy nhất.**
- Trang đặt lịch Google: người dùng thấy bảng mời mua Google One khi bấm tạo thêm trang đặt lịch — không cần mua, bản miễn phí đủ dùng.

## 6. Lịch sử version

| Nhánh | Nội dung |
|---|---|
| `version-1` | Bản go live đầu tiên (còn khối "Dặm lại miễn phí & bảo hành") |
| `version-2` | Bỏ "Dặm lại miễn phí & bảo hành" (+ bỏ chữ "miễn phí" trong bài viết chân mày) |
| `version-3` | Thêm video nối mi phát ngay trên trang (dạng khung lớn) |
| `version-4` | Video nối mi thành ảnh bìa nhỏ như các video khác; bấm vào mở hộp xem đúng kích thước video |
| `version-5` | Thêm file bàn giao này (CLAUDE.md), cập nhật README — giao diện không đổi |
| `version-6` | Thêm giá nối mi classic 250.000đ (loại khác vẫn Liên hệ). Lần đầu làm qua pull request (nhánh `them-gia`) |
| `version-7` | Làm lại toàn bộ trang chủ bằng skill Scroll Craft: dạng phòng trưng bày, hero 3 lớp ảnh, phần chân mày "vẽ từng sợi" theo cuộn, bộ sưu tập kéo ngang. Nội dung/giá/liên hệ giữ nguyên (nhánh `lam-lai-v7`) |
