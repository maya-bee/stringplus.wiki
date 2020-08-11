# stringplus.right(str (string), amount (number))

Isolates the a given amount of characters in the string coming from the right.

## Example.

```lua
local string = require("stringplus")
local foo = "What? How is that possible?"

print(foo) -- What? How is that possible?

local bar = string.right(foo, 21)

print(bar) -- How is that possible?
```
