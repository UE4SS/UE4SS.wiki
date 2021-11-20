The `GetVersion` method in the [UE4SS](https://github.com/UE4SS/UE4SS/wiki/Class:-UE4SS) class returns what version of UE4SS is being used.

Consider using the [UnrealVersion](https://github.com/UE4SS/UE4SS/wiki/Class:-UnrealVersion) class for checking versions as it provides functions that are much easier to use.

## Return Value
| # | Type    | Information |
|---|-------- |-------------|
| 1 | integer | Major version |
| 2 | integer | Minor version |
| 3 | integer | Hotfix version |

## Example
```lua
local Major, Minor, Hotfix = UE4SS.GetVersion()
print(string.format("%d.%d.%d\n", Major, Minor, Hotfix))
```