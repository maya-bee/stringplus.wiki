# stringplus.implode(separator (string), tab (table))

Joins the string values of a table into a single string. The values are separated by a given string.

## Example

```lua
local string = require("stringplus")
local xyzzy = {"Foo", "bar", "baz", "qux", "quux"}
local thud = string.implode(" ", xyzzy)

print(thud) -- "Foo bar baz qux quux"
```

```lua
local string = require("stringplus")
local xyzzy = {"Foo", "bar", "baz", "qux", "quux"}
local thud = string.implode("..", xyzzy)

print(thud) -- "Foo..bar..baz..qux..quux"
```
