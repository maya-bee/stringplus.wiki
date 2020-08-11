# stringplus.insert(str (string), placement (number), insert (string))

Insert a string into another string. Very similar to concatenation.

## Example

```lua
local string = require("main")
local foo = "I have a favorite number."

print(foo) -- I have a favorite number.

print(string.insert(foo, 2, "don't ")) -- I don't have a favorite number.
```