Blade Template2


1. Khái niệm

Blade là template engine (bộ máy biên dịch giao diện).

Cho phép bạn dùng cấu trúc điều khiển, kế thừa layout, include file... trong view mà không cần viết PHP thuần.


In dữ liệu
{{ $variable }}          {{-- escaped --}}
{!! $htmlContent !!}     {{-- không escape --}}
Cấu trúc điều khiển
@if($user)
  Xin chào, {{ $user->name }}
@else
  Chưa đăng nhập
@endif

@for($i=0; $i<5; $i++)
  {{ $i }}
@endfor

3.Kế thừa layout
<!DOCTYPE html>
<html>
<head>
    <title>@yield('title')</title>
</head>
<body>
    <header>Header cố định</header>

    <main>
        @yield('content')
    </main>

    <footer>Footer cố định</footer>
</body>
</html>
Trang con:
@extends('layouts.app')

@section('title', 'Trang chủ')

@section('content')
    <h1>Chào mừng bạn đến với website!</h1>
@endsection


