Cài đặt môi trường phát triển Laravel
Yêu cầu hệ thống
PHP >= 8.0

Composer để quản lý thư viện

Cơ sở dữ liệu: MySQL hoặc PostgreSQL

Web server: Apache hoặc Nginx

Các bước cài đặt
1.Cài Composer từ getcomposer.org

2.Tạo project Laravel mới:
composer create-project laravel/laravel ecommerce
3.Chạy server phát triển:
cd ecommerce
php artisan serve
4.Cấu hình kết nối database trong file .env:
DB_CONNECTION=sqlite
DB_DATABASE=E:\Xampp\htdocs\shopthucpham\database\database.sqlite
 DB_HOST=127.0.0.1
 DB_PORT=3306
 DB_USERNAME=root
 DB_PASSWORD=
