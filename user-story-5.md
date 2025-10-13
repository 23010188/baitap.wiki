1. Route (Định tuyến)
Khái niệm: Route trong Laravel là nơi định nghĩa các URL và xác định hành động nào sẽ được thực thi khi người dùng truy cập vào URL đó.

Cấu hình: Các route được định nghĩa trong file routes/web.php (dùng cho web) hoặc routes/api.php (dùng cho API).

Ví dụ:

# Route trong ứng dụng web:
Sẽ thiết lập đường dẫn để bộ điều khiển (Controller) lấy, hoặc xử lý hoặc gửi dữ liệu (Model) ra bộ hiển thị (View)
Sẽ thiết lập đường dẫn để thực hiển yêu cầu từ bộ hiển thị View (tưởng tác/ dữ liệu người dùng) để Controller nhận và gửi các dữ liệu hoặc thực hiện các logic của doanh nghiệp

# Code 👍 

<?php

use App\Http\Controllers\ProfileController;
use Illuminate\Support\Facades\Route;
use App\Http\Controllers\HomeController;
use App\Http\Controllers\AdminController;
use App\Http\Controllers\CategoryProduct;
use App\Http\Controllers\CategoryProductController;
use App\Http\Controllers\BrandProduct;
use App\Http\Controllers\ProductController; 
use App\Http\Controllers\CartController;
use App\Http\Controllers\CheckoutController;
use App\Http\Controllers\UserController;
use App\Http\Controllers\OrderController;
use App\Http\Controllers\TypeProductController;
use App\Http\Controllers\Auth\RegisteredUserController;
Route::get('/', [HomeController::class, 'index']);
Route::get('/trang-chu', [HomeController::class, 'index']);



# Demo :