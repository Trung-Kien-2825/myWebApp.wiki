## User story 7: Database mode
### Định nghĩa:
Database model là cách tổ chức, cấu trúc và định nghĩa các mối quan hệ giữa các phần tử dữ liệu trong một hệ quản trị cơ sở dữ liệu. Nói cách khác, nó là kiến trúc logic mô tả cách dữ liệu được lưu trữ, truy xuất và quản lý trong cơ sở dữ liệu.
### Các thành phần chính trong database model:
* Bảng (Table) – lưu trữ dữ liệu theo hàng và cột (trong mô hình quan hệ).
* Thuộc tính (Attribute) – các cột trong bảng, đại diện cho thông tin chi tiết.
* Thực thể (Entity) – một đối tượng cụ thể trong code (ví dụ: sinh viên, sản phẩm...).
* Quan hệ (Relationship) – mô tả mối liên kết giữa các thực thể.
'''
use Illuminate\Database\Eloquent\Model;

class Sanpham extends Model
{
    public $fillable = [
        'Tensanpham',
        'Masanpham',
        'Xuatxu',
    ];

class Khachhang extends Model
{
    public $fillable = [
        'Tenkhachhang',
        'Makhachhang',
        'Sodienthoai',
    ];
}
```

## User Story 8: Database Migration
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

## User Story 9: ORM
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