`php artisan list`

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


要运行应用中所有未执行的迁移，可以使用 Artisan 命令提供的 migrate方法:

`php artisan migrate`

在生产环境中强制运行迁移 有些迁移操作是毁灭性的，这意味着它们可能造成数据的丢失，为了避免在生产环境数据库中运行这些命令，你将会在运行这些命令之前被提示并确 认。想要强制运行这些命令而不被提示，可以使用 --force  标记:

`php artisan migrate --force`
 
回滚迁移

想要回滚最新的一次迁移”操作“，可以使用rollback   命令，注意这将会回滚最后一批运行的迁移，可能包含多个迁移文件:

`php artisan migrate:rollback`

你也可以通过rollback命令上提供的step选项来回滚指定数目的迁移，例如，下面的命令将会回滚最后五条迁移:

`php artisan migrate:rollback --step=5`

migrate:reset命令将会回滚所有的应用迁移:

`php artisan migrate:reset`

在单个命令中回滚 & 迁移

migrate:refresh命令将会先回滚所有数据库迁移，然后运行 migrate  命令。这个命令可以有效的重建整个数据库:

`php artisan migrate:refresh // 重建数据库并填充数据...`
`php artisan migrate:refresh --seed`

当然，你也可以回滚或重建指定数量的迁移 —— 通过refresh命令提供的step选项，例如，下面的命令将会回滚或重建最后五条迁移:

`php artisan migrate:refresh --step=5`

删除所有表 & 迁移

migrate:fresh命令将会先从数据库中删除所有表然后执行  migrate 命令:

`php artisan migrate:fresh`
`php artisan migrate:fresh --seed`

## 单元测试

测试用例： `php artisan make:test Feature\JdOrderBonusTest`

测试命令 `phpunit `