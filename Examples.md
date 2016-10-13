## Basic usage

```js
//#set _VAR2 1

//#if _VAR1
console.log('var1')
//#elif _VAR2
console.log('var2')
//#else
  //#error Please set _VAR1 or _VAR2
//#endif
```

Result:

```js
console.log('var2')
```


## Simple replacement

```js
//#set _FOO 'foo'

let bar = '$_FOO'.toUpperCase()
let baz = { $_FOO: 'bar' }

console.log('$_FOO')
console.log(baz['$_FOO'])
console.log(baz.$_FOO)
```

Result:

```js
let bar = 'foo'.toUpperCase()   // bar = 'FOO'
let baz = { foo: 'bar' }        // baz = { foo: 'bar' }

console.log('foo')              // outputs 'foo'
console.log(baz['foo'])         // outputs 'bar'
console.log(baz.foo)            // outputs 'bar'
```


## Object and Properties

```js
//#set _OBJ { prop: 1 }
console.log($_OBJ.prop)
console.log($_OBJ)
console.log($_OBJ.foo)
```

Result:

```js
console.log(1)                    // outputs 1
console.log({"prop":1})           // outputs "[Object object]"?
console.log({"prop":1}.foo)       // outputs undefined
```


## Making your linter happy

```js
//#set _NUM 10
//#set _STR 'foo'
//#if 0
const $_NUM = 10
// no need to declare $_STR as this is quoted
//#endif
let n = $_NUM
let s = '$_STR'
```

Result:

```js
let n = 10
let s = 'foo'
```

## CoffeeScript

Use the `prefixes` option with `['# ', '### ']` for CoffeeScript linters:

```coffee
# #set _DEBUG true

### #if _DEBUG
console.log "debug mode"
### #else //###
console.log "production"
# #endif
```

Result:

```coffee
console.log "debug mode"
```

**Note:**
The `'//###'` following the `### #endif` is for syntax highlighters, the CoffeeScript compiler (and jscc) are happy without this.


## HTML

The start sequence of HTML comments is a predefined prefix, but you need the `'//'` before the closing `'-->'`.

```html
<!--#set _DEBUG 1 //-->
<!--#set _TITLE 'My App' //-->
<!--#set _SUFFIX new Date().toISOString().replace(/\D/, '').substr(0, 14) //-->
<!DOCTYPE html>
<!--
  $_TITLE
  @license MIT
-->
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>$_TITLE</title>
</head>
<body>
  <!--#if _DEBUG //-->
  <script src="js/debug.js?$_SUFFIX"></script>
  <!--#else -->
  <script src="js/release.js?$_SUFFIX"></script>
  <!--#endif -->
</body>
</html>
```

Result:

```html
<!DOCTYPE html>
<!--
  My App
  @license MIT
-->
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My App</title>
</head>
<body>
  <script src="js/debug.js?201610120518"></script>
</body>
</html>
```


## Performance gains

Assume you have a global file `src/_types.js`:

```js
// src/_types.js
export default {
  TAG: 1,
  TEXT: 3,
  COMMENT: 8
}
```

...this fragment in parser.js:

```js
//#set _DATE = new Date().toISOString().slice(0, 10)
/*
  yat-amazing-parser v$_VERSION
  File: $_FILE
  Date: $_DATE
*/
//#if !_T
// fallback to import _types.js
import $_T from './_types'
//#endif

// ...amazing code...

function parse () {
  switch (this.type) {
    case $_T.TAG: this.parseTag()
      break
    case $_T.TEXT: this.parseText()
      break
    case $_T.COMMENT: this.parseComment()
      break
  }
}
```

...and you are using [rollup](http://rollupjs.org/) with [rollup-plugin-jscc](https://github.com/aMarCruz/rollup-plugin-jscc) and this is your config:

```js
// rollup.config.js
import jscc from 'rollup-plugin-jscc'
import types from 'src/_types'

export default {
  entry: 'src/parser.js',
  plugins: [
    jscc({ values: { _T: types } })
  ]
}
```

then you make the hard part...

```bash
rollup -c -o dist/parser.js
```

Now, as a result of your efforts you've won this clean, beautiful and performant code:

```js
/*
  yat-amazing-parser v1.0
  File: src/parser.js
  Date: 2016-09-23
*/

// ...amazing code...

function parse () {
  switch (this.type) {
    case 1: this.parseTag()
      break
    case 3: this.parseText()
      break
    case 8: this.parseComment()
      break
  }
}
```

\* `_VERSION` is a [predefined varname](Syntax#predefined-varnames), new in jscc v0.2.1

## Hidden Blocks

ES6 imports can't be declared conditionally, but with JSCC it is possible!

```js
//#if process.env.BROWSER
import mylib from 'browser-lib'
//#else
import mylib from 'node-lib'
//#endif

mylib.doSomething()
```

...Ops! this code generate issues with linters and syntax highlighters, but using JS multiline comments you can rewrite your code like this:

```js
/*#if process.env.BROWSER
import mylib from 'browser-lib';
//#else */
import mylib from 'node-lib'
//#endif

mylib.doSomething()
```

Result:

```js
import mylib from 'browser-lib'

mylib.doSomething()
```

...if "BROWSER" is defined in the node.js environment (yes, `process.env` is accesible to the expression).

**Note:**
The line `'//#else */'` don't requires other `'//'` before `'*/'` because any text after `#else` and `#endif` is discarded.

## Hidding Debug Output

This is a nice trick:

```js
//#set _DEBUG 0

/*#if _DEBUG
//#set _DEBUGOUT 'debugout'
function debugout (s) {
  console.log('DEBUG: %s', s)
}
//#elif 0 // */
/* global $_DEBUGOUT */
//#else
//#set _DEBUGOUT '//'
//#endif

$_DEBUGOUT('Ops!')
```

Result:

```js
//('Ops!')
```

:)


## More about...

- [Options](Options)
- [Syntax](Syntax)
- [Keywords](Keywords)
