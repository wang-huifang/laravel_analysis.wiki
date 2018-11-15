
## 创建模型

创建模型实例的最简单方法是使用 Artisan 命令 make:model：

`php artisan make:model User`

如果要在生成模型时生成 数据库迁移，可以使用 --migration 或 -m 选项：

`php artisan make:model User --migration`

`php artisan make:model User -m`

使用php artisan make:model到指定目录, .表示app/目录中

`php artisan make:model ./Models/JdOrderCommissionShare --migration`

下面为数据迁移的例子：

`<?php`

`use Illuminate\Support\Facades\Schema;`
`use Illuminate\Database\Schema\Blueprint;`
`use Illuminate\Database\Migrations\Migration;`

`class CreateJdOrderCommissionSharesTable extends Migration`
`{`
    `/**`
     `* Run the migrations.`
     `*`
     `* @return void`
     `*/`
    `public function up()`
    `{`

        `Schema::create('jd_order_commission_shares', function (Blueprint $table) {`
            `$table->engine = 'InnoDB';`
            `$table->charset = 'utf8';`
            `$table->collation = 'utf8_general_ci';`
            `$table->comment = "订单佣金分成表";`

            `$table->increments('id');`
            `$table->string('order_id', 255)->nullable($value = false)->default("")->comment("订单id");`
            `$table->integer('order_type')->nullable($value = false)->default(0)->comment("订单状态");`
            `$table->dateTime('order_create_time')->nullable($value = false)->default("1970-01-01 00:00:00")->comment("订单创建时间");`
            `$table->integer('order_user_id')->nullable($value = false)->default(0)->comment("订单用户ID");`
            `$table->integer('order_user_member')->nullable($value = false)->default(0)->comment("订单用户在订单创建时刻会员等级");`
            `$table->integer('order_user_operator')->nullable($value = false)->default(0)->comment("订单用户在订单创建时刻运营商等级");`
            `$table->integer('user_id')->nullable($value = false)->default(0)->comment("受益用户ID");`
            `$table->integer('user_member')->nullable($value = false)->default(0)->comment("受益用户在订单创建时刻会员等级");`
            `$table->integer('user_operator')->nullable($value = false)->default(0)->comment("受益用户在订单创建时刻运营商等级");`
            `$table->decimal('estimat_commission', 10, 2)->nullable($value = false)->default("0.0")->comment("受益用户所获预估佣金（单位元）");`
            `$table->decimal('actual_commission', 10, 2)->nullable($value = false)->default("0.0")->comment("受益用户所获实际佣金（单位元）");`
            `$table->timestamps();`

            `$table->primary('id');`
            `$table->unique('user_id, order_id');`
            `$table->index('order_id');`
        `});`
    `}`

    `/**`
     `* Reverse the migrations.`
     `*`
     `* @return void`
     `*/`
    `public function down()`
    `{`
        `Schema::dropIfExists('jd_order_commission_shares');`
    `}`
`}`