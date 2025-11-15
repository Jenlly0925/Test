# Cái này được viết ra để cho đứa chính cái đứa viết cái blog này hiểu nó đang làm gì

## Chứ thật ra có đọc file hay không mới là chuyện khác

## Một trang blog được code theo cấu trúc oop, do đứa viết blog là 1 java dev có ám ảnh về oop nên là phải chịu

blog-project/
├── index.html                          *Homepage with all sections*
├── blog.html                           *Main blog listing page*
├── contact.html                        *Contact page*
├── posts/                              *All blog posts (HTML + CSS)*
│   ├── building-modern-iot.html        *IoT watering system post*
│   ├── building-modern-iot.css
│   ├── future-projects.html            *Future projects post*
│   ├── future-projects.css
│   ├── recent-posts.html               *Recent posts listing*
│   └── recent-posts.css
├── assets/
│   ├── css/
│   │   ├── layout.css                  *Grid, spacing, responsive*
│   │   ├── sections/
│   │   │   ├── profile.css             *Profile section styles*
│   │   │   ├── background.css          *Background section styles*
│   │   │   ├── featured-blog.css       *Featured post styles*
│   │   │   ├── recent-blog.css         *Recent posts grid styles*
│   │   │   └── blog-listing.css        *Blog listing page styles*
│   │   └── components.css              *Buttons, cards, etc.*
│   ├── js/
│   │   ├── services/
│   │   │   ├── DataService.js          *Load all JSON data*
│   │   │   └── PostService.js          *Post business logic*
│   │   ├── renderers/
│   │   │   ├── FeaturedRenderer.js     *Render featured post*
│   │   │   └── RecentRenderer.js       *Render recent posts grid*
│   │   ├── config.js                   *App configuration*
│   │   └── app.js                      *Main app controller*
│   └── images/
│       ├── avatar.jpg                  *Profile image*
│       ├── Ms_Hanh.jpg                 *Instructor photo*
│       └── posts/                      *Post thumbnails*
├── data/
│   ├── profile.json                    *Your profile info*
│   └── posts.json                      *All blog posts metadata*
└── README.md

## Cấu trúc đã được sắp xếp lại cho dễ quản lý và phù hợp với GitHub Pages

**Cải tiến:**
- Tất cả blog posts giờ ở trong thư mục `posts/` thay vì rải rác
- Đổi tên `indexBlog.html` → `blog.html` cho rõ ràng hơn
- Xóa các file và folder trùng lặp (myBlog/, recent/)
- Đường dẫn nhất quán và dễ bảo trì
- URL sạch hơn cho GitHub Pages
