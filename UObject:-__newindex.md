The `__newindex` method in the [UObject](https://github.com/UE4SS/UE4SS/wiki/Class:-UObject) class attempts to set the value of a member variable.

## Example
Sets the value of 'MaxParticleResize' in the first instance of class 'UEngine' in memory.
```lua
local Engine = FindFirstOf("Engine")
Engine.MaxParticleResize = 4
```
