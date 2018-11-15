## Custom form model

```D
module app.form.LoginForm;

import hunt;

class LoginForm : Form
{
    mixin MakeValid;
     
    @Length(6,20)
    string username;
    
    @Min(8)
    @Max(16)
    string password;
}
```

## Controller's Action

```D
@Action
string login(LoginForm loginForm)
{
    loginForm.doValid();
    auto result = loginForm.getResult();
    // TODO
    if(!result.isValid)
    {
       logError("Valid error message : " ,result.json());
    }
}
```