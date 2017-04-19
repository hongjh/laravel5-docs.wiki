### 创建应用
1. 下载安装命令

    ```
    composer global require "laravel/installer"
    ```
2. 生成应用
    ```
    laravel new 应用名称   
    ```
    
### 登陆注册    
1. 生成登陆代码
    ```
    php artisan make:auth
    ```
2. 配置.env里面 DB_DATABASE, DB_USERNAME, DB_PASSWORD 3个字段

    ```
    DB_CONNECTION=mysql
    DB_HOST=127.0.0.1
    DB_PORT=3306
    DB_DATABASE=sttv-admin
    DB_USERNAME=root
    DB_PASSWORD=123456
    ```
3. 生成mysql表
    
    `php artisan migrate`
    
    > laravel 5.4 使用了 utf8mb4，如果你使用了mysql v5.7.7以下，请在
    > AppServiceProvider加上以下代码 Schema::defaultStringLength(191)
    > 官方链接说明了如何修复
    > https://laravel.com/docs/master/migrations#creating-indexes
    > InnoDB有单个索引最大字节数 768 的限制, utf8mb4 maxbytes=4  191*4=764 刚好小于768

    ```
    use Illuminate\Support\Facades\Schema;
    
    public function boot()
    {
        Schema::defaultStringLength(191);
    }
    ```
4. 注册与登陆

    ` https://youdomain.com/register `
    ` https://youdomain.com/login `
    
    
#### 生成curd权限类
```
php artisan make:policy PostPolicy --model=Post
php artisan make:policy PostPolicy
```
> 会生成对应的 app\Policies\PostPolicy.php 文件    
    

### 补充说明
key 768 long 错误

字符集从utf8转到utf8mb4之后，最容易引起的就是索引键超长的问题。

对于表行格式是 COMPACT 或  REDUNDANT ，InnoDB有单个索引最大字节数 768 的限制，而字段定义的是能存储的字符数，比如  VARCHAR(200) 代表能够存200个汉字，索引定义是字符集类型最大长度算的，即 utf8 maxbytes=3, utf8mb4 maxbytes=4，算下来utf8和utf8mb4两种情况的索引长度分别为600 bytes和800bytes，后者超过了768，导致出错： Error 1071: Specified key was too long; max key length is 767 bytes 。

COMPRESSED 和 DYNAMIC 格式不受限制，但也依然不建议索引太长，太浪费空间和cpu搜索资源。
   