### Định nghĩa:
* Eloquent ORM là Object Relational Mapper của Laravel.
* Cho phép bạn tương tác với DB bằng mô hình (Model) thay vì viết SQL thủ công.
* Mỗi bảng thường gắn với một Model tương ứng.
### Các thao tác cơ bản:
* Lấy tất cả dữ liệu:
`$users = User::all();
`
* Tìm theo id:
`$user = User::find(1);
`
* Thêm dữ liệu:
`User::create([
    'name' => 'Nguyen Van A',
    'email' => 'a@gmail.com',
    'password' => bcrypt('123456')
]);
`
* Cập nhật dữ liệu:
`$user = User::find(1);
$user->name = "Tên mới";
$user->save();

`
* Xóa dữ liệu:
`User::destroy(1);
`
### Thực hiện:
* Bước 1: key generate
* Bước 2: migrate
* Bước 3: db:seed