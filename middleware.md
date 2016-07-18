# 中间件Middleware
* ## 简介

 HTTP 中间件为过滤访问你的应用的 HTTP 请求提供了一个方便的机制。

* ## 定义中间件

 所有的中间件都要集成IMiddleware 并实现name和onProcess方法。假如只允许客户端IP=="10.1.11.31"才能访问，其他的都禁止；如下所示：

```csharp
import hunt.application.middleware;

///ip filter
class IpFilterMiddleware : IMiddleware{

	override string name() {
		return IpFilterMiddleware.stringof;
	}
        //返回true继续执行以后代码,false 终止执行
	override bool onProcess(Request req,Response res) {
		if(req.clientIp == "10.1.11.31")
		{
			return true;
		}
		return false;
	}
}

```

* ## 定义中间件

 * 注册全局中间件

   首先集成AbstractMiddlewareFactory类实现getMiddlewares方法，全局中间件再此处注册；并将此工厂类注册到应用中。
 
```csharp
class MiddlewareFactory : AbstractMiddlewareFactory
{
	override IMiddleware[] getMiddlewares()
	{
		IMiddleware[] _list;
		_list ~= new IpFilterMiddleware();
		return _list;
	}
}

static this()
{
    auto app = Application.app();
    app.setMiddlewareFactory(new MiddlewareFactory());
}
```

* 注册controller中间件

注册到controller的中间件，在每一次调用内部action的时候都会执行一遍，注册方法如下。

```csharp
class UserController : Controller
{
	///must be here
	mixin MakeController;

	this()
	{
		// Constructor code
		this.addMiddleware(new UserMiddleware());
		this.addMiddleware(new CheckIdMiddleware());
	}
.....
```

* 注册action中间件

以注解的形式注册到action上的中间件，在调用action的时候都会执行一遍；此处注册的是中间件类名，注册方法如下。

```csharp

	@action
	@middleware(CheckAgeMiddleware.stringof)
	void showProfile()
	{
        }
.....
```

