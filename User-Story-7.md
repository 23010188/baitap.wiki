View

🧩 Khái niệm View

View (trong mô hình MVC: Model - View - Controller) là thành phần hiển thị giao diện người dùng.
Nói đơn giản, View là nơi hiển thị dữ liệu mà Controller gửi đến, giúp người dùng xem và tương tác với ứng dụng.

Cú pháp Blade:

Kết hợp Layout:
<html>
<head><title>@yield('title')</title></head>
<body>
    <div class="container">
        @yield('content')
    </div>
</body>
</html>

Ví dụ sử dụng layout:
@extends('layouts.app')

@section('title', 'Trang chủ')

@section('content')
    <h1>Chào mừng bạn đến trang chủ!</h1>
@endsection

- Như vậy, Route – Controller – View tạo thành dòng chảy MVC trong Laravel:
Người dùng truy cập URL → Route xác định.

Route gọi Controller → Controller xử lý dữ liệu từ Model.

Controller trả về View → View render dữ liệu cho người dùng.