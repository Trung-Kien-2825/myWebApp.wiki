# Route
### Định tuyến (Routing) là quá trình ánh xạ yêu cầu HTTP đến đoạn mã xử lý trong ứng dụng.
### Các tuyến đường (route) được khai báo trong thư mục routes/
* web.php: dành cho giao diện web.
* api.php: dành cho API.
### Route trong ứng dụng Web
* Thiết lập đường dẫn (https://example.com/home) để bộ điều khiển (Controller) lấy, và hoặc xử lý và hoặc gửi dữ liệu (Model) ra bộ hiển thị (View)
* Thiết lập đường dẫn để thực hiện yêu cầu từ bộ hiển thị View (tương tác/dữ liệu người dùng) để bộ điều khiển, nhận và gửi các dữ liệu và hoặc thực hiện các logic của doanh nghiệp.
# Controllers
### Controllers: là các lớp PHP trong Laravel có nhiệm vụ xử lý yêu cầu HTTP đến từ client và trả về phản hồi.
### Chức năng chính:
* Tiếp nhận yêu cầu từ Route.
* Xử lý logic: validate dữ liệu, gọi service, thực hiện nghiệp vụ.
* Tương tác với Model: lấy dữ liệu từ database.
* Trả về phản hồi: có thể là view (Blade template), JSON (API), hoặc redirect.