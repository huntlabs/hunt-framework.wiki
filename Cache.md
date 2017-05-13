# Cache
Support memory / memcache / redis

# Config
application.conf
```bash
cache.storage = memory
cache.prefix = huntcache_
cache.expire = 3600
```

# Use cache in Controller
```D
@Action
void index()
{
    cache.set("a", "AAA")

    response.html(cache.get("a"));
}
```

# Use cache object in other code
```D
import hunt;
import std.stdio : writeln;

Application.getInstace().cache.set("a", "Hello world!");
writeln(Application.getInstace().cache.get("a"));
```