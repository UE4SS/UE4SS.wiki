The `GetFName` method in the [UObject](https://github.com/UE4SS/UE4SS/wiki/LuaAPI-%23%23-Class:-UObject) class returns the FName of the UObject.

This is equivalent to Object->NamePrivate in Unreal.

## Return Value
| # | Type                 | Information |
|---|----------------------|-------------|
| 1 | FName | FName of the UObject |

## Example
```lua
local Character = FindFirstOf("Character")
if Character:IsValid() then
    local CharacterName = Character:GetFName()
    print(string.format("ComparisonIndex: 0x%X\n", CharacterName:GetComparisonIndex()))
end
```