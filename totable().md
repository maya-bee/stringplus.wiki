# stringplus.totable(str (string))

Converts a string into a table. Each character of the string turns into an object in the table.

## Example

```lua
local string = require("stringplus")
local foo = "Foo barbaz."
local bar = string.totable(foo)

for _,v in pairs(bar) do
  print(v)
end

-- F
-- o
-- o
-- 
-- b
-- a
-- r
-- b
-- a
-- z
-- .
```