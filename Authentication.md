# Security
* ## 简介

 为后台验证，提供基于用户、角色、权限的简易对接接口，**权限即时更新**。

* ## 定义数据代理



```D
import hunt.framework.security.acl;

class MyAuthenticateProxy:AuthenticateProxy
{
	Role[] getAllRoles()
	{
		auto role = new Role(1 , "admin");
		role.addPermissionIds(1);
		return [role];
	}

	Permission[] getAllPermissions()
	{
		auto per = new Permission(1 , "index.index" , "首页");
		return [per];
	}

	User[] getAllUsers(int[] userIds)
	{
		auto user = new User(1);
		user.addRoleIds(1);
		return [ user ];
	}
}
```

* ## 注册数据代理及中间件 

```D
import hunt.framework; 
import hunt.framework.security.acl;
  
void main()
{
    //default admin api
    app().accessManager.initAuthenticateProxy(new MyAuthenticateProxy());
    app().addGroupMiddleware(new AuthenticateMiddleware("index.login"));
}
```

* ## 验证通过设置

```D
    @Action 
    string login()
    {   
        auto u = app().accessManager.user;
        if( u is null)
           app().accessManager.addUser(1);        
        return "login ok";
    }
```
* ## 权限修改刷新
当涉及有权限操作更新时，必须调用该接口。则系统会在下次检测权限时重新加载所有权限、所有角色、当前有效的用户，即数据代理。
```D
    @Action 
    string refresh()
    {   
        app().accessManager.refresh();        
        return "modify suc";
    }
```