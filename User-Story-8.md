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

 #Code : 
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('users', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('email')->unique();
            $table->timestamp('email_verified_at')->nullable();
            $table->string('password');
            $table->rememberToken();
            $table->timestamps();
        });

        Schema::create('password_reset_tokens', function (Blueprint $table) {
            $table->string('email')->primary();
            $table->string('token');
            $table->timestamp('created_at')->nullable();
        });

        Schema::create('sessions', function (Blueprint $table) {
            $table->string('id')->primary();
            $table->foreignId('user_id')->nullable()->index();
            $table->string('ip_address', 45)->nullable();
            $table->text('user_agent')->nullable();
            $table->longText('payload');
            $table->integer('last_activity')->index();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('users');
        Schema::dropIfExists('password_reset_tokens');
        Schema::dropIfExists('sessions');
    }
};
