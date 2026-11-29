# 施婉君 | Trang giới thiệu cá nhân

Trang web giới thiệu cá nhân một trang (single-page), viết bằng **HTML + CSS + JavaScript thuần** — không cần cài đặt hay build gì cả.

🌐 **Demo:** `https://<username>.github.io/<ten-repo>/`
*(thay `<username>` và `<ten-repo>` bằng tên GitHub và tên repository của bạn)*

## ✨ Tính năng

- 🌗 Chuyển giao diện **tối / sáng** (dark / light)
- 🌏 Chuyển ngôn ngữ **中文 (繁體) ⇄ English**
- 📱 Responsive, hiển thị tốt trên điện thoại và máy tính
- 📋 Nút sao chép email chỉ với một cú nhấp
- ⚡ Không phụ thuộc framework, chỉ dùng Google Fonts

## 📁 Cấu trúc thư mục

```
.
├── index.html     # Toàn bộ trang web (HTML + CSS + JS)
├── .nojekyll      # Báo GitHub Pages không xử lý bằng Jekyll
└── README.md      # Tài liệu này
```

> ⚠️ File chính **bắt buộc** phải tên là `index.html` và nằm ở **thư mục gốc** của repo, nếu không GitHub Pages sẽ báo lỗi 404.

## 🚀 Đưa lên GitHub Pages

1. Tạo repository mới trên GitHub (để chế độ **Public**).
2. Tải 3 file `index.html`, `.nojekyll`, `README.md` lên thư mục gốc của repo
   (nút **Add file → Upload files**, hoặc dùng git bên dưới).
3. Vào **Settings → Pages**.
4. Ở mục **Build and deployment**, chọn **Source: Deploy from a branch**, rồi chọn branch `main` và thư mục `/ (root)` → **Save**.
5. Đợi khoảng 1–2 phút, mở `https://<username>.github.io/<ten-repo>/`.

### Dùng dòng lệnh git

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<username>/<ten-repo>.git
git push -u origin main
```

## 🛠️ Tùy chỉnh nội dung

- **Email:** sửa `shih.wanchun@example.com` trong `index.html` (thẻ `<span id="emailText">`).
- **GitHub / LinkedIn:** thay link `https://github.com` và `https://linkedin.com` ở mục Contact bằng link hồ sơ của bạn.
- **Văn bản:** toàn bộ nội dung hai ngôn ngữ nằm trong đối tượng `i18n` ở cuối file `index.html`.
- **Màu sắc:** chỉnh các biến CSS trong khối `:root` ở đầu file.

## ❓ Gặp lỗi 404?

| Nguyên nhân | Cách khắc phục |
|---|---|
| File không tên `index.html` | Đổi tên thành đúng `index.html` |
| File nằm trong thư mục con | Chuyển ra thư mục gốc của repo |
| Chưa bật Pages | Settings → Pages → chọn branch `main` / `(root)` |
| Repo ở chế độ Private | Đổi sang Public (hoặc dùng gói hỗ trợ Pages cho repo private) |
| Mở sai đường dẫn | Dùng đúng dạng `https://<username>.github.io/<ten-repo>/` |
| Vừa deploy xong | Đợi 1–2 phút rồi nhấn Ctrl + F5 |

## 📄 Giấy phép

Sử dụng tự do cho mục đích cá nhân. © 施婉君
