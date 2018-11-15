## Form

#### Define Object
```D
  To use Form Validation, a subclass must inherit from the 'Form' and mixin 'MakeValid',such as :
```
```D
class User : Form
{
	mixin MakeValid;

	@Min(2)
	@Max(10)
	int id;

	@Pattern(r"[\w+]")
	@Length(4,10)
	string name;

	@Email()
	string email;

	@NotEmpty()
	string addr;

	@AssertTrue("must be true")
	bool male;

	@Range(18,30)
	int age;
}
```
#### Do Valid
```D
        /// init object
        auto user = new User();
	user.id = 11;
	user.name = "001";
	user.email = "gaoxincheng@putao.com";
	user.age = 18;
        /// call `doValid` to make valid
	user.doValid();
        ///  You can get result by function `getResult` 
	auto context = user.getResult();
        assert(context.isValid == false);
        /// error message
        assert(context.json() = `{"addr":"may not be empty","id":"must be less than or equal to 10","male":"must be male","name":"must match [\\w+]"}`)
```

## Entity

TODO