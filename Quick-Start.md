## Create empty project `myproject` using `dub`

```bash
# dub init myproject
```

## Add `Hunt Framework` dependency for your project

```bash
# cd myproject/
# dub add hunt-framework
```

## Remove `source/app.d`

```bash
# rm -rf source/app.d
```

## Create your project main file `source/main.d` and install some soruce code

```D
import hunt.framework;

void main(string[] args)
{
    app().run(args);
}
```

## Create controller file `source/app/controller/MyController.d`

```D
module app.controller.MyController;

import hunt.framework;

class MyController : Controller
{
    mixin MakeController;

    @Action
    string test()
    {
        return "Hello world!";
    }
}

```

## Add config file to `config/application.conf`
```conf
http.address = 127.0.0.1
http.port = 8080
```

## Add route config to `config/routes`

```bash
GET    /    my.test
```

## Add `executable` to your dub.json

```json
"targetType": "executable"
```

## Build your project

```bash
# dub run
```

## View your project using web browser

```text
http://127.0.0.1:8080
```