# Huy Website – GitHub Pages

Trang đã sẵn sàng deploy lên GitHub Pages.

## Cấu trúc
- `index.html` — trang chủ
- `media/` — chứa video/ảnh: **đặt video tại `media/Bai1.mp4` và ảnh đại diện tại `media/avatar.jpg`**
- `favicon.svg` — favicon (có thể thay bằng PNG/ICO nếu thích)
- `CNAME` (tuỳ chọn) — nếu bạn dùng domain riêng, sửa nội dung file thành domain của bạn, ví dụ `www.minhhuy.vn`

## Deploy bằng GitHub Pages (kéo-thả)
1. Tạo repo (ví dụ: `huy-website`) trên GitHub.
2. Upload **toàn bộ** file/thư mục trong thư mục này (bao gồm `index.html` và `media/`).  
3. Vào **Settings → Pages** → Build and deployment: chọn **Deploy from a branch**.  
4. Branch: `main` — Folder: `/ (root)` → **Save**.  
5. Đợi GitHub build xong, site sẽ có link: `https://<username>.github.io/huy-website/`

## Thay đổi liên kết mạng xã hội
Trong `index.html`, tìm phần `<!-- SOCIAL LINKS -->` và sửa các href:
- Facebook: `https://facebook.com/your.profile`
- Zalo: `https://zalo.me/yourid`
- Email: sẽ dùng `mailto:huytran2808.vn@gmail.com` (bạn có thể thay bằng email khác)

> Tip: muốn thay favicon, chỉ cần thay nội dung file `favicon.svg` hoặc thêm `favicon.png` (32x32) rồi thêm:
> ```html
> <link rel="icon" href="favicon.png" type="image/png" />
> ```
