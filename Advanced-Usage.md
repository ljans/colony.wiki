When it comes to creating templates for the *Colony* engine, there's one thing you have to keep in mind:
Pure text alongside HTML elements will not be taken into account, meaning neither the placeholder nor the expression will be processed in the following example:

```html
<div :text="data">
	%s
	<span>Lorem ipsum</span>
	EXPRESSIONKEY
</div>
```

Instead, you can make use of the virtual element `<:>` that will be skipped by the renderer, as the following [example](https://lab.luniverse.de/colony/demo/?example=18) shows:

```ini
EXPRESSIONKEY=Hello
```

```json
{
	"data": "Test"
}
```

```html
<div>
	<: :text="data">%s</:>
	<span>Lorem ipsum</span>
	<:>EXPRESSIONKEY</:>
</div>
```

It's also possible to combine the virtual element `<:>` with the `AppendHandler`, `ForeachHandler`, `WithHandler` and `WithoutHandler`.
Try it yourself!


## Customizing

The *Colony* engine has some configurable settings that can be passed as an associative array on construction in the following way:

```php
$colony = new Colony([
	'key1' => 'value1',
	'key2' => 'value2',
]);
```

The currently supported configuration options are listed in the table below:

Key | Default | Usage
--- | ------- | -----
`nestingSeparator` | `/` | Delimiter between array keys in a path
`listingSeparator` | `,` | Delimiter between array keys in a list
`templateFolder` | `templates` | Search folder for templates

The constructor can also take an ordered set of handlers that should be used by the engine, as the following example shows with the default handlers:

```php
$colony = new Colony($config, [
	'Colony\NestingHandler',
	'Colony\ForeachHandler',
	'Colony\WithHandler',
	'Colony\WithoutHandler',
	'Colony\TextHandler',
	'Colony\AppendHandler',
]);
```

It's also possible to create your own handler by extending the class `Colony\Handler` and implementing its method `process`.
Have a look at the other handlers on how to do this.


## Closing remarks

*Colony* has automatic protection from XSS (Cross-Site-Scripting), that means potentially dangerous user inputs like in the following example won't create new elements or change the document structure:

```php
$data = [
	'text' => '<span>Hello World</span>',
];
```

```html
<div :text></div>
```

The underlying technology does not support `UTF-8` encoded characters like `ä`, `ö`, `ü` in templates.
To avoid this, you can either use the `text`-attribute to dynamically set element contents using a dataset, use expressions for static text or change the engine's core method `getDocument`.

If you want to give feedback to improve *Colony*, feel free to start a discussion on GitHub.
In case you spotted a bug, please file an issue, so I can fix it.
