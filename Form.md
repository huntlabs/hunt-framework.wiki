## Custom form model

```D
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