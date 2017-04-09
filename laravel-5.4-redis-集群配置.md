#### config/database.php 配置参考
```
    'redis' => [
        'client' => 'predis',
        'options' => [
            // 本地 Redis 集群必要参数
            'cluster' => 'redis', 
            'prefix' => sprintf('%s:', env('APP_FLAG')),
        ],
        
        'clusters' => [
            'default' => [
                sprintf('%s:%d', env('REDIS_HOST'), env('REDIS_PORT'))
            ], 
        ]
    ],
```

#### 源码参考

>Illuminate\Redis\Connectors\PredisConnector 
决定了 clusters里面配置方法

```
// array_values($config) 
public function connectToCluster(array $config, array $clusterOptions, array $options)
{
    $clusterSpecificOptions = Arr::pull($config, 'options', []);

    return new PredisClusterConnection(new Client(array_values($config), array_merge(
        $options, $clusterOptions, $clusterSpecificOptions
    )));
}
```

### Predis 示例
```
use Predis\Client;
function test()
{
    $parameters = [
        '10.20.120.66:7001',   
    ]; 
    
    $parameters2 = [
        '10.20.120.66:7001', 
        '10.20.120.66:7002', 
        '10.20.120.66:7003', 
        '10.20.120.67:7001', 
        '10.20.120.67:7002', 
        '10.20.120.67:7003',    
    ];  

    $options    = [
        'cluster' => 'redis',
        'prefix' => 'sttv:',
    ];

    $redis = new Client($parameters, $options);
    $redis->set('hello', 'world');
    echo $redis->get('hello');
}

```