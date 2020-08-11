# stringplus.startswith(str (string), starter (string))

Checks if a string starts with another given string, and returns a boolean.

## Example

```lua
local string = require("stringplus")
local foo = "bar baz"

if string.startswith(foo, "bar") then
  print("Returned true.")
else
  print("Returned false.")
end
```