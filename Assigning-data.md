In general, the data a template should be rendered with is provided as an associative array, for example:

```php
$data = [
	'myClassName' => 'test',
];
```

A selector can then be used to specify the key of an array element that should make up the final value of an attribute.
In the following [example](https://lab.luniverse.de/colony/demo/?example=1.1.%20Assigning%20data), the attribute `class` will be set to the value `test` when rendered using the above data:

```html
<p :class="myClassName"></p>
```


## Automatic assignment

In case the array key happens to be equal to the attribute name, the selector may be empty for the sake of simplicity.
But it still has to be set, or *Colony* won't detect this feature at all.
You can [try this](https://lab.luniverse.de/colony/demo/?example=1.2.%20Automatic%20assignment) on your own using the following data and template:

```php
$data = [
	'class' => 'product',
	'value' => 42,
];
```

```html
<input :class :value>
```

Sometimes you can't even specify a selector, because `$data` is not an array but a scalar (this may also happen using [special features](Special-features)).
Then the data is automatically assigned to *all* features of this element, meaning the `class` as well as `id` would be evaluated to `test` in the following example:

```php
$data = 'test';
```

```html
<div :class :id></div>
```

This behavior can be very useful if you only want to set one attribute, because it reduces the template to an absolute minimum.


## Nesting

The data array can also be higher-dimensional in case there is a certain hierarchy:

```php
$data = [
	'user' => [
		'name' => 'Alice',
		'contact' => [
			'e-mail' => 'alice@example.com',
			'tel' => '+1 234 5678 90',
		],
	],
];
```

A nested property can then be selected by providing a "path" to it in which single keys are separated using a delimiter, by default the slash <kbd>/</kbd>.
The following [example](https://lab.luniverse.de/colony/demo/?example=1.3.%20Nesting) illustrates this.
Note that in principle, the HTML element structure is independent of the data hierarchy.

```html
<div :id="user/name">
	<input :value="user/contact/tel">
	<input :value="user/contact/e-mail">
</div>
```

The keys of a data array must not contain the delimiter, but the delimiter can be [changed](Further-considerations) in case of a collision.


## The text-feature

To also make the text content of HTML elements dynamic, it's interpreted as the expression of a special feature named `text`.
Like usual, a corresponding selector may be used to assign data to this feature, as the following [example](https://lab.luniverse.de/colony/demo/?example=1.4.%20The%20text-feature) shows:

```php
$data = [
	'message' => 'Hello World!',
];
```

```html
<div :text="message"></div>
```


## Boolean attributes

Besides text strings and numbers, you can also assign booleans to attributes.
If the selected property is `false`, the related attribute won't appear in the result (which also applies if the property is `NULL` or does not exist at all).
Otherwise, the selector has no effect on this feature, meaning its content is then only determined by a possible expression.
This is especially useful for attributes without an actual value, as the following [example](https://lab.luniverse.de/colony/demo/?example=1.5.%20Boolean%20attributes) shows:

```php
$data = [
	'readonly' => true,
	'disabled' => false,
];
```

```html
<div class="test" :class="notExistent">
	<input :readonly :disabled>
</div>
```
