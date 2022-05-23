*Colony* is exclusively designed for HTML templates and heavily relies on the HTML paradigm.
To be precise, most instructions on how a template should be rendered are given by the attributes of HTML elements.

Later there will be introduced some completely [new attributes](Special-features), but the core idea of *Colony* is a simple extension of the native HTML attributes you're already familiar with.
To avoid possible confusion, the following example shows what is meant by the **name** and **value** of such an attribute:

```html
<div name="value"></div>
```

*Colony*'s objective is to make the values of attributes (and later also text content) dynamic, without the need to directly embed code into a template.
For a given attribute, this mechanism can be controlled by supplementary attributes with the same name but an additional prefix, most often a colon <kbd>:</kbd>.
For reasons you'll understand later, their values are referred to as **selectors**, whereas the value of the "original" attribute is from now on called **expression**.
This leads to the following scheme for a typical element in a *Colony* template:

```html
<div name="expression" :name="selector"></div>
```

We define a group of corresponding attributes as **feature**, also identified by its **name**.
Note that selectors and expressions serve a different purpose, many features require only one of them to function properly.
In other cases, features may also have multiple selectors (specified by different prefixes).

At the time of rendering, each feature (and thereby the attributes that make it up) will be read and removed.
Depending on the instructions they carried, a final value for the intended attribute will be determined and set.
This process turns a general template into an individual document that exactly contains the data you want it to.

Click on another chapter to continue reading.
