## Laravel 5.5使用phpunit提示command not found


`vi ~/.bashrc`

在文件尾部添加： `export PATH="~/.composer/vendor/bin:vendor/bin:$PATH"`

接着：`source ~/.bashrc`

## 问题2

➜  blog_test phpunit

PHPUnit 6.5.13 by Sebastian Bergmann and contributors.

..E.                                                                4 / 4 (100%)

Time: 109 ms, Memory: 12.00MB

There was 1 error:

1) Tests\Feature\UserMemberTest::testExample

InvalidArgumentException: Unable to locate factory with name [default] [Database\Factory\UserMemberFactory].

/Library/WebServer/Documents/blog_test/vendor/laravel/framework/src/Illuminate/Database/Eloquent/FactoryBuilder.php:248

/Library/WebServer/Documents/blog_test/vendor/laravel/framework/src/Illuminate/Database/Eloquent/Concerns/GuardsAttributes.php:122

/Library/WebServer/Documents/blog_test/vendor/laravel/framework/src/Illuminate/Database/Eloquent/FactoryBuilder.php:260

/Library/WebServer/Documents/blog_test/vendor/laravel/framework/src/Illuminate/Database/Eloquent/FactoryBuilder.php:185

/Library/WebServer/Documents/blog_test/tests/Feature/UserMemberTest.php:18

这个问题是由于没有引入类。

Faker 文件在vendor/fzaninotto/faker/src/Faker/Generator.php 只可以用这个理声明的
