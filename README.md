# LIIU Beauty – website

Website tĩnh cho LIIU Beauty (phun xăm thẩm mỹ), 453/58 Lê Văn Sỹ, P. Nhiêu Lộc, TP.HCM.

## Cấu trúc
- `index.html`: trang chủ (HTML + CSS inline, không cần build, không dùng JavaScript).
- `bai-viet/phun-may-giu-duoc-bao-lau.html`: bài viết "Phun mày giữ được bao lâu và cách chăm sóc".
- `bai-viet/kieng-gi-sau-phun-moi.html`: bài viết "Những điều cần tránh trong 7 ngày đầu sau phun môi".
- `images/`: logo, ảnh chủ tiệm, không gian, album, ảnh bìa video, bản đồ, ảnh bài viết (toàn bộ là ảnh của tiệm).

Giao diện co giãn theo màn hình (đã kiểm tra từ 300px đến 1440px, không cuộn ngang).

## Chạy thử trên máy
```bash
npx serve .
# hoặc
python3 -m http.server 8000
```

## Đưa lên mạng (go live)
Site tĩnh, deploy được lên bất kỳ dịch vụ static hosting nào:
- **Netlify**: kéo thả thư mục này vào https://app.netlify.com/drop
- **Vercel**: `npx vercel --prod` trong thư mục này
- **Cloudflare Pages / GitHub Pages**: đẩy thư mục lên một repo rồi bật Pages

Sau khi có tên miền, đổi các thẻ `og:image` (trong `index.html` và 2 file trong `bai-viet/`) thành URL tuyệt đối,
ví dụ `https://liiubeauty.vn/images/trang-linh.jpg`, để ảnh xem trước hiện đúng khi chia sẻ link lên Facebook/Zalo.

## Việc còn lại
- **Video**: 3 video ở phần "Video ngắn" và video WULOP đang mở sang Facebook. Khi có file .mp4 gốc, đặt vào thư mục `videos/` và đổi các thẻ `<a href="https://www.facebook.com/...">` thành thẻ `<video controls playsinline poster="images/...">`. (2 video đăng trên trang cá nhân không nhúng được bằng trình phát Facebook.)
- Phần giới thiệu ghi "từng tham dự kỳ thi quốc tế tại Thái Lan": cần xác nhận là "kỳ thi" hay "sự kiện".
- Giá dịch vụ đang để "Liên hệ".

## Liên kết ngoài
- Facebook: https://www.facebook.com/profile.php?id=61583358686761
- Instagram: https://www.instagram.com/liiubeauty.realisticbrows
- Zalo: https://zalo.me/0983325949
- Google Maps: tìm "LIIU Beauty 453/58 Lê Văn Sỹ"
