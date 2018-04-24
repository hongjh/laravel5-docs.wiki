### Illuminate Container
laravel 容器类
### 安装
```
composer require "illuminate/container"
```

### 使用说明
```PHP
if ( ! file_exists(__DIR__ . '/vendor/autoload.php'))
    throw new Exception("Autoload file not found.");

require __DIR__ . '/vendor/autoload.php';

$app = new Container();

// 以下三行 可选
// instance 方法绑定一个已存在的对象实例到容器，随后 调用 容器将总是返回给定的实例
Container::setInstance($app);
$app->instance('app', $app);
$app->instance('Illuminate\Container\Container', $app);

// instance 调用 容器将总是返回给定的实例, 跟 singleton 一样


// instance 调用 容器每次都会返回一个新的实例，
// 即：每个 app('Foo') 或 app()->make('Foo') 都要new一个实例
$app->bind('Foo', function() {
    return new Foo('DDDD');
});

$foo = $app->make('Foo');

$foo->hi();

// singleton 单例模式
$this->app->singleton('redis', function ($app) {
    $config = $app->make('config')->get('redis');
    // 这里修改为，默认使用phpredis
    return new RedisManager(Arr::pull($config, 'client', 'phpredis'), $config);
});

class Foo
{
    private $name;
    public function __construct($name)
    {
        $this->name = $name;
    }

    public function hi()
    {
        echo $this->name;
    }
}

```