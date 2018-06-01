# Cache
Support memory / redis / memcache / rocksdb

# Config
application.conf

memory:
```bash
cache.storage = memory
```
redis:
```bash
cache.storage = redis
cache.args = "127.0.0.1:6379"
```
# cache
````d
struct Student
{
	ulong 		ID;
	string 		name;
	string		address;
}

class Grade
{
	int 		gradeLevel;
	string  	gradeName;
	Student[]	arrStu;
}

auto cache = UCache.CreateUCache();

//string
cache.put!string("test" , "test");
string val = cache.get!string("test");

//student.
Student stu1;
stu1.ID = 1;
stu1.name = "tom";
stu1.address = "Tianlin Road 1016";
cache.put!Student("tom" , stu1);
auto stu = cache.get!Student("tom");

//Grade
Grade grade = new Grade();
grade.gradeLevel = 12;
grade.gradeName = "13";
grade.arrStu ~= stu1;
cache.put!Grade("13" , grade);
auto grade1 = cache.get!Grade("13");
````
# Use cache in Controller
```D
@Action
void index()
{
    cache.put!string("a", "AAA")

    response.html(cache.get!string("a"));
}
```

# Use cache object in other code
```D
import hunt;
import std.stdio : writeln;

Application.getInstace().cache.put!string("a", "Hello world!");
writeln(Application.getInstace().cache.get!string("a"));
```