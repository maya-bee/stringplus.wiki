# stringplus.ascii()

This will give you an array of ascii characters. To get the character code corresponding to a letter, index the returned table with the letter.

## Example

```lua
local string = require("main")
local foo = string.ascii()["w"]

print(foo) -- 119
```