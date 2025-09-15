#Migration là gì?

Migration là quá trình quản lý và thay đổi cấu trúc cơ sở dữ liệu (database schema) một cách có kiểm soát.
Nó giúp bạn:

Tạo bảng mới

Thêm/sửa/xóa cột

Thêm ràng buộc (constraints)

Chuyển đổi dữ liệu sang cấu trúc mới

 Hiểu đơn giản: Migration giống như “lịch sử phiên bản (version control) cho database” – tương tự như Git quản lý code, migration quản lý schema.

Tại sao cần Migration?

Dễ dàng theo dõi các thay đổi của database.

Giúp làm việc nhóm: mọi người đều có cùng cấu trúc CSDL.

Hỗ trợ triển khai (deployment): từ máy dev → staging → production.

Có thể rollback (quay lui) nếu migration bị lỗi.

 #Code : Create table

public function up()
{
    Schema::create('students', function (Blueprint $table) {
        $table->id(); 
        $table->string('name', 100);
        $table->integer('age')->nullable();
        $table->string('class_id', 10)->nullable();
        $table->timestamps(); // created_at, updated_at
    });
}

public function down()
{
    Schema::dropIfExists('students');
}
