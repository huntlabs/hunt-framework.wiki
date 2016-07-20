# Introduce #
Temple is a templating engine written in D, allowing D code to be embedded and executed in text files. The engine converts text to code at compile time, so there is zero overhead interpreting templates at runtime, allowing for very fast rendering.

Temple supports passing any number of arbitrary variables to templates, as well as nesting and yielding templates within each other, capturing blocks of template code, and optional fine-grain filtering of generated text (e.g for escaping generated strings/safe strings).

# How to use #
# render string #
example:

```D

auto layout = compile_temple!"hello {{var.username}} ";
auto context = new TempleContext();
context.username = "viile";
writeln(layout.toString(context));

```
result:

```D
hello viile
```

# render file #
example:

main.html:

```D

<html>
{{ render!"header.html"}}
{{ yield }}
{{ render!"footer.html"}}
</html>

```

header.html:

```D
here is header html {{ var.name }}
```

footer.html:

```D
here is footer html {{ var.name }}
```

body.html:

```D
here is body html {{ var.name }}
```

```D
auto layout = compile_temple_file!"main.html";
auto child = compile_temple_file!"body.html" 
auto composed = layout.layout(&child);
auto context = new TempleContext();
context.name = "viile";
writeln(composed.toString(content));
```

result:

```D
<html>
here is header html viile
here is body html viile
here is footer html viile
</html>
```

# render file in controller #
```D
 this.view.setLayout!"layouts/main.dhtml"();	
 this.view.test = "viile";
 this.view.username = "viile";
 this.view.header = "donglei header";
 this.view.footer = "footer";
 this.render!"content.dhtml"();
```


# More #
more infomation please click [temple](https://github.com/dymk/temple)