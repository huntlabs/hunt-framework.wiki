# Role-based authorization

See https://github.com/dicoth/dicoth

### Define a AuthorizingRealm
```d
class AdminCmsRealm : AuthorizingRealm {
    override
    bool supports(AuthenticationToken token) {
        JwtToken jt = cast(JwtToken)token;
        return jt !is null;
    }

    override protected AuthenticationInfo doGetAuthenticationInfo(AuthenticationToken token) {
        string tokenString = token.getPrincipal();
        string username = JwtUtil.getUsername(tokenString);

        // To retrieve the user info from username 

        // Valid the user using JWT 
        if(JwtUtil.verify(tokenString, username, userModel.password)) {
                SimpleAuthenticationInfo info = new SimpleAuthenticationInfo(userModel, credentials, getName());
                return info;
        } else {
            throw new WrongPasswordException(username);
        }
    }

    override protected AuthorizationInfo doGetAuthorizationInfo(PrincipalCollection principals) {        
        User user = cast(User) principals.getPrimaryPrincipal();
        if(user is null) {
            warning("no principals");
            return null;
        }

        SimpleAuthorizationInfo info = new SimpleAuthorizationInfo();

        // To retrieve all the roles for the user from database
        Role[] userRoles = roleRep.getUserRoles(user.id);
        ....
        // Recording the permissions based on each role
        foreach(Role r; userRoles) {
            // roles
            info.addRole(r.name);

            // permissions
            info.addStringPermission("*");              // for administrator
            info.addStringPermission("permission");     // specific permission
        }
        return info;
    }
}
```

### Add a new AuthServiceProvider

```d
class DicothAuthServiceProvider : AuthServiceProvider
{
    override void register() {
        serviceContainer().register!(AuthorizingRealm, AdminCmsRealm).newInstance;
    }
}
```

### Register the AuthServiceProvider
```d
app.register!DicothAuthServiceProvider; 
```
