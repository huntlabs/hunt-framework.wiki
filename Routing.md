# Router

## 路径定义规则
1. 基本规则
```conf
#
# [GET,POST,PUT...]    path    controller.method
#
```
举例：
```conf
GET    /                 index.index
GET    /users            user.list
GET    /user/{id}        user.detail
GET    /user/{id<\d+>}   user.detail
```

2. 路径唯一

定义的路径不能有二义性

```conf
# 以下条目存在冲突
*		/home						index.show
GET		/home						index.index
```

3. 默认静态路径`/`

Router会根据情况自动添加以下路由，默认将`wwwroot`目录做为静态文件路径。

```
GET		/						staticDir:wwwroot
```

4. Index文件搜索

如果路由路径未完全匹配上Controller上的Action方法，则转去搜索静态文件，文件格式为`路径+默认静态文件`。默认静态文件如下：

```
index.html, index.htm, default.html, default.htm, home.html
```

## 默认配置文件
default route config file is:
```bash
config/routes
```

## 分组路由
if you want use advanced method, allow bind domain & directory go to config/application.conf find this option:
```conf
route.groups = admin:path:admincp, api:domain:api.example.com
```

you have create groups config files:
```bash
config/admin.routes
config/api.routes
```
