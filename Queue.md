### 1. General Queue
> Support for RabbitMQ and the other Message queue based amqp2.0 protocal .
### 2. Configuration
> application.conf

```bash
bool enabled = false;
string host = "127.0.0.1";
string username = "guest";
string password = "guest";
ushort port = 5672;
uint timeout = 15000;
```
### 3.How to use 
1. producer

```bash
string message = "hello world";
AbstractQueue queue  = messageQueue();
queue.push("my-queue", cast(ubyte[])message);
```

2. consumer

```bash
string ChannelName = "my-queue";
AbstractQueue queue  = messageQueue();
queue.addListener(ChannelName, (ubyte[] message) {
            string msg = cast(string)message;
            writeln("Received message: %s", msg);
        });
```