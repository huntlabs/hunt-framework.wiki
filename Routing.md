# Router

## path definition rules
Basic rule
```conf
#
# [GET,POST,PUT...] path controller.method
#
```
Example:
```conf
GET / index.index
GET /users user.list
GET /user/{id} user.detail
GET /user/{id<\d+>} user.detail
```

2. The path is unique

The defined path cannot be ambiguous

```conf
#The following entry conflicts
* /home index.show
GET /home index.index
```

3. Default static path `/`

The Router automatically adds the following routes according to the situation. By default, the `wwwroot` directory is used as the static file path.

```
GET / staticDir: wwwroot
```

4. Index file search

If the routing path does not exactly match the Action method on the Controller, go to Search for a static file with the file format `path + default static file `. The default static file is as follows:

```
Index.html, index.htm, default.html, default.htm, home.html
```

## Default Profile
Default route config file is:
```bash
config/routes
```

## Packet Routing
If you want use advanced method, allow bind domain & directory go to config/application.conf find this option:
```conf
route.groups = admin:path:admincp, api:domain:api.example.com
```

You have create groups config files:
```bash
config/admin.routes
config/api.routes
```