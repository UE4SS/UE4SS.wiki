The `__index` meta method in the [UObject](https://github.com/UE4SS/UE4SS/wiki/LuaAPI-%23%23-Class:-UObject) class returns either a member variable (reflected property or custom property) or a UFunction.

This method can return any type, and you can use the `UObject`:[type](#) function on the returned value to figure out the type if the type is non-trivial.  
If the type is trivial, use the regular `type` Lua function.

## Return Value
| # | Type                 | Information |
|---|----------------------|-------------|
| 1 | UObject or UFunction | If the type is `UObject`, then the actual type may be any class that inherits from `UObject`. |

## Example
```lua
local Character = FindFirstOf("Character")

-- Retrieve a non-trivial type
local MovementComponent = Character.CharacterMovement

-- Retrieve a trivial type
local JumpMaxCount = Character.JumpMaxCount
```