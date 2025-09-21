# Controllers
### Controllers: là các lớp PHP trong Laravel có nhiệm vụ xử lý yêu cầu HTTP đến từ client và trả về phản hồi.
### Chức năng chính:
* Tiếp nhận yêu cầu từ Route.
* Xử lý logic: validate dữ liệu, gọi service, thực hiện nghiệp vụ.
* Tương tác với Model: lấy dữ liệu từ database.
* Trả về phản hồi: có thể là view (Blade template), JSON (API), hoặc redirect.