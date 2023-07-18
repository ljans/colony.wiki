The *Colony* engine operates on data in the form of associative arrays or objects.
Throughout this documentation, they will be represented using JSON, for example:

```json
{
	"myClassName": "test"
}
```

An attribute of level 1 (or higher) may then be used to specify a key in the array.
The corresponding value will be assigned to the attribute and (without further ado) make up its value in the final document.
For [example](https://lab.luniverse.de/colony/demo/?example=1), the attribute `class` will be evaluated to `test` when the following template gets rendered using the above dataset.

```html
<p :class="myClassName"></p>
```


## Automatic Assignment

In case the array key happens to be equal to the attribute name, its value may be empty for the sake of simplicity, but it still has to be present at all.
You can [try this](https://lab.luniverse.de/colony/demo/?example=2) on your own using the following data and template:

```json
{
	"class": "product",
	"value": 42
}
```

```html
<input :class :value>
```


## Scalar Data

It's also possible to provide scalar data instead of an array, in which case the value is automatically assigned to *all* attributes, meaning in the following [example](https://lab.luniverse.de/colony/demo/?example=3) the attributes `class` and `id` will be evaluated to `test`:

```json
"test"
```

```html
<div :class :id></div>
```

This behavior can be very useful if you only want to set one attribute, because it reduces the template to an absolute minimum.


## Nesting

The dataset can also be higher-dimensional in case there is a certain hierarchy:

```json
{
	"user": {
		"name": "Alice",
		"contact": {
			"e-mail": "alice@example.com",
			"tel": "+1 234 5678 90"
		}
	}
}
```

A nested value may then be selected by providing a "path" to it in which single keys are separated using a delimiter, by default the slash <kbd>/</kbd>.
In order to explicitly start a path at the root of the data structure, the path may start with a leading delimiter.
This will come in handy [later](Special-Handlers), when there will be a local scope in which the keys are searched.

The following [example](https://lab.luniverse.de/colony/demo/?example=4) illustrates the nesting principle.
Note that in principle, the HTML element structure is independent of the data hierarchy.

```html
<div :title="user/name">
	<input :value="user/contact/tel">
	<input :value="/user/contact/e-mail">
</div>
```

The keys of a data array must not contain the delimiter, but the delimiter can be [changed](Advanced-Usage) in case of a collision.


## Boolean Attributes

Besides text strings and numbers, you can also assign booleans to attributes.
If the selected value is `false`, the related attribute won't appear in the result (which also applies if the value is `NULL`, an empty string or does not exist at all).
A value of `true` will leave the attribute unchanged instead.
This is especially useful for attributes without an actual value, as the following [example](https://lab.luniverse.de/colony/demo/?example=5) shows:

```json
{
	"readonly": true,
	"disabled": false
}
```

```html
<div class="test" :class="notExistent">
	<input :readonly :disabled>
</div>
```
