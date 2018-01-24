# wulaphp是什么
wulaphp是一个可以快速进行WEB开发的高性能、模块化、可扩展的PHP MVC框架。她的名来自《异星战场》里那个速度极快的狗狗 - 乌拉(wula)，她真的很快！

她:
- 小巧，她是一个基于MVC设计模式的框架。
    - 她是一个composer包，可以通过composer进行引用
- 基于插件(plugin)机制提供无限扩展性.
- 利用模块(module)来合理组织你的应用.
- 提供扩展(extension)机制,将通用功能高度内聚。
- 允许自定义View模板，用你最熟悉的模板，一切都是那么亲切.
- 支持Annotation（注解）让编码不那么死板。
- 基于Trait为控制器(Controller)提供自定义特性,
    - SessionSupport
    - RbacSupport
    - ...
- 适度封装了数据库访问(Table,View)与简易的ORM.
    - 集成验证特性
- 支持所见即所得的URL路由及基于插件的的URL路由自定义功能.
    - 支持子模块
- 基于`apc`,`yac`,`xcache`提供运行时缓存，让应用在线上模式下飞起来.
- 基于redis提供分布式部署支持.
- 基于redis或memcached提供缓存支持.

是的我们又造了一个飞快的轮子！！

# 她最适合干啥
不是吹牛，wulaphp是通用WEB开发框架，用她可以开发任意类型的WEB应用。内置的分布式、缓存等特性让她可以更好的应对高并发应用；模块化让她应对大规模应用易如反掌。用她搞个CMS（[wulacms](https://github.com/ninggf/wulacms)）、论坛、电商、RESTful服务就是小菜一碟。她是快速开发的首选，外快利器。

# 使用wulaphp

wulaphp要求PHP的最低版本是5.6，7.0没测试过，最好的版本当然是7.1.x啦。具体的依赖信息请参考composer.json.

使用wulaphp需要你有一定的面向对象编程（OOP）知识，wulaphp是基于面向对象设计的，同时使用了PHP提供的一些比较高级的特性：

- [Trait](http://php.net/manual/zh/language.oop5.traits.php)
- [命名空间](http://php.net/manual/zh/language.namespaces.php)
- [类自动加载](http://php.net/manual/zh/language.oop5.autoload.php)
- [匿名函数](http://php.net/manual/zh/functions.anonymous.php)
- [SPL](http://php.net/manual/zh/spl.interfaces.php)
- [魔术方法](http://php.net/manual/zh/language.oop5.magic.php)
- 更多的[PHP知识](http://php.net/manual/zh/langref.php)


理解以上知识点有助于你更快更好的使用wulaphp。


迫不及待[立即开始](https://github.com/ninggf/wulaphp/wiki/Getting-Started)。