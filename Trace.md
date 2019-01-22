# Config
application.conf

if hunt.zipkin.imfhost is set , then active to upload spans by imfclient.
```
hunt.zipkin.imfhost = 127.0.0.1
hunt.zipkin.imfport = 3004
```

# b3-propagation
using b3 API or httpclient API, we are tracing the all requests by using a unique traceId.
```
string strBody;
b3Get("http://www.baidu.com/" ,strBody);
``` 
