The `UE4SS` is a class for interacting with UE4SS metadata.

## Inheritance
None

## Methods
[GetVersion](#)  

## Example
This example shows how to distinguish between UE4SS <=1.0, which didn't have the `UE4SS` class, and UE4SS >=1.1.
```lua
if UE4SS == nil then
    print("Running UE4SS <=1.0.\n")
end
```