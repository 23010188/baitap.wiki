Cấu trúc code Laravel

ecommerce/
│
├── app/                
│   ├── Http/           # Controllers, Middleware
│   └── Models/         # Các model đại diện cho bảng trong DB
│
├── bootstrap/          # Khởi động framework
├── config/             # Các file cấu hình
├── database/           # Migration, Seeder, Factory
├── public/             # index.php và tài nguyên tĩnh (ảnh, CSS, JS)
├── resources/          
│   ├── views/          # Blade templates
│   └── js, css         # File frontend chưa build
├── routes/             # web.php, api.php định nghĩa route
├── storage/            # Log, cache, file upload
├── tests/              # Unit test
└── vendor/             # Thư viện cài bằng Composer