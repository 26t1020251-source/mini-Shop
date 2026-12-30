# MINI SHOP

Website thương mại điện tử mẫu **MINI SHOP** được xây dựng phục vụ bài tập thiết kế và lập trình giao diện web, kết hợp **HTML5**, **CSS3** và **Tailwind CSS**, hỗ trợ hiển thị responsive trên điện thoại, máy tính bảng và máy tính.

## Liên kết

- **Website (Deploy):** _[Cập nhật link GitHub Pages / Vercel / Netlify sau khi deploy]_
- **Thiết kế Stitch (preview):** https://stitch.google.com/preview/14852915879111095053?node-id=node_17285501400999721098
- **Thiết kế Figma:** _[Bổ sung link Figma nếu giảng viên yêu cầu cả 2 công cụ]_

> Trước khi nộp bài, nhớ bật quyền **Anyone with the link can view** và kiểm tra lại toàn bộ link bằng **cửa sổ ẩn danh**.

## Tính năng chính

- Header cố định chứa logo **MINI SHOP**, thanh tìm kiếm sản phẩm hoạt động trực tiếp (lọc danh sách sản phẩm) và biểu tượng giỏ hàng.
- Banner khuyến mãi nổi bật (*"SALE LỚN - GIẢM ĐẾN 50%"*) kèm nút **Mua ngay** cuộn mượt đến danh sách sản phẩm.
- Lưới **Danh mục sản phẩm** gồm 4 nhóm: *Thời trang*, *Điện thoại*, *Mỹ phẩm*, *Đồ gia dụng*.
- Lưới **Sản phẩm nổi bật** gồm 4 sản phẩm kèm nhãn giảm giá, giá mới và giá cũ gạch ngang.
- Footer 3 cột đầy đủ thông tin: *Về chúng tôi*, *Liên hệ*, *Chính sách mua hàng*.
- Giao diện **Responsive** hoàn chỉnh cho mobile, tablet và desktop.

## Công nghệ sử dụng

- **HTML5** (ngữ nghĩa rõ ràng, `lang="vi"`, hỗ trợ trợ năng `aria-*`)
- **CSS3** ([`assets/css/style.css`](assets/css/style.css)) — biến màu, hiệu ứng hover, cuộn mượt, toast thông báo
- **Tailwind CSS** (Play CDN kèm cấu hình theme màu sắc trùng thiết kế: `#EE4D2D`, `#F5F5F5`, `#333333`, `#666666`)
- **Font Awesome 5.15.4** (biểu tượng giao diện)
- **JavaScript** (lọc tìm kiếm sản phẩm trực tiếp, phản hồi biểu tượng giỏ hàng)

## Cấu trúc thư mục

```text
baitapframework/
├── index.html
├── README.md
├── link dự án.docx
└── assets/
    ├── css/
    │   └── style.css
    └── images/
        ├── NZGG2-website.webp
        ├── vn-11134207-7ras8-mdhiw30721f06d.jpg
        ├── tai-nghe-bluetooth.jpg
        ├── cn-11134207-820l4-mgrtc394g8p759.jpg
        └── LTP-E164L-4A.jpg
```

*(Lưu ý: file ảnh gốc `粉0-Pink.jpg` đã được đổi tên thành `tai-nghe-bluetooth.jpg` để tránh lỗi đường dẫn ký tự đặc biệt khi nén zip hoặc deploy.)*

## Cách chạy trên máy

1. Giải nén thư mục dự án (nếu tải file `.zip`).
2. Mở trực tiếp file `index.html` bằng trình duyệt (hoặc mở bằng **Live Server** trong VS Code).
3. Không cần cài đặt `node_modules` hay bước build.

## link web
https://26t1020251-source.github.io/mini-Shop/

## link github
https://github.com/26t1020251-source/mini-Shop
## Cách deploy miễn phí

- **GitHub Pages:** Đưa dự án lên repository **public** trên GitHub → vào **Settings → Pages** → chọn nhánh `main` và thư mục `/ (root)` → **Save**.
- **Netlify / Vercel:** Kéo thả thư mục dự án hoặc liên kết repo GitHub (`index.html` đã nằm ở thư mục gốc nên deploy trực tiếp).

## Ảnh chụp màn hình

_Bổ sung ảnh chụp màn hình giao diện trước khi nộp:_

- **Desktop:** `![Desktop screenshot](path/to/desktop.png)`
- **Mobile:** `![Mobile screenshot](path/to/mobile.png)`

---

© 2026 MINI SHOP — Dự án giáo dục, không phải website chính thức của Shopee.
