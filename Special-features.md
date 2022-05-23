Selectors cannot only assign data to attributes, but also to whole elements.
For the attributes and child elements of those, the range of (directly) accessible data is narrowed to the selected property.
The late selector's prefix is used as attribute name for the element-wide selector, as the following [example](https://lab.luniverse.de/colony/demo/?example=3.1.%20Element%20assignment) shows.
Note that you can still access "global" properties from within such an element by starting the selector with the nesting delimiter, by default a slash <kbd>/</kbd>.

```php
$data = [
	'name' => 'Colony',
	'user' => [
		'name' => 'Alice',
		'contact' => [
			'e-mail' => 'alice@example.com',
		],
	],
];
```

```html
<div :="user" href="mailto:%s" :href="contact/e-mail">
	<span :text="name"></span>
	<span :text="/name"></span>
</div>
```


## Repeating elements

It often happens that one wants to render a single element several times using different data.
This can be done utilizing the built-in `foreach` feature that only requires a late selector.
When assigned to an array, the element will be repeated for each item whereby the accessible data is also narrowed to it, as the following [example](https://lab.luniverse.de/colony/demo/?example=3.2.%20Repeating%20elements) shows:

```php
$data = [
	'users' => [
		['name' => 'Alice'],
		['name' => 'Bob'],
		['name' => 'Charly'],
	],
];
```

```html
<ul>
	<li :foreach="users" :text="name"></li>
</ul>
```

<details>
<summary><strong>Advanced guide</strong></summary>

In some situations, it's required to make reference to the current array item.
This can be done using the built-in `as` feature.
Its selector determines where the item should be stored in the data to select it again later, as shown in the following example:

```php
$data = [
	'items' => [
		[
			'id' => '1',
			'items' => [
				['id' => '1.1'],
				['id' => '1.2'],
			],
		],[
			'id' => '2',
			'items' => [
				['id' => '2.1'],
				['id' => '2.2'],
			],
		],
	],
];
```

```html
<ul>
	<li :foreach="items" :as="parent">
		<ul>
			<li :foreach="items">
				<span :text="id">My id: %s</span>
				<span :text="/parent/id">Parent id: %s</span>
			</li>
		</ul>
	</li>
</ul>
```

</details>


## Conditions

Another common requirement is to show an element only if a certain condition is met.
This can be done using the built-in `with` and `without` features that both require only a selector.

The `with` feature is responsible for removing the whole element if the assigned property does not exist or is *empty* (meaning `false` when evaluated to a boolean, which applies for the integer 0, empty strings and arrays).
The `without` feature conversely removes the element only if the assigned property exists and is not empty, as the following [example](https://lab.luniverse.de/colony/demo/?example=3.3.%20Conditions) shows:

```php
$data = [
	'login' => true,
	'points' => 0,
];
```

```html
<div>
	<div :with="login">Logged in</div>
	<div :without="adminRights">No admin rights</div>
	<div :="points" :with :text>%d points</div>
</div>
```
