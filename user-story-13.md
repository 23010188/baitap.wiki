# Miêu tả :
API GET là phương thức trong RESTful API dùng để lấy dữ liệu từ server.
Dữ liệu được gửi qua URL (hoặc query parameters), không có body, và không làm thay đổi dữ liệu trên server.
Kết quả thường được trả về dưới dạng JSON.
# code
namespace App\Http\Controllers;

use Illuminate\Http\Request; use Session; use Illuminate\Support\Facades\Redirect;

class AdminController extends Controller {

    public function AuthLogin()
    {
        $admin_id = Session::get('admin_id');
        if ($admin_id) {
            return Redirect::to('dashboard');
        } else {
            return Redirect::to('admin')->send();
        }
    }
}
