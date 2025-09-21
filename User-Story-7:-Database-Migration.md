### Định nghĩa:
* Migration là một tính năng của Laravel giúp quản lý cơ sở dữ liệu.
### Các thao tác:
* Tạo, sửa, hoặc xóa bảng bằng PHP thay vì viết trực tiếp SQL.
* Dễ dàng chia sẻ và triển khai cấu trúc DB trên nhiều môi trường.
* Có thể rollback nếu gặp lỗi.
### Một số lệnh:
* Tạo migration:
`php artisan make:migration create_users_table
`
* Chạy migration:
`php artisan migrate
`
* Rollback migration gần nhất:
`php artisan migrate:rollback
`
* Chạy lại toàn bộ migration:
`php artisan migrate:fresh
`