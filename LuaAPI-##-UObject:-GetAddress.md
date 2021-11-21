The `GetAddress` method in the [UObject](https://github.com/UE4SS/UE4SS/wiki/LuaAPI-%23%23-Class:-UObject) class returns where in memory the UObject is located.

## Return Value
| # | Type                 | Information |
|---|----------------------|-------------|
| 1 | integer | 64-bit integer, address of the UObject |

## Example
```lua
local Character = FindFirstOf("Character")
if Character:IsValid() then
    print(string.format("Character: 0x%X\n", Character:GetAddress()))
end
```