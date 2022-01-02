# Generating UHT compatible headers
### The UHT header generator is only supported in 4.25+ for now.

The key bind to generate headers is by default CTRL + Numpad 9, and it can be changed in `Mods/UHTCompatibleHeaderGeneratorMod/Scripts/main.lua`

To utilize the generated headers to their full potential, see [UE4GameProjectGenerator](https://github.com/Archengius/UE4GameProjectGenerator) by Archengius.

These are some general instructions of how to generate a project and it also covers a few errors that you are likely to encounter.

These were created based on the problems that occurred when creating the DRG template project, and so they might not be 100% relevant to your particular game.

First do:
```
Generate project using commandlet
Double click FSD.uproject and hit "compile anyway" when prompted to build plugin modules.
Then press OK when it fails.
Then open it in Rider.
Build once until first error.
Close Rider.
```
Then do, in no particular order:
```
Replace ModIo 'Sources' folder and 'modio.uplugin' with the stuff from https://github.com/modio/modio-ue4/releases


Add "OnlineSubsystem" and "GameplayTasks" to "FSD\FSD.Build.cs" in the "PublicDependencyModuleNames" list - if already there, ignore


Add the following 4 lines in the "Plugins" section in the generated "FSD.uproject":
{
    "Name": "ChaosEditor",
    "Enabled": false
}


Add 'config = Engine, defaultconfig' at the start of the 'UCLASS' macro in "Plugins\GoogleAnalytics\Sources\GoogleAnalytics\Public\GoogleAnalyticsSettings.h"


"GetHashType" errors:
In Struct file FChunkID, add this line to the bottom of the file, outside of the struct: 
FORCEINLINE uint32 GetTypeHash(const FChunkId) { return 0; }

In Struct file FMusicHandle, add this line to the bottom of the file, outside of the struct: 
FORCEINLINE uint32 GetTypeHash(const FMusicHandle) { return 0; }


"Override of UFUNCTION in parent class ... cannot havae a UFUNCTION() declaration above it" errors:
Comment out or remove the function both in the .h file and the .cpp file (if it has a declaration)


Errors complaining about function parameters losing const:
Remove the 'const' from in front of the parameter name


Packing for first time, "game target not found" errors:
Copy the EditorTarget file, rename it to FSDGame.Target, and inside of it change target type to Game


Packing for first time, linker errors:
Ctrl + T look for IMPLEMENT_MODULE (located in FSDModule.cpp). Replace this line with IMPLEMENT_PRIMARY_GAME_MODULE(FDefaultGameModuleImpl, FSD, "FSD");
```