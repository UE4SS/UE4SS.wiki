The `GetFullName` method in the [UObject](https://github.com/UE4SS/UE4SS/wiki/Class:-UObject) class returns the full name & path info for a UObject & its derivatives.

## Return Value
| # | Type                     | Information |
|---|------------------------- |-------------|
| 1 | string                   | Type, path & object name            |

## Example
```lua
local Engine = FindFirstOf("Engine")
print(string.format("Engine Name: %s", Engine:GetFullName()))

-- Output
-- Engine Name: FGGameEngine /Engine/Transient.FGGameEngine_2147482618
```
