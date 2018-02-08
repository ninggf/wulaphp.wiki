## App类

使用wulaphp真的要瞅一瞅它的[源代码](https://github.com/ninggf/wulaphp/blob/master/wulaphp/app/App.php)。

除去之前文档中提到的`cfg`、`table`、`db`等方法，本文档注重讲解以下几个方法。

1. [res](#res)
2. [action](#action)
3. [url](#url)
4. [config](#config)
5. [dir2id](#dir2id)
6. [id2dir](#id2dir)
7. [redirect](#redirect)
8. [base](#base)
9. [assets](#assets)

## res
生成模块资源URL:
```php
$src = App::res('helloworld/views/test.js');
```
**注意**使用res时请忘记模块目录名，要使用模块的命名空间。

## action
生成模块控制器的URL:
```php
$url = App::action('helloworld\controllers\MathController::add');
```
假设`helloworld`模块的模块目录为`hello`，那么生成的URL:`hello/math/add`。

## url
生成控制器URL:
```php
$url = App::url('helloworld/math/add');
```
假设`helloworld`模块的模块目录为`hello`，那么生成的URL:`hello/math/add`。
**再次强调**使用**命名空间**不要使用**模块目录**。

## config
获取[Configuration]()配置:
```php
$cfg = App::config('default');
```
获取默认配置。

## dir2id
将模块目录转换为模块命名空间.
```php
$ns = App::dir2id('hello');
```
假设`helloworld`模块的模块目录为`hello`，那么`$ns`为`helloworld`。
## id2dir
将命名空间转换为模块目录.
```php
$dir = App::id2dir('helloworld');
```
假设`helloworld`模块的模块目录为`hello`，那么`$dir`为`hello`。

## redirect
跳转到相应的模块控制器.
```php
App::redirect('helloworld/math/add');
```
假设`helloworld`模块的模块目录为`hello`，那么将跳转到`hello/math/add`。如果你要跳转外部URL，请使用`Response::redirect()`。

## base
生成网站根目录下资源的URL。
```php
$url = App::base('a/b/c.png');
```

## assets
生成`assets`目录下资源的URL。
```php
$url = App::assets('a/b/c.png');
```