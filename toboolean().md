# stringplus.toboolean(str (string))

Converts strings "true" or "false" to booleans.

## Example

```lua
local string = require("stringplus")
local foo = "false"

if string.toboolean("false") then
  print("bar") -- never prints.
end
```