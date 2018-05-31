# Introduce #
hunt framework view module is runtime render template engine, easy to use, like twig / jinja2.

# How to use #
# render string #
example:

my-template.html:
```html
<div>Hello, {{ name }}!</div>
```

Dlang code:
```D
@Action
string test()
{
    view.assign("name", "Brian");

    return view.render("my-template");
}
```

result:
```html
<div>Hello, Brian!</div>
```