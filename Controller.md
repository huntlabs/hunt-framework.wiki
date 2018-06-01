# 控制器
## 简介

 控制器可以将相应的 HTTP 请求逻辑集合到一个类里面。控制器类一般存放在 source/app/controller/ 目录下.

## 基础控制

 如下是一个基础控制器类的例子。在 Hunt 的默认安装中，所有的控制器都继承了控制器基类

```D
module app.controller.UserController;

import hunt;

class UserController : Controller
{
   // must be here
   mixin MakeController;

   this() {
      // Constructor code
      this.addMiddleware(new UserMiddleware());  // 中间件注入
   }

   // 通过@Action标识动作
   @Action
   string profile() {
      return "show profile.";
   }

   // 方法名以Action结尾时，可自动识别为动作
   Response loginAction() {
      return new Response("login...");
   }

   // 在Action执行之前被调用
   override bool before() {
      return super.before();
   }

   // 在Action执行之后被调用
   override bool after() {
      return super.after();
   }
}

```

## Request和Response

controller 默认有2个成员变量 request和response，其类型分别为[Request](https://github.com/huntlabs/hunt/wiki/request)和[Response](https://github.com/huntlabs/hunt/wiki/response)。


## Action返回类型

控制器里的Action方法支持多种返回类型

1. 返回`string`
```D
@Action string showString()
{
    return "Hello world.";
}
```
2. 返回`数值类型`，如int、float等
```D
@Action int showInt()
{
    return 2018;
}
```
3. 返回`void`
```D
@Action void showString()
{
    // do nothing;
}
```
4. 返回`bool`
```D
@Action bool showBool()
{
    return true;
}
```
5. 返回`Response`
```D
@Action Response showResponse()
{
    return new Response("Hello world.");
}
```
6. 返回`JsonResponse`
```D
@Action JsonResponse testJson2()
{
    JSONValue company;
    company["name"] = "Putao";

    JsonResponse res = new JsonResponse(company);
    return res;
}
```
7. 返回`RedirectResponse`
```D
@Action RedirectResponse testRedirect()
{
    RedirectResponse r = new RedirectResponse("https://www.putao.com/");
    return r;
}
```