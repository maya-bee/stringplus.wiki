# stringplus.split(string (string), separator (string))

Allows you to split a string into objects in a table by a separator.

## Example

```lua
local string = require("stringplus")
local foo = "My favorite number is 9."
local bar = string.split(foo, " ")

for _,str in pairs(bar) do
  print(str)
end

-- My
-- favorite
-- number
-- is
-- 9.
```

```lua
local string = require("stringplus")
local foo = "My favorite number is 9. What is yours?"
local bar = string.split(foo, ".")

for _,str in pairs(bar) do
  print(str)
end

-- My favorite number is 9
--  What is yours?
```