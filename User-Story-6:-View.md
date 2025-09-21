### Định nghĩa:
* View là phần chịu trách nhiệm hiển thị dữ liệu ra giao diện người dùng.
* View thường được viết bằng Blade template engine
* View giúp tách biệt phần hiển thị (UI) với logic xử lý (Controller).
* Tất cả View được lưu tại: resources/views/
### Cách sử dụng View trong Controller:
Hàm view() nhận 2 tham số chính:
* Tên view: theo cú pháp folder.filename → Laravel sẽ tự tìm đến resources/views/user/profile.blade.php.
* Dữ liệu truyền vào view: mảng hoặc compact() → chứa các biến mà View có thể sử dụng.