The `OffsetInternalInfo` table contains information related to a custom property.

**You must supply data yourself when using this table.**

## Structure
| Key            | Value Type             | Sub Type      |
|----------------|------------------------|---------------|
| Type           | table                  | PropertyTypes |

## Example
```lua
local ArrayPropertyInfo = {
    ["Type"] = PropertyTypes.IntProperty
}
```