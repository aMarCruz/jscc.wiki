## Migrating to v1.0

jscc v1.0 is a complete rewrite. It is using TypeScript 3.0 and one enhanced set of test. It is more modularized and offers new characteristics, but has some breaking changes.

### Replacements

(TODO)

#### Object Properties

Support has been implemented for nested object properties.

This will output "Hello jscc":

```js
//#set _OBJ = {p: {p2: {p3: 'Hello jscc'}}}
console.log('$_OBJ.p.p2.p3')
```

In addition, the output of `undefined` values has been optimized. In versions prior to v1, this code:

```js
//#set _OBJ = { foo: 1 }
const foo = $_OBJ.bar
```

generated:
```js
const foo = {"foo":1}.bar
```

In v1 the output makes more sense:
```js
const foo = undefined
```

#### Date and RegExp

Unlike previous versions, dates and regexes generates output just like other strings, so you can use them to regenerate the values.

For regexes, the replacement value is taken from the `source` property and you don't need escape it, but it looses its flags.

For dates, the `toJSON()` method is used.

Here some examples:

```js
//#set _SBASE = /"[^"]"/.source
//#set _REGEX = RegExp(_SBASE + '|' + _SBASE.replace(/"/g, "'"))
/**
 * Matches single or double quoted string
 */
const reForQuotedStrings = /$_REGEX/g

// output:
const reForQuotedStrings = /"[^"]"|'[^']'/g
```

```js
//#set _DATE = new Date()
/**
 * Returns the compilation date (it is a fixed value)
 */
export const buildDate = new Date('$_DATE')

// output:
export const buildDate = new Date('2018-10-16T16:51:36.123Z')
```

The output of objects containing some of this types is consistent with this changes:

```js
//#set _OBJ = {regex: _REGEX_, date: _DATE_}
const obj = $_OBJ

// output:
const obj = {"regex":"\"[^\"]\"|'[^']'","date":"2018-10-16T16:51:36.123Z"}
```

#### NaN and Infinity

In JS, the output of `NaN` has different behavior depending if this is wrapped on an object or as a primitive number.

Since this is the correct behavior, things are confused when comparing or trying to convert to strings:

value             | !!value | String(value)  | JSON.stringify(value)
----------------- | ------- | -------------- | ---------------------
`NaN`             | `false` | "NaN"          | `null`
`new Number(NaN)` | `true`  | "NaN"          | `null`
`new Date(NaN)`   | `true`  | "Invalid Date" | `null`
`Infinity`        | `true`  | "Infinity"     | `null`
`-Infinity`       | `true`  | "-Infinity"    | `null`

jscc v1 changes its behavior on this.

`NaN` objects or values, alone, are always replaced by `NaN`.

`NaN` objects or values, inside a JSON object output, are always replaced by `null`.

Infinity is output "as is" if the target is the value alone.
If the output is as a property in a JSON object, `Infinity` is replaced with `Number.MAX_VALUE` and `-Infinity` with `Number.MIN_VALUE`, because the JSON specs does not allows non-finity numbers.

The result is in the following table:

$_VALUE           | !!$_VALUE | $_VALUE     | $_VALUE as in {p: _VALUE}
----------------- | --------- | ----------- | -------------------------
`NaN`             | `false`   | `NaN`       | `{"p":"null"}`
`new Number(NaN)` | `false`   | `NaN`       | `{"p":"null"}`
`new Date(NaN)`   | `false`   | `NaN`       | `{"p":"null"}`
`Infinity`        | `true`    | `Infinity`  | `{"p":1.7976931348623157e+308}`
`-Infinity`       | `true`    | `-Infinity` | `{"p":5e-324}`
