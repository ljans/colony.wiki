*Colony* is able to format the data you've assigned to an attribute.
For this, the attribute level 0 is used as template for the final attribute value.
Internally, the PHP function [`sprintf`](https://www.php.net/manual/function.sprintf.php) evaluates all possible placeholders it contains with the assigned data.
In the following [example](https://lab.luniverse.de/colony/demo/?example=6), the word "wonderful" is embedded into the element's value "Hello world!" using the placeholder `%s`.

```json
{
	"adjective": "wonderful"
}
```

```html
<input value="Hello %s world!" :value="adjective">
```

It's also possible to build up an attribute value from multiple placeholders.
This can be done by assigning a numeric array to the attribute, as the following [example](https://lab.luniverse.de/colony/demo/?example=7) illustrates:

```json
{
	"dimensions": [90, 38.5]
}
```

```html
<input :value="dimensions" value="The size is %d by %.2f meters.">
```

Another option is to specify a comma-separated list of array keys, as done in this [example](https://lab.luniverse.de/colony/demo/?example=8):

```json
{
	"one": "Hello",
	"two": "World"
}
```

```html
<input value="%s %s!" :value="one,two">
```

Check out the manual of [`sprintf`](https://www.php.net/manual/function.sprintf.php) to learn more about its extensive formatting options.


## Date Formatting

*Colony* also supports formatting `DateTime`-objects, in which case the attribute level 0 acts as parameter `$format` of the [`DateTime::format`](https://www.php.net/manual/datetime.format.php) method.
Because these objects can't be specified using JSON, the following [example](https://lab.luniverse.de/colony/demo/?example=9) is given in PHP:

```php
$data = [
	'now' => new DateTime(),
];
```

```html
<input :value="now" value="Y-m-d, H:i:s">
```

All available formatting characters can be looked up on the [manual page](https://www.php.net/manual/datetime.format.php).
This approach is easy and sufficient for most practical purposes, but has certain limitations:

- Embedding dates directly into text (without separate elements) is laborious, because most letters in the text must be escaped.
- The textual representations of the month (`F`) and day of week (`l`) can't be localized without further work.

<details>
<summary><strong>Deep dive:</strong> How to overcome this issues</summary>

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

Then construct a `DateProxy` instance from any `DateTime` object and assign it to an attribute, as the following example shows.
Note that `IntlDateFormatter` works with [other format characters](https://unicode-org.github.io/icu/userguide/format_parse/datetime/#date-field-symbol-table) than `DateTime`.
In addition, text can easily be added to a date by wrapping it in single quotes <kbd>'</kbd>.

```php
$data = [
	'now' => $dateProxyFactory->constructFrom(new DateTime()),
];
```

```html
<input :value="now" value="'Heute ist' EEEE, 'der' dd. LLLL YYYY">
```

</details>


## Expressions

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

This will cause the engine to check for each attribute, whether its value matches a key in of the provided expression files.
If so, it gets replaced with the associated expression from the file.
For [example](https://lab.luniverse.de/colony/demo/?example=10), the `value` of the following element would be set to "This is an expression" using the expression file from before.

```html
<input value="KEY">
```

Expression are substituted before data is assigned to an attribute, so they may also contain placeholders.
If the expression file contains a `KEY` inside a `GROUP`, you can refer to it by `GROUP.KEY`.
The following [example](https://lab.luniverse.de/colony/demo/?example=11) illustrates this:

```ini
[MESSAGES]
WELCOME="Hello, %s!"
```

```json
{
	"username": "Alice"
}
```

```html
<input value="MESSAGES.WELCOME" :value="username">
```

Note that you can also use expressions to format dates.
This offers a great localization opportunity: Simply create one expression file for each locale you want to support, defining the same keys but with different date and numbering formats, translated text, etc.
Then just load the respective expression file for the desired locale.


## Dynamic Expressions

Until now, expression had to be statically specified in a template file.
But sometimes, you also want to determine them dynamically.
For this case, *Colony* utilizes more attribute levels.
The order of processing is as follows:

- Substitute the level 0 attribute with a possible expression
- Assign the data from level 1 and derive a new value
- Substitute the current value with a possible expression
- Assign the data from level 2 and derive a new value
- Substitute the current value with a possible expression
- ...
- Substitute the current value with a possible expression

The following [example](https://lab.luniverse.de/colony/demo/?example=12) shows the opportunities this provides:

```ini
[PAGES]
START=Homepage
USER=Profile of %s
```

```json
{
	"page": "user",
	"username": "Alice"
}
```

```html
<input value="PAGES.%s" :value="page" ::value="username">
```

Note that user inputs should never be used directly with this technique, otherwise the user could manipulate the assignment and display internal data.
