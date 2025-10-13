## Route
### Định tuyến (Routing):
* Là quá trình đối chiếu yêu cầu người dùng khi truy cập vào đường dẫn đó thì sẽ hiển thị nội dung hoặc thực hiện hành động gì.
* Nó có nhiệm vụ: khi người dùng gửi một HTTP request (ví dụ: GET, POST, PUT, DELETE qua URL), thì Laravel sẽ dò trong danh sách route để tìm hàm xử lý
(controller, closure, view, JSON, …) tương ứng và trả về phản hồi (HTML, JSON, redirect, file,…).
### Ví dụ:
```
Route::get('/', function () {
    return 'Hello world';
});
```
* Route: cho biết đây là route.
* get: Xử lý khi người dùng 'truy cập' URL bằng trình duyệt. Ngoài ra còn post() khi 'gửi form', put() khi 'cập nhật', delete() khi 'xóa'.
* '/': Nơi ghi đường dẫn, '/' mặc định là trang chủ.
* return: kết quả trả về có thể là chuỗi, đường dẫn đến View, đường dẫn đến Controllers, ...

## Controllers
### Controllers: là các lớp PHP trong Laravel có nhiệm vụ xử lý yêu cầu người dùng khi truy cập hoặc thao tác trên trang web và phản hồi lại.
### Chức năng chính:
* Tiếp nhận yêu cầu từ Route.
* Xử lý logic: validate dữ liệu, gọi service, thực hiện nghiệp vụ.
* Tương tác với Model: lấy dữ liệu từ database.
* Trả về phản hồi: có thể là view (Blade template), JSON (API), hoặc redirect.
### Lệnh tạo file controllers: 'php artisan make:controller Ten_controllers'
### Ví dụ:
```
 class ThuVienController extends Controller
 {
     public function welcome(){

         $name = [
                 ["Trang 1", "Tai lieu 1"],
                 ["Trang 2", "Tai lieu 1"],
                 ["Trang 1", "Tai lieu 2"],
                 ["Trang 2", "Tai lieu 2"]
                 ];
         return view('tailieu', compact('name'));
     }
 }
```

## View
### Định nghĩa:
* View là phần chịu trách nhiệm hiển thị dữ liệu ra giao diện người dùng.
* View giúp tách biệt phần hiển thị (UI) với logic xử lý (Controller).
* Tất cả View được lưu tại: resources/views/