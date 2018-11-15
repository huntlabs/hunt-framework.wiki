## Custom form model

```D
module app.form.LoginForm;

import hunt;

class LoginForm : Form
{
    string username;
    string password;
}
```

## Controller's Action

```D
@Action
string login(LoginForm loginForm)
{
    auto result = loginForm.getResult();
    // TODO
}
```