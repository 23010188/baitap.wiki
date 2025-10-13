Authentication
# Khái niệm:
Authentication là quá trình xác minh danh tính của người dùng — tức là kiểm tra xem họ có thực sự là ai như họ khai báo hay không.
Cách hoạt động
Luồng đăng nhập trong Laravel:

User → Form login → Auth::attempt() → Session lưu user → Route có middleware('auth')

Các phần quan trọng
Đăng ký (Register)
Tạo tài khoản và lưu thông tin (name, email, password được mã hóa bằng bcrypt):

User::create([
    'name' => $request->name,
    'email' => $request->email,
    'password' => bcrypt($request->password),
]);
Đăng nhập (Login)
Xác thực người dùng:

if (Auth::attempt(['email' => $request->email, 'password' => $request->password])) {
    return redirect()->intended('dashboard');
} else {
    return back()->with('error', 'Thông tin không chính xác');
}
Middleware auth
Route::get('/profile', function () {
    // chỉ user đăng nhập mới vào được
})->middleware('auth');
Đăng xuất (Logout)
Auth::logout();
return redirect('/');


Cấu trúc mặc định khi cài laravel/ui hoặc breeze
routes/web.php chứa các route /login, /register, /logout

app/Models/User.php chứa thông tin model User

resources/views/auth chứa các file blade form đăng nhập/đăng ký

Middleware auth và guest tự động kiểm soát quyền truy cập