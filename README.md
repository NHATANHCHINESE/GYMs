# Liftly — Bản tĩnh kéo thả lên GitHub Pages (PWA)

Thư mục này chứa bản đóng gói sẵn của **Liftly** để đưa nhanh lên **GitHub Pages** (hỗ trợ HTTPS & cài đặt PWA lên màn hình chính iPhone).

## Cách đưa lên GitHub nhanh nhất (Kéo thả trên Web, không cần gõ lệnh)
1. Tạo một Repository mới trên GitHub (ví dụ: `liftly`).
2. Bấm **uploading an existing file** và kéo toàn bộ các tệp trong thư mục này (`index.html`, `manifest.json`, `sw.js`, `apple-touch-icon.png`, `icon-192x192.png`, `icon-512x512.png`, `.nojekyll`) vào rồi bấm **Commit changes**.
3. Vào **Settings → Pages** của Repository:
   - Mục **Source**: chọn `Deploy from a branch`.
   - Mục **Branch**: chọn `main` và thư mục `/(root)` → bấm **Save**.
4. Chờ khoảng 30–60 giây, mở đường link `https://<ten-tai-khoan>.github.io/liftly/` trên Safari iPhone → bấm **Chia sẻ → Thêm vào MH chính** để sử dụng như ứng dụng gốc!
