### Định nghĩa:
* Middleware là các lớp lọc chạy giữa request và controller — dùng để chặn/kiểm tra/chuyển hướng/điều chỉnh request trước khi đến controller hoặc xử lý response sau khi controller trả về.
### Mục đích:
* Xác thực
* Ủy quyền
* Bảo mật
* Ghi log
* Xóa dữ liệu
### Cấu trúc cơ bản của một middleware: Phương thức handle($request, Closure $next) nhận request, có thể sửa/chặn rồi gọi $next($request) để tiếp tục.
### Đăng ký middleware:
* Phương thức handle nhận request, có thể sửa/chặn rồi gọi $next($request) để tiếp tục.
* Middleware groups — dùng cho nhóm route cụ thể.
* Aliases — đăng ký vào $routeMiddleware để gán cho route bằng tên ngắn.
### Gán middleware cho route
### Ví dụ: