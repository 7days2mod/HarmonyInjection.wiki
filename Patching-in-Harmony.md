# Harmony with SDX for 7 days to die.

Harmony is a library for c# https://github.com/pardeike/Harmony

For more info on SDX https://7d2dsdx.github.io/Tutorials/

To use harmony in 7 days to die it must first have a small bit of code injected to call the method that creates the hooks on original methods in the vanilla code.

This [SDX Patchscript](https://github.com/7days2mod/HarmonyInjection/blob/master/PatchScripts/StompyGameManagerPatch.cs) 
 and [SDX Script](https://github.com/7days2mod/HarmonyInjection/blob/master/Scripts/PatchGameManager.cs) is one way to achieve this desired result.

The script will add this to the GameManager.Awake method:
```csharp
//GameManager
protected void Awake()
{
        //Harmony patched
	HarmonyPatches.PatchGameManager.RegisterHarmony();
        //SDX patched
	Entry.Setup();
        //Vanilla code below here
	MicroStopwatch microStopwatch = new MicroStopwatch(_bStart: true);
        ...
```

In addition to the patch the 0harmony.dll must be placed in the 7DaysToDie_Data/Managed folder. SDX will do this for you as part of the build process if you have the dll in your scripts folder.

Next: [First Script - Postfix](https://github.com/7days2mod/HarmonyInjection/wiki/First-Script---Postfix)