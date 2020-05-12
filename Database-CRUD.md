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
int id = 100;
string name = "hunt";
auto repository = new UserRepository;
auto user = repository.findById( id );

import hunt.entity.domain.Condition;
auto user1 = repository.find(new Condition("%s = %s AND %s = %s", repository.Field.id, id, repository.Field.name, name));
```

easy to delete.
```D
int id = 100;
auto repository = new UserRepository;
repository.removeById( id );
```

easy to insert.
```D
auto repository = new UserRepository;
User user = new User;
user.name = "Hunt";
user.email = "zoujiaqing@gmail.com";
auto user = repository.save( user );
repository.insert( user );
```

easy to update.
```D
int id = 100;
auto repository = new UserRepository;
auto user = repository.findById( id );
user.name = "Hunt-framework";
repository.save( user );
repository.update( user );
```
