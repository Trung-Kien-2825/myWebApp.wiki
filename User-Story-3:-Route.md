### Định tuyến (Routing):
* Là quá trình ánh xạ yêu cầu HTTP đến đoạn mã xử lý trong ứng dụng.
* Nó có nhiệm vụ: khi người dùng gửi một HTTP request (ví dụ: GET, POST, PUT, DELETE qua URL), thì Laravel sẽ dò trong danh sách route để tìm hàm xử lý (controller, closure, view, JSON, …) tương ứng và trả về phản hồi (HTML, JSON, redirect, file,…).
### Các tuyến đường (route) được khai báo trong thư mục routes/
* web.php: dành cho giao diện web.
* api.php: dành cho API.
### Route trong ứng dụng Web
* Thiết lập đường dẫn (https://example.com/home) để bộ điều khiển (Controller) lấy, và hoặc xử lý và hoặc gửi dữ liệu (Model) ra bộ hiển thị (View)
* Thiết lập đường dẫn để thực hiện yêu cầu từ bộ hiển thị View (tương tác/dữ liệu người dùng) để bộ điều khiển, nhận và gửi các dữ liệu và hoặc thực hiện các logic của doanh nghiệp.