# Chương 2. Laravel cơ bản - Routing, Controllers, View, Migration, Eloquent ORM
## 1.Route trong ứng dụng web?
Route(tuyến đường) là cơ chế xác định đường đi của một request từ trình duyệt đến phần xử lý trong ứng dụng. Khu người dùng gõ một URL(ví dụ: http://example.com/home), Laravel sẽ dựa vào Route để quyết định nên trả về nội dung gì.

Chức năng chính:
* Mapping (ánh xạ) giữa URL và logic xử lý (Closure, Controller, View).
* Giúp tổ chức code gọn gàng, dễ bảo trì.
* Hỗ trợ nhiều phương thức HTTP: GET, POST, PUT, DELETE,…