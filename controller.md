# 控制器
* ## 简介

 控制器可以将相应的 HTTP 请求逻辑集合到一个类里面。控制器类一般存放在 source/application/controllers 目录下.

* ## 基础控制

 如下是一个基础控制器类的例子。在 Hunt 的默认安装中，所有的控制器都继承了控制器基类

```csharp
module application.controllers.user;

import hunt.application;

class UserController : Controller
{
	///must be here
	mixin MakeController;

	this()
	{
		// Constructor code
		//this.addMiddleware(new UserMiddleware());
	}

	@action
	void showProfile()
	{
		response.html("<h1>show profile </h1>");
	}

	override bool before() {
		return super.before;
	}

	override bool after() {
		return super.after;
	}
}

```
在执行action【showProfile】之前会执行before，执行之后会调用after。controller 默认有2个成员变量 request，response；分别是Request Response的实例。