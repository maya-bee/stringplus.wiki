# stringplus.endswith(str (string), end (string))

Checks if a string ends with another given string, and returns a boolean.

## Example
```lua
local string = require("stringplus")
local foo = "bar baz"

if string.endswith(foo, "baz") then
  print("Returned true.")
else
  print("Returned false.")
end
```