# 请求Request
* ## 简介

 返回的是一个Http 请求对象，

* ## 基础使用

 在action中可以直接调用如下方法，获取请求的一些信息。

```D
request.method; //return GET or POST
request.path; //return /path/to/request
request.GET; //return all get params
request.POST; //return all post params
request.FILES; //return all files params

request.get!int("uid"); ///fetch uid as int from get params
request.post!int("uid"); ///fetch uid as int from post params

request.session().get('key'); ///return session value
request.cookie().get('name'); // return a cookie value

request.clientIp; ///

```

更多的使用方法请参考hunt框架下的【source/hunt/http/request.d】文件