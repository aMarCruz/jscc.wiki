There's a few options that you can pass to jscc in a plain JavaScript object:

(default value follows the name)

### `values`: `{}`

This is a plain object defining the variables used by jscc during the preprocessing.

Each key is a varname matching the regex `/_[0-9A-Z][_0-9A-Z]*/`, the value can have any type.

There's two [predefined varnames](Syntax#predefined-varnames): `_FILE` and `_VERSION`.

### `escapeQuotes`: ""

String with the type of quotes to escape in the output of strings: 'single', 'double' or 'both'.

It does not affects the output of regexes or strings contained in the JSON output of objects.

### `keepLines`: `false`

Do not remove lines with directives and excluded blocks from the output, instead replace them with empty lines.

Use this option with `sourceMap:false` if you are interested only in preserve line count.

### `prefixes`: `['//', '/*', '<!--']`

String or array of strings with sequences that starts a directive. That is, the characters before the pound sign, usually the start of comments.

### `sourceMap`: `undefined`

Set this option to `false` to suppress source map generation.

**Note:** In plugins like [rollup-plugin-jscc](https://github.com/aMarCruz/rollup-plugin-jscc), [jscc-brunch](https://github.com/aMarCruz/jscc-brunch), or [gulp-jscc](https://www.npmjs.com/package/gulp-jscc), this options will take the value given by the main tool, unless its value is explicitly defined as `false`.

### `mapContent`: `false`

Include the original source in the sourceMap, if the `sourceMap` option is not `false`.

### `mapHires`: `true`

Makes a hi-res sourceMap, if the `sourceMap` option is not `false`.


## More about...

- [Syntax](Syntax)
- [Keywords](Keywords)
- [Examples & Tricks](Examples)
