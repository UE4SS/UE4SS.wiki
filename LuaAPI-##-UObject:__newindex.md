The `__newindex` meta method in the [UObject](https://github.com/UE4SS/UE4SS/wiki/LuaAPI-%23%23-Class:-UObject) class attempts to set the value of a member variable (reflected or custom property).

## Example
```lua
local Character = FindFirstOf("Character")
Character.JumpMaxCount = 2
```