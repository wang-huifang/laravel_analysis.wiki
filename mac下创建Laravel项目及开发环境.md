# 1、安装
## 1.1 服务器要求
Laravel框架有少量的系统要求，当然，Laravel Homestead 虚拟机满足所有这些要求：
* PHP版本 >= 5.5.9
* PHP扩展：OpenSSL
* PHP扩展：PDO
* PHP扩展：Mbstring
* PHP扩展：Tokenizer
## 1.2 安装Laravel

### 1.2.1 安装composer

Laravel使用Composer管理依赖，因此，使用Laravel之前，确保机器上已经安装Composer。

对于安装好brew使用下面命令即可完成composer的安装

`brew install composer`

没有安装好brew的依次执行下面的命令

`php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"`
`php composer-setup.php`
`php -r "unlink('composer-setup.php');"`

换源 全局配置

修改 composer 的全局配置文件

`composer config -g repo.packagist composer https://packagist.phpcomposer.com`

单个项目配置

修改当前项目的 composer.json 配置文件：

`composer config repo.packagist composer https://packagist.phpcomposer.com`

上述命令将会在当前项目中的 composer.json 文件的末尾自动添加镜像的配置信息（你也可以自己手工添加）：

"repositories": {
    "packagist": {
        "type": "composer",
        "url": "https://packagist.phpcomposer.com"
    }
}

以 laravel 项目的 composer.json 配置文件为例，执行上述命令后如下所示（注意最后几行）：

`{
    "name": "laravel/laravel",
    "description": "The Laravel Framework.",
    "keywords": ["framework", "laravel"],
    "license": "MIT",
    "type": "project",
    "require": {
        "php": ">=5.5.9",
        "laravel/framework": "5.2.*"
    },
    "config": {
        "preferred-install": "dist"
    },
    "repositories": {
        "packagist": {
            "type": "composer",
            "url": "https://packagist.phpcomposer.com"
        }
    }
}`

### 1.2.2 通过Laravel安装器
首先，通过Composer安装Laravel安装器：

`composer global require "laravel/installer=~1.1"`

请确定把~/.composer/vendor/bin 路径放置于您的 PATH 里， 这样 laravel 执行文件就会存在你的系统。

`sudo echo 'export PATH="~/.composer/vendor/bin:$PATH"' >> ~/.bash_profile`

`source ~/.bash_profile`

## 1.3 创建laravel项目

一旦安装完成后，就可以使用 laravel new 命令建立一份全新安装的 Laravel 应用，例如： `laravel new blog` 将会在当前目录下建立一个名为 blog 的目录， 此目录里面存放着全新安装的 Laravel 相关代码，此方法跟其他方法不一样的地方在于会提前安装好所有相关代码，不需要再通过 composer install 安装相关依赖，速度会快许多。
laravel new blog

通过 Composer Create-Project
你一样可以通过 Composer 在命令行执行 create-project 来安装 Laravel：

`composer create-project laravel/laravel --prefer-dist`

访问laravel，http://localhost/blog/public

指定laravel版本创建：

`composer create-project laravel/laravel=5.5.* --prefer-dist`

查看项目laravel版本

`php artisan --version`  laravel版本

## 1.4 运行laravel项目

1.配置nginx

在/usr/local/etc/nginx/nginx.conf 中配置

`server {

    listen 80;

    server_name blog;

    root /Library/WebServer/Documents/blog/public;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-XSS-Protection "1; mode=block";
    add_header X-Content-Type-Options "nosniff";

    index index.html index.htm index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass   127.0.0.1:9000;
        #fastcgi_pass unix:/var/run/php/php7.1-fpm.sock;
        #fastcgi_param  SCRIPT_FILENAME  /scripts$fastcgi_script_name;
        fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
        fastcgi_index index.php;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}`

重启nginx，` sudo nginx.  sudo nginx -s reload`

访问http://blog/

可能会报502，查看cd /usr/local/var/log/nginx. 查看error.log日志发现

[error] 19475#0: *31 kevent() reported that connect() failed (61: Connection refused) while connecting to upstream, client: 127.0.0.1, server: blog_test, request: "HEAD /photos H    TTP/1.1", upstream: "fastcgi://127.0.0.1:9000", host: "blog_test"

这个问题是由于php-fpm没有启动。

2.启动php-fpm

执行命令 `sudo php-fpm` 

1）可能会报错：没有/private/etc/php-fpm.conf， 
 
   此时需要sudo cp /private/etc/php-fpm.conf.default /private/etc/php-fpm.conf 

2）再次执行命令 `sudo php-fpm` 

可能会报 [13-Nov-2018 22:23:42] WARNING: Nothing matches the include pattern '/private/etc/php-fpm.d/*.conf' from /private/etc/php-fpm.conf at line 125.
[13-Nov-2018 22:23:42] ERROR: failed to open error_log (/usr/var/log/php-fpm.log): No such file or directory (2)
[13-Nov-2018 22:23:42] ERROR: failed to post process the configuration
[13-Nov-2018 22:23:42] ERROR: FPM initialization failed

这时需要执行
 
`cd php-fpm.d    `
`sudo cp www.conf.default www.conf  ` 

然后 sudo vim php-fpm.conf，修改php-fpm.conf文件，在文件中error_log  = /usr/local/var/log/php-fpm.log

3）再次执行命令 `sudo php-fpm`

https://blog.csdn.net/QFire/article/details/78680717?locationNum=1&fps=1

3。浏览器访问 http://blog 就可以访问了。