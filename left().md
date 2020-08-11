# stringplus.left(str (string), amount (number))

Isolates the a given amount of characters in the string coming from the left.

## Example

```lua
local string = require("stringplus")
local foo = "What? How is that possible?"

print(foo) -- What? How is that possible?

local bar = string.left(foo, 5)

print(bar) -- What?

```