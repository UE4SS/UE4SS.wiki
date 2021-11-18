The `RegisterKeyBind` is used to bind a key on the keyboard to a Lua function.


## Parameters (overload #1)
| # | Type     | Sub Type    | Information |
|---|----------|-------------|-------------|
| 1 | table    | Key         | Key to bind |
| 2 | function |             | Callback to execute when the key is hit on the keyboard |

## Parameters (overload #3)
| # | Type     | Sub Type    | Information |
|---|----------|-------------|-------------|
| 1 | integer  |             | Key to bind, use the 'Key' table |
| 2 | table    | ModifierKey | Modifier keys required alongside the 'Key' parameter |
| 3 | function |             | Callback to execute when the key is hit on the keyboard |