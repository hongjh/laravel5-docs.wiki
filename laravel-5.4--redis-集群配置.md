####config/database.php 配置参考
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