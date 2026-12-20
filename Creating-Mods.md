If you have some level of familiarity with C#, getting started making mods should not be too difficult. All that is needed is the .NET 10.0 SDK and some form of IDE is strongly recommended. This guide assumes you already have Resonite and ResoniteModLoader installed.

## Download .NET SDK
Grab the .NET 10.0 SDK from here https://dotnet.microsoft.com/en-us/download, this is required for compiling your mod.

## Install an IDE
- [Visual Studio](https://visualstudio.microsoft.com/vs/community/)
- [Visual Studio Code](https://code.visualstudio.com/)
- [Rider](https://www.jetbrains.com/rider/)
- Technically, you can use any text editor as well but will need to rely much more on extensions for features and a terminal for building.

## Basic Visual Studio setup

1. Make a new .NET class library against `.NET 10.0`.
2. Add `ResoniteModLoader` as a reference either with a PackageReference or to your local install of 'ResoniteModLoader.dll'
3. Optionally add a reference for HarmonyLib (`0Harmony.dll`)
4. Add references to Resonite libraries as needed from the Resonite install folder `C:\Program Files (x86)\Steam\steamapps\common\Resonite\`

Most likely, you will also want to add references to FrooxEngine and Elements.Core
```xml
<PackageReference Include="ResoniteModLoader" Version="5.0.1" />
<PackageReference Include="Lib.Harmony" Version="2.4.2" />
<Reference Include="FrooxEngine">
	<HintPath>$(ResonitePath)FrooxEngine.dll</HintPath>
	<Private>False</Private>
</Reference>
<Reference Include="Elements.Core">
	<HintPath>$(ResonitePath)Elements.Core.dll</HintPath>
	<Private>False</Private>
</Reference>
```

Alternatively download or fork the [ExampleMod](https://github.com/resonite-modding-group/ExampleMod) project to serve as a starting point.

## Decompilers

You'll likely want to grab a C# de-compiler to explore the code within the game. Here are a few popular options:

- [DnSpyEx](https://github.com/dnSpyEx/dnSpy)
- [dotPeek](https://www.jetbrains.com/decompiler/)
- [ILSpy](https://github.com/icsharpcode/ILSpy)
  - [ILSpyCmd](https://github.com/icsharpcode/ILSpy/tree/master/ICSharpCode.ILSpyCmd) Command line option, useful for tooling

## Hooks

### OnEngineInit

Called once per mod during FrooxEngine initialization. This is where you will likely want to apply any harmony patches or setup anything your mod will need.

Happens **before** `OnEngineInit()`

- Load Locales
- Configs
- Plugin initialization

Happens **after** `OnEngineInit()`

- Input/Head device setup
- Local DB initialization
- Networking initialization
- Audio initialization
- SkyFrost Interface
- RunPostInit
- Worlds loading, including Local home and Userspace

Here is a typical usage:
```csharp
    public override void OnEngineInit() {
    	//If you don't need any configs, these 2 can be left out
        Config = GetConfiguration(); //Get the current ModConfiguration for this mod.
        Config.Save(true); //If you'd like to save the default config values to file, otherwise you can omit this and settings will only be saved if needed.

        Harmony harmony = new Harmony("com.example.ExampleMod"); //this is your instance of harmony, all your patches should be applied using this.
        //typically a reverse domain name is used here (https://en.wikipedia.org/wiki/Reverse_domain_name_notation)
        harmony.PatchAll(); // Will patch all patches that you've setup with annotations.
    }
```

Harmony docs on [patching using annotations](https://harmony.pardeike.net/articles/basics.html#patching-using-annotations).


### RunPostInit

If you rely on another mod or some of the other FrooxEngine systems to be done initializing before doing something, move the dependent code to load later after all the mods have had a chance to start. This can be done with `Engine.Current.RunPostInit` added in your `OnEngineInit()`, here are 2 examples.

```csharp
Engine.Current.RunPostInit(FunctionToCall);
```
OR
```csharp
Engine.Current.RunPostInit(() => {
    //Code to call after Initialization
    FunctionToCall();
    AnotherFunctionToCall();
});
```

### OnReady
Runs just after `RunPostInit` when the engine reports it is ready `ℹ️6:48:41 AM.716 (FPS: 0):	Engine Ready!`

```csharp
Engine.Current.OnReady += () => {
	Msg("OnReady");
};
```

### OnShutdown
Game is shutting down, called after mod loader configs are saved. This is where you should cleanly shutdown and dispose created systems.

```csharp
Engine.Current.OnShutdown += () => {
	Msg("OnShutdown");
};
```
You can explore `Engine.Current` and `Engine.Current.WorldManager` for a decent couple more events.

## Mod Configuration

ResoniteModLoader provides a built-in configuration system that can be used to persist configuration values for mods. More information is available on the [[Config System|Config-System]] page.

## Example Mod

```csharp
using HarmonyLib; // HarmonyLib comes included with a ResoniteModLoader install
using ResoniteModLoader;
using System;
using System.Reflection;

namespace ExampleMod;

public class ExampleMod : ResoniteMod {
    internal const string VERSION_CONSTANT = "1.0.0"; // Version of the mod
    public override string Name => "ExampleMod"; // Your mods name
    public override string Author => "YourNameHere"; // Your name
    public override string Version => VERSION_CONSTANT;
    public override string Link => "https://github.com/YourNameHere/ExampleMod"; // Optional link to a repo where this mod would be located

    [AutoRegisterConfigKey]
    private static readonly ModConfigurationKey<bool> enabled = new ModConfigurationKey<bool>("enabled", "Should the mod be enabled", () => true); //Optional config settings

    private static ModConfiguration Config; //If you use config settings, this will be where you interface with them.

    public override void OnEngineInit() {
        Config = GetConfiguration(); //Get the current ModConfiguration for this mod
        Config.Save(true); //If you'd like to save the default config values to file
        Harmony harmony = new Harmony("com.example.ExampleMod"); //typically a reverse domain name is used here (https://en.wikipedia.org/wiki/Reverse_domain_name_notation)
        harmony.PatchAll(); // do whatever LibHarmony patching you need, this will patch all [HarmonyPatch()] instances
    }

    //Example of how a HarmonyPatch can be formatted, Note that the following isn't a real patch and will not compile.
    [HarmonyPatch(typeof(ClassNameHere), "MethodNameHere")]
    class ClassNameHere_MethodNameHere_Patch {
        //Postfix() here will be automatically applied as a PostFix Patch
        static void Postfix(ClassName __instance) {
            if(!Config.GetValue(enabled)) {//Use Config.GetValue() to use the ModConfigurationKey defined earlier
                return; //In this example if the mod is not enabled, we'll just return before doing anything
            }
            Msg("A message that shows only when the mod is enabled");
            //Do stuff after everything in the original MethodName has run.
        }
    }
}
```
Alternatively use the [ExampleMod](https://github.com/resonite-modding-group/ExampleMod) repo as a template to start from.

## Logging

Several logging methods are provided by the mod loader and logs will be placed into Resonite's main [Log Files](https://wiki.resonite.com/Log_Files).

Informational messages, should be kept to status and information, if you need to alert the user of something use Warn or Error logs instead.
```cs
Msg("A regular log entry")
```

Warning messages for potential issues that aren't necessarily errors or preventing the game from continuing.
```cs
Warn("A warning entry")
```

Error messages for something that may cause breakage or lack of function entirely.
```cs
Error("an error log");
```

While the modloader is in debug mode, `Debug` outputs more verbose messages that are ignored during normal usage. For 'expensive' log messages use `DebugFunc` to avoid evaluating them unless in debug mode.
```cs
Debug("Message");
DebugFunc(() => $"Gathering: {ExpensiveFunction()}");
``` 

All log types will create messages that look similar to this one for easy identification within the log file
```log
3:14:42 AM.418 (144 FPS)  [INFO] [ResoniteModLoader/ExampleMod] A regular log entry
```

## Common Errors

### Compiler error about `System.Net.Http`
Add the following into your `.csproj` file.
```csharp
<ItemGroup>
    <Using Remove="System.Net.Http" />
</ItemGroup>
```

### C# Feature not available
If you have a compiler error mentioning a specific feature is not available in the current C# language, you will need to update your project to use a newer `LangVersion`. To do so, edit your project file and set `LangVersion` to the version specified or later. Refer to the [Microsoft documentation](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/configure-language-version#edit-the-project-file) for available versions.
Add or change the following in your `.csproj` file. Ensure you only have one entry for this.
```csharp
<LangVersion>14.0</LangVersion>
```

Example error:
```log
Error   CS8773  Feature 'file-scoped namespace' is not available in C# 7.3. Please use language version 10.0 or greater.
```

### Reference invalid or unsupported
When using the [ExampleMod](https://github.com/resonite-modding-group/ExampleMod) Project, you may get an error `The reference is invalid or unsupported` when trying to add a reference to ResoniteModLoader, Harmony, or FrooxEngine. This occurs because the your project already has references setup for these files, if you are using the ExampleMod, you'll need to update those in the csproj.

![9ec2e5700c](https://github.com/user-attachments/assets/100e640a-e55a-4f38-b9c5-a00177c6e726)

To resolve this, edit your `.csproj` file and add the path where your game is installed as one of the paths for `ResonitePath`. This will be added after the other conditional paths defined in [ExampleMod.csproj](https://github.com/resonite-modding-group/ExampleMod/blob/6d542ec32c3822cd474466cdb452e43fb0cafb6d/ExampleMod/ExampleMod.csproj#L20). Here is an example path where Resonite is installed in a SteamLibrary on another drive.

`<ResonitePath Condition="Exists('R:\SteamLibrary\steamapps\common\Resonite\')">R:\SteamLibrary\steamapps\common\Resonite\</ResonitePath>`


## Additional Resources

- [Quick C# Refresher](https://learnxinyminutes.com/docs/csharp/)
- [LibHarmony Documentation](https://harmony.pardeike.net/)
- [Unity API Documentation](https://docs.unity3d.com/ScriptReference/index.html)
