The `StaticFindObject` function is used to find any object that inherits from `UObject` that currently exists in memory.

This function is the recommended way of retrieving non-instance objects such as objects of type UClass of UFunction.  

## Parameters (overload #1)
| # | Type    | Sub Type           | Information |
|---|---------|--------------------|-------------|
| 1 | string  |                    | Full name of the object to find, without the type prefix |


## Parameters (overload #2)
The parameters for this overload mimics the `StaticFindObject` function from UE4.
| # | Type    | Sub Type           | Information |
|---|---------|--------------------|-------------|
| 1 | UClass  |                    | |
| 2 | UObject |                    | |
| 3 | string  |                    | |
| 4 | bool    |                    | |