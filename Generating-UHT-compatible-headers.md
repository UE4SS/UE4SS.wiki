# Generating UHT compatible headers
### The UHT header generator is only supported in 4.25+ for now.

The key bind to generate headers is by default CTRL + Numpad 9, and it can be changed in `Mods/UHTCompatibleHeaderGeneratorMod/Scripts/main.lua`

To utilize the generated headers to their full potential, see [UE4GameProjectGenerator](https://github.com/Archengius/UE4GameProjectGenerator) by Archengius.

These are some general instructions of how to generate a project and it also covers a few errors that you are likely to encounter.  
The following errors & solutions is what was found when generating projects for various games.  
Note that you can check here for solutions even if your game isn't listed below.  

## Deep Rock Galactic
```
First do:
Generate project using commandlet
Double click the <GameName>.uproject file and hit "compile anyway" when prompted to build plugin modules.
Then press OK when it fails.
Then open it in Rider.
Build once until first error.
Close Rider.

Then do, in no particular order:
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

## cyubeVR
```
Convert GameProjectGenerator to 4.27

Right click generated project and open with IDE (e.g. Rider)

Rename the following files in UWorksWeb to add a "2" at the end (or anything. Make sure refactor function is used to rename all instances of those files):
    - FindOrCreateLeaderboardDelegateDelegate.h
    - FindOrCreateLeaderboardMinimalDelegateDelegate.h
    - GetNumberOfCurrentPlayersDelegateDelegate.h
    - GetNumberOfCurrentPlayersMinimalDelegateDelegate.h

Replace UCLASS(DefaultConfig) with UCLASS(config = Engine, DefaultConfig) in:
    - GoogleAnalyticsSettings.h
    - LivPluginSettings.h
    - DLSSSetings.h
    - VRGlobalSettings.h (don't remove BlueprintType flag)

Replace UCLASS( ProjectUserConfig) with UCLASS(config = Engine, ProjectUserConfig) in:
    - DLSSOverrideSettings.h

Remove BlueprintReadWrite flag from:
    - LiveCaptureContext.h
        - TArray<TWeakObjectPtr<UPrimitiveComponent>> HiddenComponents;
        - TArray<TWeakObjectPtr<AActor>> HiddenActors;
    - UInt32.h - uint32 Value;
    - UInt64.h - uint64 Value;
    - DLSSSettings.h - uint32 NVIDIANGXApplicationId;
    - MeshComponentInfo.h - all properties
    - TexSource.h - all properties

Remove BlueprintCallable flag from:
    - LightReceiveInterface.h - all functions

Comment out UFUNCTION(BlueprintCallable) from following functions in ReceiveLightActor.h:
    - UseActorCustomLocation
    - GetActorCustomLocation

Set the "_MAX UMETA(Hidden)," to "_MAX = 0xFF UMETA(Hidden)," in:
    - EUGCMatchingUGCTypeBP.h
    - EItemPreviewTypeBP.h

In IpNetDriverUWorks.h and cpp files.
Add as a parameter to the constructor: "const FObjectInitializer& ObjectInitializer"
Add before the "{" in the cpp file: ": UIpNetDriver(ObjectInitializer)"

Remove TEnumAsByte<> (but not the type inside of it) in:
    - OnInput inside VRGripInterface.h
    - OnEndPlay inside VRGripScriptBase.h and its _Implementation version in the .cpp file
    - SetMobilityAllEvent inside DeerCPP.h and its _Implementation version in the .cpp file

Add this code underneath the struct in GripComponentEndPhysicsTickFunction.h:
template<>
struct TStructOpsTypeTraits<FGripComponentEndPhysicsTickFunction> : public TStructOpsTypeTraitsBase2<FGripComponentEndPhysicsTickFunction>
{
    enum
    {
        WithCopy = false
    };
};

Add the following 4 lines in the "Plugins" section in the generated "cyubeVR.uproject":
{
    "Name": "ChaosEditor",
    "Enabled": false
}

Packing for first time, you will get "game target not found" errors. Close Rider and UEE. Then, copy and paste the cyubeVREditor.Target.cs file (inside Source folder) and name it cyubeVRGame.Target.cs. Then replace any mentions of "editor" and replace with "game" inside of this new file (or just put this code into the file):
using UnrealBuildTool;

public class cyubeVRGameTarget : TargetRules {
	public cyubeVRGameTarget(TargetInfo Target) : base(Target) {
		Type = TargetType.Game;
		DefaultBuildSettings = BuildSettingsVersion.V2;
		ExtraModuleNames.AddRange(new string[] {
			"cyubeVR",
		});
	}
}

If you get the "failed to create version memory for PCH" errors when trying to build or pack, do it again.
```