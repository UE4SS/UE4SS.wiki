The `CustomPropertyInfo` table contains information about a custom property.

**You must supply data yourself when using this table.**

## Structure
| Key            | Value Type       | Sub Type           | Information |
|----------------|------------------|--------------------|-------------|
| Name           | string           |                    | Name to use with the __index metamethod |
| Type           | table            | PropertyTypes      |
| BelongsToClass | string           |                    | Full class name without type, that this property belongs to
| OffsetInternal | integer or table | OffsetInternalInfo | Sub Type only valid if Type is table
| ArrayProperty  | table            | ArrayPropertyInfo  | Optional
