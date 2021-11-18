The `ArrayPropertyInfo` table contains type information for custom ArrayProperty properties.

**You must supply data yourself when using this table.**

## Structure
| Key            | Value Type             | Sub Type      |
|----------------|------------------------|---------------|
| Type           | table                  | [PropertyTypes](https://github.com/UE4SS/UE4SS/wiki/Table:-PropertyTypes)|

## Example
```lua
local ArrayPropertyInfo = {
    ["Type"] = PropertyTypes.IntProperty
}
```