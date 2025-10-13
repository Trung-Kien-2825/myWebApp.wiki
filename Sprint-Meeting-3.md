## Route
### Định tuyến (Routing):
* Là quá trình ánh xạ yêu cầu HTTP đến đoạn mã xử lý trong ứng dụng.
* Nó có nhiệm vụ: khi người dùng gửi một HTTP request (ví dụ: GET, POST, PUT, DELETE qua URL), thì Laravel sẽ dò trong danh sách route để tìm hàm xử lý (controller, closure, view, JSON, …) tương ứng và trả về phản hồi (HTML, JSON, redirect, file,…).
### Các tuyến đường (route) được khai báo trong thư mục routes/
* web.php: dành cho giao diện web.
* api.php: dành cho API.
### Route trong ứng dụng Web
* Thiết lập đường dẫn (https://example.com/home) để bộ điều khiển (Controller) lấy, và hoặc xử lý và hoặc gửi dữ liệu (Model) ra bộ hiển thị (View)
* Thiết lập đường dẫn để thực hiện yêu cầu từ bộ hiển thị View (tương tác/dữ liệu người dùng) để bộ điều khiển, nhận và gửi các dữ liệu và hoặc thực hiện các logic của doanh nghiệp.
## Controllers
### Controllers: là các lớp PHP trong Laravel có nhiệm vụ xử lý yêu cầu HTTP đến từ client và trả về phản hồi.
### Chức năng chính:
* Tiếp nhận yêu cầu từ Route.
* Xử lý logic: validate dữ liệu, gọi service, thực hiện nghiệp vụ.
* Tương tác với Model: lấy dữ liệu từ database.
* Trả về phản hồi: có thể là view (Blade template), JSON (API), hoặc redirect.
## View
### Định nghĩa:
* View là phần chịu trách nhiệm hiển thị dữ liệu ra giao diện người dùng.
* View thường được viết bằng Blade template engine
* View giúp tách biệt phần hiển thị (UI) với logic xử lý (Controller).
* Tất cả View được lưu tại: resources/views/
### Cách sử dụng View trong Controller:
Hàm view() nhận 2 tham số chính:
* Tên view: theo cú pháp folder.filename → Laravel sẽ tự tìm đến resources/views/user/profile.blade.php.
* Dữ liệu truyền vào view: mảng hoặc compact() → chứa các biến mà View có thể sử dụng.