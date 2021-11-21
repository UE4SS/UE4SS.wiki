The `GetFullName` method in the [UObject](https://github.com/UE4SS/UE4SS/wiki/LuaAPI-%23%23-Class:-UObject) class returns the full name and path of the UObject.

## Return Value
| # | Type                 | Information |
|---|----------------------|-------------|
| 1 | string | Full name and path of the UObject |

## Example
```lua
local Character = FindFirstOf("Character")
if Character:IsValid() then
    print(string.format("Character: %s\n", Character:GetFullName()))
end
```