### Định nghĩa:
* View là phần chịu trách nhiệm hiển thị dữ liệu ra giao diện người dùng.
* View thường được viết bằng Blade template engine
* View giúp tách biệt phần hiển thị (UI) với logic xử lý (Controller).
### Cách sử dụng View trong Controller:
`return view('user.profile', ['user' => $user]);
`
