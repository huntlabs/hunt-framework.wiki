## Add dependency for dub exec command
```bash
dub add hunt-entity
```

## Config ##
config file in hunt:
```bash
config/application.conf
```

set values:
```conf
hunt.database.default.driver=postgresql
hunt.database.default.host=127.0.0.1
hunt.database.default.port=5432
hunt.database.default.database=test
hunt.database.default.username=root
hunt.database.default.password=
hunt.database.default.charset=utf8
hunt.database.default.enabled=true
```

## Create model
source file:
```bash
source/app/model/User.d
```

source code:
```D
module app.model.User;

import hunt.entity;

@Table("users")
class User : Model
{
    mixin MakeModel;

    @AutoIncrement
    @PrimaryKey
    int id;

    string name;

    string email;
}
```

## Create Repository
Easy query result, we need to create UserRepository.
source file:
```bash
source/app/repository/UserRepository.d
```

source code:
```D
module app.repository.UserRepository;

import app.model.User;

import entity;

class UsersRepository : EntityRepository!(User, int)
{
}
```

## Query database result

easy to query.
```D
auto repository = new UserRepository;
auto user = repository.findById( id );

```

easy to delete.
```D
auto repository = new UserRepository;
repository.removeById( id );
```

easy to insert.
```D
auto repository = new UserRepository;
User user = new User;
user.name = "Brian";
user.email = "zoujiaqing@gmail.com";
auto user = repository.save( user );
repository.insert( user );
```

easy to update.
```D
auto repository = new UserRepository;
auto user = repository.findById( id );
user.name = "Brian1";
repository.save( user );
repository.update( user );
```
