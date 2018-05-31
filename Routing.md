# Router
## Config:
default route config file is:
```bash
config/routes
```
config is unix-like file design, example:
```bash
GET    /                 index.index
GET    /users            user.list
GET    /user/{id}        user.detail
GET    /user/{id<\d+>}   user.detail
```
PS: this mean is position to index Controller's index action.

if you want use advanced method, allow bind domain & directory go to config/application.conf find this option:
```conf
route.groups = admin:path:admincp, api:domain:api.example.com
```

you have create groups config files:
```bash
config/admin.routes
config/api.routes
```
