By default, there will be some additional handlers activated for special attributes.
This can be [configured](Advanced-Usage).

## `NestingHandler`

It often happens that the structure of a multidimensional dataset matches up with the document structure.
In this case it can become laborious to repeatedly provide the same long path for attributes.
Instead, you can use the `NestingHandler` that is associated to the attribute stack with an empty name and can therefore only have level 1 or greater defined.

It uses the assigned data as a "local scope" for all its variables and subsequent elements.
This procedure can also be repeated.
Note that the global dataset is still accessible by starting a path with the nesting delimiter (by default a slash <kbd>/</kbd>).
The following [example](https://lab.luniverse.de/colony/demo/?example=13) demonstrates this principle.

```json
{
	"name": "Colony",
	"user": {
		"name": "Alice",
		"contact": {
			"e-mail": "alice@example.com"
		}
	}
}
```

```html
<div :="user" href="mailto:%s" :href="contact/e-mail">
	<input :value="name">
	<input :value="/name">
</div>
```


## `ForeachHandler`

It's also common that one wants to render a single element several times using different data.
This can be done using the `ForeachHandler` that corresponds to the attribute stack named `foreach`.
When assigned to an array, the element will be repeated for each array item.
In addition, the item is used as local scope for the belonging copy of the element, like the following [example](https://lab.luniverse.de/colony/demo/?example=14) shows:

```json
{
	"users": [
		{"name": "Alice"},
		{"name": "Bob"},
		{"name": "Charly"}
	]
}
```

```html
<input :foreach="users" :value="name">
```

<details>
<summary><strong>Further possibilites</strong></summary>

The `ForeachHandler` allows specifying an array in JSON as attribute level 0.
In addition, higher levels can be used for nested repetition, as the following [example](https://lab.luniverse.de/colony/demo/?example=15) shows:

```json
{
	"groups": [{
		"name": "one",
		"members": ["A", "B"]
	},{
		"name": "two",
		"members": ["C", "D", "E"]
	}]
}
```

```html
<div foreach='["Alice","Bob"]' :title></div>

<input :foreach="groups" ::foreach="members" :value>
```

</details>


## `WithHandler` and `WithoutHandler`

Another typical requirement is to show an element only if a certain condition is met.
This can be done using the attributes `with` and `without`.

The `with` feature is responsible for removing the whole element if the assigned data does not exist or is *empty* (meaning `false` when evaluated to a boolean, which applies for the integer 0, empty strings and arrays).
The `without` feature conversely removes the element only if the assigned data exists and is not empty.
If there is a level 0 provided, the assigned data is compared to it instead.

All possible conditions (that can also be provided using higher levels) have to be met at once, which logically connects them by an `AND`, as the following [example](https://lab.luniverse.de/colony/demo/?example=16) shows:

```json
{
	"cond1": true,
	"cond2": false,
	"cond3": 5,
	"cond4": "test"
}
```

```html
<div :with="cond1" ::with="cond4">a</div>
<div :without="cond3">b</div>
<div without="7" :without="cond3">c</div>
<div with="hello" :with="cond4">d</div>
<div :without="nonExistent">e</div>
```


## `TextHandler`

The `TextHandler` handler is probably the most important one, because it creates the possibility for dynamic text in a document.
This is done by treating an element's text content as level 0 value of the artificial attribute stack `text`, as the following [example](https://lab.luniverse.de/colony/demo/?example=17) shows:

```json
{
	"message": "It works",
	"one": "Hello",
	"two": "World"
}
```

```html
<div :text="message"></div>
<div :text="one,two">%s wonderful %s!</div>
```

Because the integrated core handler for setting attribute values (and therefore implicitly also the `TextHandler`) has protection from Cross-Site-Scripting, potentially dangerous user inputs like in the following [example](https://lab.luniverse.de/colony/demo/?example=18) can't create new elements or change the document structure:

```json
{
	"input": "<span>Hello World</span>"
}
```

```html
<div :text="input"></div>
```

If you explicitly *want* to do this, use the `HTMLHandler` instead.


## `HTMLHandler`

The `HTMLHandler` is associated with the attribute stack `html`.
It gets processed similar to the `TextHandler`, but the resulting HTML is able to expand on the document structure of the current node, as the following [example](https://lab.luniverse.de/colony/demo/?example=19) shows:

```json
{
	"input": "<span>Hello World</span>"
}
```

```html
<div :html="input"></div>
```

This handler should *not* be used in combination with unfiltered user inputs.


## `AppendHandler`

When developing bigger projects, templates can quickly get complicated and repetitive, for example because of common headers or menus.
To avoid this, it's possible to split up a large document into smaller portions and append them to elements in a "main" template using the attribute stack `append`.

For example, a partial template `menu.html` can have the following content:

```html
<div class="menu">
	<a href="/start">Start</a>
	<a href="/user">Profile</a>
</div>
```

This document fragment can then be appended to a node of another template in the following way:

```html
<!DOCTYPE html>
<html>
<body>
	<nav append="menu.html"></nav>
	<div class="content">
		Hello World!
	</div>
</body>
</html>
```

Before that, the `append` attribute stack is processed just like any other, thereby offering to set the filename dynamically too.
