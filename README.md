# ⚡ Bluesia.net

Landing page xanh mướt của **Bluesia Investment Group** — nhanh, nhẹ và chạy bằng năng lượng tái tạo (gần như vậy 😄).

> ⚠️ **Trạng thái hiện tại:** Trang chủ đang tạm thời hiển thị thông báo bảo trì. Trang này dùng `MaintenanceLayout.astro` + `MaintenancePage.astro` + `maintenance.css`, được chặn index qua `robots.txt`, `_headers` và meta `noindex`. Code landing gốc vẫn còn nguyên trong `BaseLayout.astro`, `LandingPage.astro`, `variables.css`, `base.css`, `main.css` và `main.js` để khôi phục nhanh.
>
> Để đưa landing page lên lại: đổi `src/pages/index.astro` như bản gốc trong lịch sử Git (dùng `BaseLayout` + `LandingPage`), rồi khôi phục `robots.txt` / `sitemap.xml` / `_headers` nếu cần.

## 🧰 Có gì bên trong?

- 🚀 Astro static site
- 🎨 Vanilla CSS + JavaScript
- 🖼️ Ảnh AVIF/WebP responsive
- ☁️ Cloudflare Worker + Static Assets
- 🛡️ Turnstile với Siteverify phía server

## 🏃 Chạy local

```bash
npm install
npm run dev
```

Mở địa chỉ Astro hiển thị và bắt đầu vọc thôi! 🪄

## ✅ Kiểm tra & build

```bash
npm run check
npm test
npm run build
npm run preview
npm run worker:check
```

Thành phẩm nằm trong `dist/` 📦

## 🛡️ Turnstile backend

Form → **POST /api/contact** → **Worker** → **Cloudflare Siteverify**

- 🎯 Action bắt buộc: **contact**
- 🌍 Hostname production: **bluesia.net**
- 🔐 Secret binding: **TURNSTILE_SECRET**
- ♻️ Token dùng một lần; retry sẽ reset widget

Secret chỉ nằm trong Cloudflare Worker Secrets hoặc file **.dev.vars** đã được Git bỏ qua. Tuyệt đối không cho secret vào source nhé! 🤫

## ☁️ Deploy Cloudflare

```txt
Framework: Astro
Build command: npm run build
Output directory: dist
Production branch: main
Deploy command: npx wrangler deploy
```

🌍 **Website:** [bluesia.net](https://bluesia.net)

> `www.bluesia.net` được chuyển hướng 301 về domain chính bằng Cloudflare Redirect Rule.

## 🗺️ Bản đồ nhanh

```txt
public/    → ảnh và tài nguyên tĩnh
src/       → giao diện, style và JavaScript
dist/      → bản production được tạo tự động
```

Giữ code gọn, ảnh nhẹ và hành tinh xanh nhé! 🌱✨
