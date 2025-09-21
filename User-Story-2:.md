# Chương II: Giới thiệu về Laravel
### 1. Laravel
  Laravel là một framework PHP mã nguồn mở được phát triển để giúp lập trình viên xây dựng ứng dụng web nhanh chóng, gọn gàng và dễ bảo trì hơn.
Một số điểm nổi bật của Laravel:
* MVC (Model – View – Controller): Giúp tổ chức mã nguồn rõ ràng, dễ quản lý và tách biệt logic xử lý (Model), giao diện (View) và điều khiển (Controller).
* Routing: Cho phép bạn định nghĩa URL và xử lý logic tương ứng một cách trực quan.
* ORM Eloquent: Hệ thống quản lý cơ sở dữ liệu mạnh mẽ, cho phép thao tác với bảng dữ liệu như làm việc với đối tượng trong PHP.
* Hỗ trợ Migration: Quản lý phiên bản cơ sở dữ liệu.
* Tích hợp nhiều công cụ như: Artisan CLI, Blade template, Laravel Passport/Sanctum, Laravel Queue, Scheduler.
### 2. Cài đặt môi trường phát triển Laravel
1. Cài PHP
* Tải file zip PHP. Link: https://windows.php.net/download/
* Giải nén vào 1 file và copy file vào ổ C.
* Thêm PHP vào biến môi trường (Environment Variables) -> PATH
2. Cài Composer
* Link tải: https://getcomposer.org/download
* Chạy file .exe đã tải về.
### 3. Cấu trúc dự án Laravel
App: chứa logic chính (Http, Models, Providers).
Bootstrap: khởi động & tối ưu hiệu năng.
Config: cấu hình ứng dụng.
Database: migrations, seeders, factories.
Public: index.php, assets (CSS, JS, hình ảnh).
Resources: Blade template, CSS, JS.
Routes: định nghĩa route (web, api, console).
Storage: chứa logs, cache, file upload.
Tests: chứa test case (php artisan test).
Vendor: thư viện từ Composer.
### 4. Cấu trúc thư mục Laravel
Thư mục chính:
* app/: Nơi chứa code chính
* bootstrap/ : File khởi tạo hệ thống
* config/: Các file cấu hình (database, mail, cache,…)
* database/
* public/
* resources/
* routes/
* storage/
* tests/
* vendor/
* artisan: CLI tool (Artisan)
* composer.json: Khai báo package PHP
* package.json: Khai báo package JS (nếu dùng frontend build tool)
* env: File cấu hình môi trường (database, mail,…)
* env.example: Mẫu file .env