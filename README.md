# Landing Page Chế Anh Bakery

Landing page giới thiệu sản phẩm bột làm bánh và phụ liệu bakery cao cấp.

## 🎨 Đặc điểm

- **Thiết kế hiện đại và đẹp mắt**: Giao diện chuyên nghiệp với màu sắc phù hợp cho ngành bakery
- **Responsive**: Hoạt động tốt trên mọi thiết bị (desktop, tablet, mobile)
- **Dễ deploy**: Chỉ sử dụng HTML, CSS và JavaScript thuần túy
- **Tối ưu hiệu năng**: Không cần framework, load nhanh

## 📦 Cấu trúc file

```
landing_page_Che_Anh/
├── index.html       # File HTML chính
├── styles.css       # File CSS styling
├── script.js        # File JavaScript cho tương tác
└── README.md        # Hướng dẫn sử dụng
```

## 🚀 Cách sử dụng

### Chạy local

1. Mở file `index.html` trực tiếp bằng trình duyệt web
2. Hoặc sử dụng live server nếu bạn dùng VS Code

### Deploy lên hosting

Bạn có thể deploy landing page này lên bất kỳ đâu:

#### 1. **Netlify** (Khuyên dùng - Miễn phí)
- Kéo thả thư mục vào [Netlify Drop](https://app.netlify.com/drop)
- Hoặc kết nối với GitHub repository

#### 2. **Vercel** (Miễn phí)
- Import project từ GitHub
- Hoặc sử dụng Vercel CLI: `vercel --prod`

#### 3. **GitHub Pages** (Miễn phí)
- Push code lên GitHub repository
- Vào Settings > Pages > chọn branch main
- Website sẽ có địa chỉ: `username.github.io/repository-name`

#### 4. **Hosting truyền thống**
- Upload tất cả file lên thư mục public_html của hosting
- Truy cập qua domain của bạn

## 📝 Tùy chỉnh nội dung

### Thay đổi thông tin công ty
Mở file `index.html` và tìm các phần sau để chỉnh sửa:

- **Logo và tên công ty**: Tìm class `.logo`
- **Thông tin liên hệ**: Tìm section `#contact`
- **Sản phẩm**: Tìm section `#products`

### Thay đổi màu sắc
Mở file `styles.css` và chỉnh sửa các biến CSS trong `:root`:

```css
:root {
    --primary-color: #d4a574;      /* Màu chính */
    --secondary-color: #8b6f47;    /* Màu phụ */
    --accent-color: #f4e4d4;       /* Màu accent */
    /* ... */
}
```

### Thêm hình ảnh thực tế

Để thay thế các placeholder bằng hình ảnh thật:

1. Tạo thư mục `images/` trong project
2. Thêm hình ảnh vào thư mục này
3. Trong file `index.html`, thay thế:

```html
<!-- Từ -->
<div class="placeholder-image flour-image"></div>

<!-- Thành -->
<img src="images/bot-mi.jpg" alt="Bột mì">
```

## 🎨 Các section có sẵn

1. **Header & Navigation** - Menu điều hướng cố định
2. **Hero Section** - Banner chính với call-to-action
3. **Features** - Điểm nổi bật của công ty
4. **Products** - Danh mục sản phẩm (Bột làm bánh & Phụ liệu)
5. **About** - Giới thiệu về công ty
6. **Testimonials** - Đánh giá từ khách hàng
7. **Contact** - Thông tin liên hệ và form
8. **Footer** - Chân trang với links

## 🔧 Tính năng

- ✅ Smooth scrolling khi click vào menu
- ✅ Sticky header khi scroll
- ✅ Mobile menu responsive
- ✅ Hover effects trên cards và buttons
- ✅ Fade-in animations khi scroll
- ✅ Form liên hệ với validation
- ✅ Tối ưu SEO cơ bản

## 📱 Responsive breakpoints

- Desktop: > 968px
- Tablet: 768px - 968px
- Mobile: < 768px
- Small mobile: < 480px

## 🌐 Tương thích trình duyệt

- ✅ Chrome (khuyên dùng)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Mobile browsers

## 💡 Gợi ý cải tiến

1. **Thêm hình ảnh thực tế** của sản phẩm thay vì placeholder
2. **Kết nối form** với backend hoặc service như FormSpree, Emailjs
3. **Thêm Google Analytics** để theo dõi traffic
4. **Tối ưu SEO** với meta tags, schema markup
5. **Thêm chatbot** để tư vấn khách hàng
6. **Tích hợp thanh toán** nếu muốn bán hàng trực tuyến

## 📞 Hỗ trợ

Nếu bạn cần hỗ trợ hoặc có câu hỏi, vui lòng liên hệ.

## 📄 License

Free to use for personal and commercial projects.

---

**Chúc bạn thành công! 🎉**

