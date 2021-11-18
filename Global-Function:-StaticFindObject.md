The `StaticFindObject` function is used to find any object that inherits from `UObject` that currently exists in memory.

This function is the recommended way of retrieving non-instance objects such as objects of type UClass of UFunction.  

## Parameters (overload #1)
| # | Type    | Sub Type           | Information |
|---|---------|--------------------|-------------|
| 1 | string  |                    | Full name of the object to find, without the type prefix |