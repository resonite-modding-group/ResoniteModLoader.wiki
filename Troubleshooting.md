This page covers common issues encountered while using ResoniteModLoader and how to resolve them.

# Before you start
Ensure you followed the **[[installation guide|Installation]]** and are on the **[[latest version|https://github.com/resonite-modding-group/ResoniteModLoader/releases/latest/]]** of ResoniteModLoader.

## Prechecks

### Finding your logs
Your logs contain a lot of context about what is and isn't happening in your game. Some steps below will require that you look for specific lines in your logs. Additionally, if you request help from another user regarding mods, they'll likely ask you for a log file so they aren't asking dozens of extra questions.
https://wiki.resonite.com/Log_files

### Make sure your mods and modloader are up-to-date
Checking your mods and modloader for updates before launching the game will help avoid many mod related issues in the first place. Easiest done by using a mod management tool such as [Resolute](https://github.com/Gawdl3y/Resolute) or [Rodger (CLI)](https://codeberg.org/Raidriar/Rodger/). Resonite updates fairly regularly and any update may break some mods.

### Ensure the issue occurs only while using mods
First thing to check is that the issue you are experiencing is caused by mods in the first place, make sure to try running the game without mods loaded and with the mod loader disabled.
1. In steam, remove the ResoniteModLoader launch argument `-LoadAssembly Libraries/ResoniteModLoader.dll` temporarily so that Resonite doesn't try to load the mod loader at all. If you run the game via shortcuts, make sure those don't include the launch argument as well.
2. Launch the game. If it works now, great! We can dig into the modding side knowing the base game is working.
3. If the issue still persists, double-check your latest log file and confirm that ResoniteModLoader isn't present and being loaded.
4. Next would be best to verify your game files on steam. Right-click the game > Properties > Installed Files > Verify integrity of game files.
   - Reinstallation can also be done but mind that when uninstalling a game on steam, it will not remove files you've added to your game folder, such as mods.
5. Issues still occurring without mods at this point may require more digging not covered by this guide, however you can ask for help on the [Resonite Discord](https://discord.gg/resonite).

## Common issues

### Confirming the mod loader is installed correctly
Ensure that ResoniteModLoader is being loaded in the first place:
During startup you should see text during the loading of mods and going to your settings page should show a category for ResoniteModLoader.
Alternatively check in your log files for
```log
ℹ️6:46:17 PM.379 (FPS: 0):	Computing compatibility hash...
ℹ️6:46:17 PM.380 (FPS: 0):	Loaded Extra Assembly: Libraries/ResoniteModLoader.dll
```
which confirms that your launch arguments are telling resonite to load the mod loader correctly. If you do not see this line then you are not passing the `-LoadAssembly Libraries/ResoniteModLoader.dll` argument to Resonite correctly. 

If you are running the game with a script or shortcut, confirm that it is present. If running directly in steam, double-check the launch options. A common mistake is mistyping the name or adding another launch argument after it without a space between like this example where `-Invisible` was added after the rest but is missing a space so the game sees LoadAssembly and a longer file name that it can't find.
```log
-DoNotAutoLoadHome -screen-fullscreen 1 -DataPath "V:\Resonite" -CachePath "V:\Resonite" -LoadAssembly Libraries/ResoniteModLoader.dll-Invisible
```
Additionally if you installed ResoniteModLoader in another folder that contains spaces you will need to provide the absolute path in quotations.

```log
ℹ️6:46:17 PM.504 (FPS: 0):	Data Model Assembly: ResoniteModLoader, Type Count: 2 (total: 69, Compatibility Hash: oSuCZ+osRdRAhpcp/XRKeQ==, Type: UserspaceCore)
```
Shows that resonite has detected the Plugin type of UserspaceCore, lists the datamodel types, and computed compatibility hash. 
Next you should see the mod loader starting up display its version as well as the harmony version that was loaded.
```log
[INFO] [ResoniteModLoader] ResoniteModLoader v5.0.7 starting up!
[INFO] [ResoniteModLoader] .NET Runtime: .NET 11.0.1 on win-x64
[INFO] [ResoniteModLoader] Using Harmony v3.0.0.0
```
As long as you see all of these, the mod loader is likely working.

### Checking mods for errors
Next thing to look for will be any mods that are logging errors, typically denoted by `[ERROR][ResoniteModLoader/ModNameHere]`.

Somewhat commonly after an update to the game, mods that interact with or around the area affected by an update will be broken. Typically, this is from functions that were being patched getting changed in a way that the mod wasn't expecting. Most of the time this will result in just that one mod being unavailable, but it can cause more issues both in other mods and the base game when exceptions occur.

If you spot a mod throwing errors into your log, it is recommended to isolate that mod specifically being broken by disabling all other mods that aren't dependencies of it. If the issue continues, please take the time to report the issue to the mod author so that it can be fixed. Most authors have a public 'git repo' with an issue tracker (such as GitHub, GitLab, Codeberg), generally recommended to report there so other users can find the issue and add details to help the author. Another option would be creating a post in the #bug-reports channel in the [Resonite Modding Discord][Resonite Modding Discord].

### Conflicting mods
In rarer cases, a mod can conflict or negatively interact without obvious errors, in these cases sorting through your mods with a strategy called ['binary search'](https://en.wikipedia.org/wiki/Binary_search) will likely be required to find the conflicting mods.

The simple explanation of how to do this is as follows
1. Open your mods folder
2. Disable or move approximately half of the mods from the mod folder to a different folder so they aren't loaded
   - Take note of the mods you've last changed, as you will likely need to look into the last set later.
   - Be careful to not remove dependencies of mods you haven't also removed.
3. Launch the game and check to see if the issue persists.
4. Repeat from step 2 until the issue stops occurring. When that happens, the mod that is causing the issue was in the last set of mods you moved or disabled.
5. When you've removed a group of mods with the problematic mod, you will want to swap the last group back into the mods folder and move the mods that were in there to the secondary folder. Once swapped, repeat from step 2 until you've gotten down to a single mod.
6. Hopefully you've narrowed the issue down to a single mod, or possibly 2 that don't work together, once identified the issue can be reported to the author(s) for possible fixes.

An alternative method of this is going in reverse by disabling all mods then re-enabling half of the remaining mods at a time until the issue starts occurring, this may be easier for some although it can also mean that there are more variables at play since you re-add mods each step. Use whichever is easier for you.

### Unable to join others
Ensure you and the user you are attempting to join are both on the latest (or at least same) version of resonite.
If you use other plugins, they may affect your ability to join other users without the same set of plugins.


## Need more help
If you are having trouble diagnosing the issue yourself, we have a #help-and-support channel in the [Resonite Modding Discord][Resonite Modding Discord]. Create a new post there describing what is happening, what you have tried, and then provide your latest log file.

## Developer Issues
These come up occasionally when building a project from scratch or working in older projects files.

### The type or namespace name could not be found
Example error:
```log
The type or namespace name 'FrooxEngine' could not be found (are you missing a using directive or an assembly reference?)
```
This come up when referencing a type or namespace that your project doesn't know where to find. Most often this is the lack of setting a ResonitePath (for projects based on the [ExampleMod](https://github.com/resonite-modding-group/ExampleMod)) or adding a reference for the assembly in your csproj file in the first place. Adding something like the following in your .csproj to point to where you have resonite installed should usually be enough. 
```cs
<ResonitePath Condition="Exists('A:\Path\To\Resonite\')">A:\Path\To\Resonite\</ResonitePath>
```
Note you will still need normal references to the assembly you need like `<Reference Include="FrooxEngine" HintPath="$(ResonitePath)FrooxEngine.dll"/>` if you haven't already added one. Refer to [ExampleMod.csproj](https://github.com/resonite-modding-group/ExampleMod/blob/main/ExampleMod/ExampleMod.csproj) for where these are expected to be.

### C# Feature not available
If you have a compiler error mentioning a specific feature is not available in the current C# language, you will need to update your project to use a newer `LangVersion`. To do so, edit your project file and set `LangVersion` to the version specified or later. Refer to the [Microsoft documentation](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/configure-language-version#edit-the-project-file) for available versions.
Add or change the following in your `.csproj` file. Ensure you only have one entry for this.
```cs
<LangVersion>15.0</LangVersion>
```

Example error:
```log
Error   CS8773  Feature 'file-scoped namespace' is not available in C# 7.3. Please use language version 10.0 or greater.
```

### Reference invalid or unsupported
When attempting to add a reference to ResoniteModLoader, Harmony, or FrooxEngine in an IDE (In this case, specifically Visual Studio), you may get an error stating `The reference is invalid or unsupported`. This occurs because your project already has references setup for these files and you are attempting to add them again. If you are using the [ExampleMod](https://github.com/resonite-modding-group/ExampleMod), all of those are included by default.

![9ec2e5700c](https://github.com/user-attachments/assets/100e640a-e55a-4f38-b9c5-a00177c6e726)

To resolve this, edit your `.csproj` file and add the path where your game is installed as one of the paths for `ResonitePath`. This will be added after the other conditional paths defined in [ExampleMod.csproj](https://github.com/resonite-modding-group/ExampleMod/blob/6d542ec32c3822cd474466cdb452e43fb0cafb6d/ExampleMod/ExampleMod.csproj#L20). Here is an example path where Resonite is installed in a SteamLibrary on another drive.

```cs
<ResonitePath Condition="Exists('R:\SteamLibrary\steamapps\common\Resonite\')">R:\SteamLibrary\steamapps\common\Resonite\</ResonitePath>
```

[Resonite Modding Discord]: https://discord.gg/ZMRyQ8bryN