The `GetClass` method in the [UObject](https://github.com/UE4SS/UE4SS/wiki/LuaAPI-%23%23-Class:-UObject) class returns the class of the UObject.

This is equivalent to `Object->ClassPrivate` in Unreal.

## Return Value
| # | Type                 | Information |
|---|----------------------|-------------|
| 1 | UClass | The class of the UObject |

## Example
```lua
local Character = FindFirstOf("Character")
if Character:IsValid() then
    print(string.format("Character Class: 0x%X\n", Character:GetClass():GetAddress()))
end
```