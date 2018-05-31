## Config ##
config file in hunt:
```bash
config/application.conf
```

set values:
```conf
hunt.database.default.driver=postgresql
hunt.database.default.host=127.0.0.1
hunt.database.default.port=2345
hunt.database.default.database=test
hunt.database.default.username=root
hunt.database.default.password=
hunt.database.default.charset=utf8
hunt.database.default.prefix=
```

## Create model ##
source file:
```bash
source/app/model/User.d
```

source code:
```D
module app.model.User;

import entity;

@Table("users")
class Users : Entity
{
    @AutoIncrement
    @PrimaryKey
    int id;

    string name;

    string email;
}
```

## Create Repository ##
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

class UsersRepository : EntityRepository!(Users, int)
{
}
```

## Query database result ##

easy to query.
```D
auto repository = new UserRepository;
auto user = repository.findById( id );
```

easy to delete.
```D
auto repository = new UserRepository;
repository.remove( id );
```

easy to insert.
```D
auto repository = new UserRepository;
User user = new User;
user.name = "Brian";
user.email = "zoujiaqing@gmail.com";
auto user = repository.save( user );

logDebug(user.id);
```