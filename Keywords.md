
## `#set <varname> [=] <value>`

Defines or redefines a jscc (compile-time) variable, aka *varname*.

To be valid, `<varname>` must match the JavaScript regex `/_[0-9A-Z][_0-9A-Z]*/` this is, start with an underscore, followed by one digit or uppercase letter, followed by zero or more underscores, digits or uppercase letters.

The `<value>` can be a raw value, varname, or [expression](Syntax#expressions).
If you don't specify the value, it is set to `undefined`.

You can omit the equal sign.

## `#unset <varname>`

Removes the given varname.

## `#if <expression>`

Includes the block that follows if `<expression>` is not *falsy*.

You can nest multiple `#if..` blocks.

## `#elif <expression>`

You can have zero or more `#elif` directives following the `#if`.

The expression will be evaluated if the previous `#if`/`#elif` was falsy.

## `#else`

Include the block that follows, if the previous `#if`/`#elif` expressions were falsy.

## `#endif`

Closes the `#if...` block.

## `#ifset <varname>`

Test the existence of a jscc varname, even if its value is `undefined`.

The returned value is a boolean (`true` if the varname exists) and its behavior is the same as `#if`/`#elif`.

## `#ifnset <varname>`

Returns `true` if the given jscc varname does not exist.


## More about...

- [Options](Options)
- [Syntax](Syntax)
- [Examples & Tricks](Examples)
