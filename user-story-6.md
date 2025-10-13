Controller

🌟 Khái niệm cơ bản

Controller là nơi xử lý logic nghiệp vụ của ứng dụng.
Nó nhận yêu cầu (request) từ người dùng thông qua router, xử lý dữ liệu (thường thông qua model), rồi trả về kết quả (thường là view hoặc dữ liệu JSON).

Tạo controller:
php artisan make:controller ProductController

# Ví dụ 👍
 namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Student extends Model
{
    protected $fillable = ['name', 'age', 'class'];
}
