生成软链到public目录
> windows 软链指令 mklink

```
php artisan storage:link
```

FTP驱动配置 - 配置文件 filesystems.php 并没有提供示例配置
```
'ftp' => [
    'driver'   => 'ftp',
    'host'     => 'ftp.example.com',
    'username' => 'your-username',
    'password' => 'your-password',

    // Optional FTP Settings...
    // 'port'     => 21,
    // 'root'     => '',
    // 'passive'  => true,
    // 'ssl'      => true,
    // 'timeout'  => 30,
],
```



###文件上传
> 自动生成文件名，通过对文件内容进行MD5实现，不适合大文件

```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Http\Controllers\Controller;

class UserAvatarController extends Controller
{
    /**
     * 更新用户头像.
     *
     * @param  Request  $request
     * @return Response
     * @translator laravelacademy.org
     */
    public function update(Request $request)
    {
        $path = $request->file('avatar')->store('avatars');

        return $path;
    }
}
```

```
$path = Storage::putFile('avatars', $request->file('avatar'));
```

指定文件名
```
$path = $request->file('avatar')->storeAs(
    'avatars', $request->user()->id
);

$path = Storage::putFileAs(
    'avatars', $request->file('avatar'), $request->user()->id
);

$path = $request->file('avatar')->store(
    'avatars/'.$request->user()->id, 's3'
);
```