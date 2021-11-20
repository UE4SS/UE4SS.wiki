The `GetVersion` method in the [UE4SS](https://github.com/UE4SS/UE4SS/wiki/Class:-UE4SS) class returns what version of UE4SS that is being used.

## Return Value
| # | Type    | Information |
|---|-------- |-------------|
| 1 | integer | Major version |
| 2 | integer | Minor version |
| 3 | integer | Hotfix version |

## Example
```lua
local Major, Minor, Hotfix = UE4SS.GetVersion()
print(string.format("UE4SS v%d.%d.%d\n", Major, Minor, Hotfix))
```