*Colony* is also able to format the data you've assigned to a feature.
This is where the features expression comes into play.
Internally, the PHP function [`sprintf`](https://www.php.net/manual/function.sprintf.php) evaluates all possible placeholders it contains with the assigned data.
In the following [example](https://lab.luniverse.de/colony/demo/?example=2.1.%20Formatting%20single%20values), the word "wonderful" is embedded into the element's value "Hello world!" using the appropriate placeholder `%s`.

```php
$data = [
	'adjective' => 'wonderful',
];
```

```html
<input value="Hello %s world!" :value="adjective">
```

It's also allowed to have an expression contain multiple placeholders.
In this case, a non-associative array should be assigned to the feature, like the following [example](https://lab.luniverse.de/colony/demo/?example=2.2.%20Formatting%20multiple%20values) illustrates:

```php
$data = [
	'dimensions' => [90, 38.5],
];
```

```html
<div :text="dimensions">The size is %d by %.2f meters.</div>
```

Check out the manual of [`sprintf`](https://www.php.net/manual/function.sprintf.php) to learn more about its numerous formatting options.


## Date formatting

When you assign a PHP object to a feature, *Colony* will invoke the method `format` of this object with the expression as parameter.
This can especially be used to format `DateTime`-objects, as the following example shows:

```php
$data = [
	'now' => new DateTime(),
];
```

```html
<div :text="now">Y-m-d, H:i:s</div>
```

All allowed format characters can be looked up on the [manual page](https://www.php.net/manual/datetime.format.php).
This approach is easy and sufficient for most practical purposes, but has certain limitations:

- Embedding dates directly into text (without separate elements) is laborious, because most letters in the text must be escaped.
- The textual representations of the month (`F`) and day of week (`l`) can't be localized without further work.

<details>
<summary><strong>Advanced guide:</strong> How to overcome this issues</summary>

Unlike `DateTime`, the PHP class `IntlDateFormatter` does not have these limitations, but is also more difficult to handle.
The following code provides a proxy class for the bulky `IntlDateFormatter` and a factory for even simpler instantiation with page-wide localization settings:

```php
class DateProxy {
	public $dateTime, $locale, $timezone;
	
	public function format($pattern) {
		$format = new IntlDateFormatter(
			$this->locale,
			IntlDateFormatter::FULL,
			IntlDateFormatter::FULL,
			$this->timezone,
			IntlDateFormatter::GREGORIAN,
			$pattern
		);
		
		return $format->format($this->dateTime);
	}
}

class DateProxyFactory {
	private $locale, $timezone;
	
	public function __construct($locale, $timezone) {
		$this->locale = $locale;
		$this->timezone = $timezone;
	}
	
	public function constructFrom($dateTime) {
		$instance = new DateProxy();
		$instance->dateTime = $dateTime;
		$instance->locale = $this->locale;
		$instance->timezone = $this->timezone;
		return $instance;
	}
}
```

To make use of this, first set up a factory with the desired locale and timezone:

```php
$dateProxyFactory = new DateProxyFactory('de-DE', 'Europe/Berlin');
```

Then you can construct a `DateProxy` instance from any `DateTime` object and assign it to a feature, as the following example shows.
Note that `IntlDateFormatter` works with [other format characters](https://unicode-org.github.io/icu/userguide/format_parse/datetime/#date-field-symbol-table) than `DateTime`.
In addition, text can easily be added to a date by wrapping it in single quotes <kbd>'</kbd>.

```php
$data = [
	'now' => $dateProxyFactory->constructFrom(new DateTime()),
];
```

```html
<div :text="now">'Heute ist' EEEE, 'der' dd. LLLL YYYY</div>
```

</details>


## Outsourcing expressions

*Colony* provides another abstraction layer to separate the pure structure of an HTML template and accompanying text like navigational items or alert messages alongside the actual content.
To make use of this, create a `.ini` file defining some expressions by keys in the regular syntax for initialization files.
Note that comments can be done with a semicolon <kbd>;</kbd> and expressions containing special characters must be put in quotation marks <kbd>"</kbd>.
Moreover, a group of properties can be started with the group name enclosed by square brackets <kbd>[</kbd> <kbd>]</kbd>, as the following example shows:

```ini
; This is a comment

KEY=This is an expression
TEST="Another expression, with special character!"

[NOTIFICATIONS]
SUCCESS=Expression inside a group
WARNING=Another expression in this group
```

Although it's rather common to capitalize the expression keys and group names, *Colony* does not treat them case-sensitive, so feel free to use lowercase letters or even a mixture.

To load such an expression file, invoke the following method of a *Colony* instance before rendering a template:

```php
$colony->loadExpressionFile('path/to/filename.ini');
```

This will cause the engine to check for each feature, whether its expression matches a key in of the provided expression files.
If so, it gets replaced with the associated expression from the file.
For [example](https://lab.luniverse.de/colony/demo/?example=2.3.%20Outsourcing%20expressions), the `value` of the following element would be set to "This is an expression" using the expression file from before.

```html
<input value="KEY">
```

This also works for the text-attribute and can utilize placeholders.
If the expression file contains a `KEY` inside a `GROUP`, you can refer to it by `GROUP.KEY`, as the following [example](https://lab.luniverse.de/colony/demo/?example=2.3.%20Outsourcing%20expressions) shows:

```ini
[MESSAGES]
WELCOME="Hello, %s!"
```

```php
$data = [
	'username' => 'Alice',
];
```

```html
<div :text="username">MESSAGES.WELCOME</div>
```

Note that you can also outsource formatting characters for dates.
This offers a great localization opportunity: Simply create one expression file for each locale you want to support, defining the same keys but with different date and numbering formats, translated text, etc.
Then just load the respective expression file for the desired locale.


## Making expressions dynamic

Until now, expression had to be statically specified in a template file.
But sometimes, you also want to determine them from within your code.
For this case, *Colony* offers another technique, the *early* selector, utilizing a dot <kbd>.</kbd> as default prefix.
It basically works just like the *late* selector you already know, but acts before instead of after the expression is substituted.
This way, the *late* expression can be made up of another *early* expression that gets rendered using a property selected by the early selector, as the following [example](https://lab.luniverse.de/colony/demo/?example=2.4.%20Dynamic%20expressions) shows:

```ini
[PAGES]
START=Homepage
USER=Profile of %s
```

```php
$data = [
	'page' => 'user',
	'username' => 'Alice',
];
```

```html
<div .text="page" :text="username">PAGES.%s</div>
```

Note that user inputs should never be selected using the early selector, otherwise the user could be able to manipulate the expression.
