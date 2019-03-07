## Custom form model

```D
module app.form.LoginForm;

import hunt.framework;

class LoginForm : Form
{
    mixin MakeForm;
     
    @Length(6,20)
    string username;
    
    @Length(8,16)
    string password;
}
```

## Controller's Action

```D
@Action
string login(LoginForm loginForm)
{
    auto result = loginForm.valid();
    // TODO
    if(!result.isValid)
    {
       logError("Valid error message : " ,result.messages());
    }
}
```