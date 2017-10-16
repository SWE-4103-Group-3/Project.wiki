Templating is an important part of many web applications. They allow for reuse of static HTML while allowing dynamic HTML to be rendered based on input data. A template specifies rules that define how they will be rendered.

An example of a simple templating engine:  
```
String.format("Hello, I am %d years old", 30);
```

In this example, the template 
```java
"Hello, I am %d years old"
```
is combined with the data
```java
30
```
to generate the content
```
Hello, I am 30 years old
```

# Jtwig
Jtwig was chosen as it is much easier to use than many other templating engines; however, it still has all of the necessary utilities. The syntax was created such that anybody would be able to understand what is happening even if they haven't used Jtwig or even a templating engine before.

The key features according to Jtwig
> * Small learning curve with few familiar syntactic constructs, in fact, for Java developers, Jtwig represents a small deviation from Java syntax;
> * Code island based syntax, making it easier to read when mixed with presentation content;
> * Powerful modularization mechanism;
> * Great expressive power with the capability to create logical complex templates;

## Variables
In twig, variables are surrounded by `{{` and `}}` for example:
```html
Welcome back, {{ user.username }}
```
In the above example, the variable was `user`. By doing `user.username`, Jtwig will automatically call the getter. Jtwig has a lot of other useful features for variables such as dictionaries, lists, etc.

## Tags
Tags provide logic for the rendering process. They are surrounded by `{%` and `%}` and have many purposes such as control statements or expression evaluation.

### Flow Control
#### if
```html
{% if (expression) %}
<h1>Rendered if expression is true</h1>
{% elseif (anotherExpression) %}
<h1>Rendered if anotherExpression is true</h1>
{% else %}
<h1>Rendered if the expressions aren't true</h1>
{% endif %}
```
Usually, expressions are used to check if things exist however likely support operators such as `in`, `>` `==`, `!=`, etc.

#### for
```html
<ul>
{% for athlete in athlete_list %}
    <li>{{ athlete.name }}</li>
{% endfor %}
```
```html
{% for key, value in map %}
    <h1>{{ key }}: {{ value }}</h1>
{% endfor %}
</ul>
```
Jtwig also has many loop helper variables such as `length`, `index`, `index0`, `first`, `last` which are accessed by `loop.<variable>`.

### Modularization
#### Include
This tag loads and renders a template with the current context (ie. it has access to all of the variables, js, css, etc). The general usage is `{% include 'foo.twig' %}`. This tag allows for pieces of html to be included multiple times in different files.
```html
# foo.twig
<h1>Foo</h1>
{% include 'bar.twig' %}
```
```html
# bar.twig
<h1>Bar</h1>
```
`foo.twig` renders to
```html
<h1>Foo</h1>
<h1>Bar</h1>
```
#### Extends
This tags allows one template to extend another template. Thi is similiar to extending classes in Java; however, child templates redifine `blocks` instead of methods. The general usage is `{% extends 'bar.twig' %}`. `super()` allows child blocks to include what is within the parent block.
```html
# bar.twig
<h1>This is rendered!</h1>

{% block one %}
<h1>Bar One</h1>
{% endblock %}

{% block two %}
<h1>Bar Two</h1>
{% endblock %}

{% block three %}
<h1>Bar Three</h1>
{% endblock %}
```
```html
# foo.twig
{% extends 'bar.twig' %}

{% block two %}
<h1>Foo Two</h1>
{% endblock %}

<h1>Not rendered!</h1>

{% block three %}
{% super() %}
<h1>Foo Three</h1>
{% endblock %}
```
`foo.twig` renders to something like this
```html
<h1>This is rendered</h1>
<h1>Bar One</h1>
<h1>Foo Two</h1>
<h1>Bar Three</h1>
<h1>Foo Three</h1>
```

# Conclusion
This tutorial covered the basic functionality. This may be all of the information you need; however, the actual documentation can be found [here](http://jtwig.org/documentation/reference).