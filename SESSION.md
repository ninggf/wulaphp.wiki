# 开启会话
会话（SESSION）是现代WEB应用必不可少的功能之一，wulaphp内置的会话由类`\wulaphp\io\Session`实现。更多输入输出相关内容请传送到[IO](https://github.com/ninggf/wulaphp/wiki/IO)

在wulaphp中使用会话很简单，只需为Controller添加SessionSupport特性即可. 眼见为实。

## 简单尝鲜

我们实现一个小功能以演示会话的应用：

1. 创建`helloworld\controllers\SessDemoController`:
```php
<?php
namespace helloworld\controllers;

use wulaphp\mvc\controller\Controller;
use wulaphp\mvc\controller\SessionSupport;

class SessDemoController extends Controller {
	use SessionSupport;

	public function index() {
		return ['name' => $_SESSION['name']];
	}

	public function set() {
		$_SESSION['name'] = 'Leo Ning';

		return 'ok';
	}
}
```
2. 访问`helloworld/sess-demo/set`
3. 访问`helloworld/sess-demo/`,你将看到:
```json
{"name":"Leo Ning"}
```

**就是这么简单的, 原汁原味的PHP会话操作方式**

## 登录实战

1. 修改`helloworld\controllers\UserController`添加SessionSupport特性
```php
class UserController extends Controller {
	use SessionSupport;
```
2. 添加方法login(简单到令人发指).
```php
public function login() {
    //从SESSION中读取errorInfo数据同时删除.
    $data['errorInfo'] = sess_del('errorInfo');

    return view($data);
}
```
3. 添加视图`user/login.tpl`：
```html
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>登录</title>
</head>
<body>
	<form action="{'helloworld/user/login'|app}" method="POST">
		<table>
			{if $errorInfo}
				<tr>
					<td colspan="2" style="color: red">{$errorInfo}</td>
				</tr>
			{/if}
			<tr>
				<td>用户名</td>
				<td>
					<input type="text" name="username"/>
				</td>
			</tr>
			<tr>
				<td>密码</td>
                <td>
					<input type="password" name="passwd">
				</td>
			</tr>
			<tr>
				<td colspan="2">
					<input type="submit" value="登录">
				</td>
			</tr>
		</table>
	</form>
</body>
</html>
```
4. 添加方法loginPost处理登录
```php
public function loginPost() {
    //读取表单数据
    $username = rqst('username');
    $passwd   = rqst('passwd');
    if (!$username || !$passwd) {
        $_SESSION['errorInfo'] = '用户名或密码为空';
        App::redirect('helloworld/user/login');
    }

    $userTable = App::table('user');
    //取用户数据并将其转换为array
    $user = $userTable->get(['username' => $username])->ary();
    if (!$user) {
        $_SESSION['errorInfo'] = '用户不存在';
        App::redirect('helloworld/user/login');
    }
    if ($user['hash'] != md5($passwd)) {
        $_SESSION['errorInfo'] = '用户名或密码错误';
        App::redirect('helloworld/user/login');
    }
    $_SESSION['userInfo'] = $user;
    App::redirect('helloworld/user/admin');
}
```
5. 添加方法admin
```php
public function admin() {
    //从SESSION中读取userInfo.
    $data['userInfo'] = sess_get('userInfo', []);
    if (!$data['userInfo']) {
        App::redirect('helloworld/user/login');
    }

    return view($data);
}
```
6. 添加视图`user/admin.tpl`
```html
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>欢迎{$userInfo.nickname}</title>
</head>
<body>
	欢迎{$userInfo.nickname},<a href="{'helloworld/user/logout'|app}">退出</a>
</body>
</html>
```
7. 添加logout方法
```php
public function logout() {
    sess_del('userInfo');
    App::redirect('helloworld/user/login');
}
```

一个简单的登录功能就完成了，用[连接数据库](https://github.com/ninggf/wulaphp/wiki/连接数据库)一节中创建的用户(默认的密码是123321哦)去登录一下试试吧。

说明:
1. `sess_del`函数为wualphp提供的会话快捷操作函数
    * sess_del 取值并删除
    * sess_get 取值
2. `{'helloworld/user/login'|app}` `app`是wulaphp提供的Smarty模板修饰器(modifier)
    * 模板中的模块控制器的URL都应使用app修饰器，因为模块的目录名是可变的
3. `rqst` 读取POST和GET数据,同时还有`irqst`,`frqst`等更多请参考
[IO](https://github.com/ninggf/wulaphp/wiki/IO)与
[表单](https://github.com/ninggf/wulaphp/wiki/表单).
4. 当我们以POST方法请求`helloworld/user/login`时loginPost方法的优先级大于login方法.

## 接下来
1. 了解wulaphp提供的神奇的[插件机制](https://github.com/ninggf/wulaphp/wiki/插件机制).
2. 更深入wulaphp,来看一下她是如何[处理请求](https://github.com/ninggf/wulaphp/wiki/请求处理).

> 强烈建议先了解[插件机制](https://github.com/ninggf/wulaphp/wiki/插件机制).