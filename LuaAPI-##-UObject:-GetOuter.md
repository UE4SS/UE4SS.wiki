The `GetOuter` method in the [UObject](https://github.com/UE4SS/UE4SS/wiki/LuaAPI-%23%23-Class:-UObject) class returns the outer of the UObject.

This is equivalent to `Object->OuterPrivate` in Unreal.

## Return Value
| # | Type                 | Information |
|---|----------------------|-------------|
| 1 | UObject | The outer UObject of this UObject |

## Example
```lua
local Character = FindFirstOf("Character")
if Character:IsValid() then
    print(string.format("Character Outer: 0x%X\n", Character:GetOuter():GetAddress()))
end
```