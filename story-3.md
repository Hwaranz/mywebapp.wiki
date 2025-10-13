# view
Tệp Blade (.blade.php) chứa HTML + cú pháp Blade để hiển thị dữ liệu do Controller truyền sang.

Nguyên tắc: View không truy vấn DB, chỉ nhận dữ liệu & render.

Luồng chuẩn: Browser → Router → Controller → (Model/Service) → View → HTML trả về.
# Code
```
<html>
<head><title>Thông tin người dùng</title></head>
<body>
   <h1>Xin chào {{ $user->name }}</h1>
</body>
</html>
```
# Database Migration
Migration: quản lý cấu trúc CSDL bằng code (tạo bảng, thêm cột...). Seeder: sinh dữ liệu mẫu (user, product...).
* code
```
public function up() {
    Schema::create('users', function (Blueprint $table) {
        $table->id();
        $table->string('name');
        $table->string('email')->unique();
        $table->timestamps();
    });
}

public function down() {
    Schema::dropIfExists('users');
}
```