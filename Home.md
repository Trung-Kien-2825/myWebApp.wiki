
# PHP programming
## Tuần 1: Giới thiệu về PHP và Laravel
### 1. Giới thiệu PHP
* PHP (Hypertext Preprocessor) là ngôn ngữ lập trình kịch bản phía máy  mã nguồn mở.
* Được dùng chủ yếu để tạo và phát triển các ứng dụng web động.
* Tích hợp tốt với HTML, CSS, JavaScript.
* Có những framework mạnh như Laravel, Symfony, CodeIgniter, ...
### 2. Cú pháp PHP cơ bản
Bắt đầu một khối mã PHP bằng thẻ PHP:
```php
<?php
?>
```
In ra màn:
```php
echo "Programming PHP";
print "Hello World";
```
Khai báo biến trong PHP:
```php
$bien = 'Du lieu bat ki';
```
Kiểu dữ liệu hợp lệ: chuỗi ký tự, số nguyên, số thực, True/False, mảng, đối tượng, NULL.
Chú thích:
* Thích một dòng:
```php
//Chú thích một dòng
```
* Chú thích nhiều dòng
```php
/*Chú thích
 *nhiều dòng
 */
```
### 3. Cấu trúc điều khiển
Giống với các ngôn ngữ khác PHP có đủ cấu trúc điều khiển như:
* Điều kiện: if...else
Câu lệnh:
```php
if ($So > 0){
    echo "So duong";
} elseif ($So = 0) {
     echo "So 0";
} else {
     echo "So am";
}
```
* Lặp: For / while /do...while
For:
```php
for ($i = 0; $i < 5; $i++)
    { echo $i; }
```
While:
```php
while $i = 0;
while ($i < 5)
{
  echo###  $i;
  $i++;
}
```
Do...while:
```php
$i = 0;
do {
  echo $i;
  $i++;
}
while ($i < 5);
```
* Switch...case:
```php
$option = "edit";
switch ($option) {
    case "add":
        echo "Thêm dữ liệu";
        break;
    case "edit":
        echo "Sửa dữ liệu";
        break;
    case "delete":
        echo "Xóa dữ liệu";
        break;
    default:
        echo "Lựa chọn không hợp lệ";
}
```
### 4. Hàm
Giống như các ngôn ngữ khác hàm trong PHP là một khối lệnh được đóng gói, có thể gọi lại nhiều lần.
Cú pháp chung:
```php
<?php
function tên_hàm($tham_so1, $tham_so2, ...) {
    // Khối lệnh cần thực hiện
    return $giatri;  // (có thể có hoặc không)
}
?>
```
### 5. Vai trò
Đây là phần tổng hợp, giải thích tại sao các kiến thức trên lại quan trọng. PHP đóng vai trò là "bộ não" của trang web, xử lý các tác vụ như:
* Tạo nội dung động: Tạo ra các trang web có nội dung thay đổi tùy theo người dùng hoặc dữ liệu từ cơ sở dữ liệu.
* Xử lý biểu mẫu: Thu thập và xử lý dữ liệu từ các form đăng nhập, đăng ký, hoặc liên hệ.
* Tương tác với cơ sở dữ liệu: Kết nối và thao tác với các cơ sở dữ liệu như MySQL để lưu trữ và truy xuất thông tin.
* Quản lý phiên và người dùng: Giúp quản lý trạng thái đăng nhập của người dùng trên trang web.
## Tuần 2: Xây dựng ứng dụng web với Laravel