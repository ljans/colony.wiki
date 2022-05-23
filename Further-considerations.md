When it comes to creating templates for the *Colony* engine, there's one thing you have to keep in mind:
Pure text alongside HTML elements will not be taken into account, meaning neither the placeholder nor the expression will be processed in the following example:

```html
<div :text="data">
	%s
	<span>Lorem ipsum</span>
	EXPRESSIONKEY
</div>
```


## Configuration

The *Colony* engine has some customizable settings that can be passed as an associative array on construction in the following way:

```php
$colony = new Colony([
	'key1' => 'value1',
	'key2' => 'value2',
]);
```

All currently supported configuration options are listed in the table below:

Key | Default | Usage
--- | ------- | -----
`Colony::EARLY` | `.` | Prefix for the early selector
`Colony::LATE` | `:` | Prefix for the late selector
`'textSelector'` | `text` | Name of the text-feature
`'nestingDelimiter'` | `/` | Delimiter in selectors for nested properties
`'templateFolder'` | `templates` | Folder of all templates


## Partial templates

When developing bigger projects, templates can quickly get complicated and repetitive (like common headers, menus, etc.).
To avoid this, one can use partial templates, which are smaller portions of an HTML document, and include them into several "main" templates.

For example, let's create a partial template `menu.html` with the following content:

```html
<div class="menu">
	<a href="/start">Start</a>
	<a href="/user">Profile</a>
</div>
```

This document fragment can then be imported into another template in the following way:

```html
<!DOCTYPE html>
<html>
<body>
	<:import href="menu.html" />
	<div class="content">
		Hello World!
	</div>
</body>
</html>
```

It's important to know that partial templates must only contain one root element.
If you need to have multiple root elements, you can enclose them by the helper element `:template` that won't be imported itself:

```html
<:template>
	<span>One element</span>
	<span>Another element</span>
</:template>
```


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

The engine was designed to be lightweight and easy to use.
I'm aware that it could be abstracted better, but it should intentionally fit into one single class.
It could also deal with more special cases, but I wanted it to stay as close to the standard as possible.
