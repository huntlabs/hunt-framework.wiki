# Cache

## 1. General Cache
> Support:  memory & redis

### step1. To configure cache
> application.conf

memory:
```bash
cache.enabled = true
cache.adapter = memory
cache.prefix = cache:
cache.expire = 3600
cache.useSecondLevelCache = false
```
redis:
```bash
cache.enabled = true
cache.adapter = redis
cache.prefix = cache:
cache.expire = 3600
cache.useSecondLevelCache = false

# Redis
redis.enabled = true
redis.prefix = app:
redis.host = 127.0.0.1
redis.port = 6379
redis.database = 0
redis.password = 
redis.timeout = 0
```
## setp2. How to use cahe
````d
module app.TestCache;

import hunt.framework;

class TestCache
{
    void set()
    {
        // Set string
        Application.instance().cache().set("test", "1", 60);

        // Set Struct
        TestStruct testStruct;
        testStruct.id = 1;
        testStruct.name = "test";
        Application.instance().cache().set("testStruct", testStruct, 60);
    }

    void get()
    {
        string str = Application.instance().cache().get("test");
        TestStruct testStruct = Application.instance().cache().get!TestStruct("testStruct");
    }

    void has()
    {
        bool isExist1 = Application.instance().cache().hasKey("test");
        bool isExist2 = Application.instance().cache().hasKey("testStruct");
    }

    void remove()
    {
        bool isSuccess1 = Application.instance().cache().remove("test");
        bool isSuccess2 = Application.instance().cache().remove("testStruct");
    }
}

struct TestStruct
{
    int id;
    string name;
}
````
