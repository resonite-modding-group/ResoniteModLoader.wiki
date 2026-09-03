## Something is broken! Where can I get help?

Please take a look at our [[troubleshooting page|Troubleshooting]] or make a post in our discord support channels `#help-and-support` including [logs](https://wiki.resonite.com/Log_files) and a description of what is going on.

## Do you have a Discord server?

Yes. [Here it is.][Resonite Modding Discord]

## What is a mod?

Mods are .dll files loaded by ResoniteModLoader that change the behavior of your Resonite client in some way. Mods are specifically designed to work in multiplayer and avoid breaking compatibility with vanilla clients.

## What is a plugin?

Plugins are loaded by adding [launch arguments](https://wiki.resonite.com/Command_line_arguments) to your game. They can add additional protoflux nodes and components that change the 'datamodel'. These will make your game incompatible with other players who do not also have the same plugins and others will be unable to join sessions you host. See the resonite wiki page for more info on [plugins](https://wiki.resonite.com/Plugins).

## What does ResoniteModLoader do?

ResoniteModLoader is a Resonite Plugin that does a lot of the boilerplate necessary to get mods working in a reasonable way. In summary, it:

1. Initializes earlier than a normal plugin
2. Doesn't add to the datamodel (Outside of userspace) and doesn't run mods through that process so that your client will still remain compatible with vanilla users.
3. Loads mod .dll files and calls their `OnEngineInit()` function so the mods can begin executing

## Is using ResoniteModLoader allowed?

Yes, so long as Resonite's Guidelines are followed. [Resonite Policies], [Mod & Plugin Policy]

## Will people know I'm using mods?

- By default, ResoniteModLoader avoids doing anything identifiable over the network. You will appear to be running the vanilla Resonite version to most systems.
- If you are running other plugins, they will alter your version strings and compatibility hash.
- ResoniteModLoader logs to the same log file Resonite uses. If you send your logs to anyone, it will be obvious that you are using a plugin. This is intended.
- ResoniteModLoader mods may have effects visible to other users, depending on the mod.
- If you wish to opt-in to using your real version string you can set `advertiseversion=true` in the [Modloader Config](Modloader-Config).

## Are mods safe?

Mods are not sandboxed in any way. In other words, they run with the same level of privilege as Resonite itself. A poorly written mod could cause performance or stability issues. A maliciously designed mod could give a malicious actor a dangerous level of control over your computer. **Make sure you only use mods from sources you trust.**

The [mod manifest](https://github.com/resonite-modding-group/resonite-mod-manifest) contains mods that have been manually audited by de-compilation to ensure that they are not malicious or obviously evil. While this process isn't 100% foolproof, the mods on this list are significantly more trustworthy than an unvetted DLL. This also helps set a baseline on what to expect a mod to do and not do as all entries follow the [submission guidlines](https://github.com/resonite-modding-group/resonite-mod-manifest/wiki/Submission-Guidelines). Tools like [Resolute](https://github.com/Gawdl3y/Resolute) or [Rodger (CLI)](https://codeberg.org/Raidriar/Rodger) pull from this source to provide safe updates to your mods.

If you aren't sure if you can trust a mod and you have some level of ability to read code, you can look at its source code. If the source code is unavailable or you suspect it may differ from the contents of the .dll file, you can inspect the mod with a [C# decompiler](https://www.google.com/search?q=c%23+decompiler). Things to be particularly wary of include:

- Obfuscated code
- Sending or receiving data over the internet (objects, images, videos, API calls)
- Interacting with the file system (reading, writing, or executing files from disk)

## Where does ResoniteModLoader log to?

The regular Resonite logs: `C:\Program Files (x86)\Steam\steamapps\common\Resonite\Logs`.
https://wiki.resonite.com/Log_files

## Is ResoniteModLoader compatible with other mod loaders?

Yes, **however** other mod loaders may conflict with the LibHarmony that is provided, you may need to ensure you only have one. If another mod loader's LibHarmony version is significantly different from the standard Harmony 2 library, then it might not be compatible with ResoniteModLoader at all.

## Why are you using a custom mod loader for Resonite?

1. Resonite Plugins are the officially supported means to extend functionality of the game, we can expect them to continue working with relatively little change, if any, to the modloader itself even through major engine changes, as example when Resonite's 'splittening' update occurred, the update required to the mod loader was relatively simple despite a large architectural change on Resonite's side.
2. Using the plugin system, we can receive official support in resolving issues on the Resonite side of things, including engine changes to improve the plugin system.
3. Other mod loaders may do unnecessary additional steps to load mods while we already have an intended 'entry point' from the plugin system.
4. Other mod loaders may be designed for specifically Unity games. While Resonite uses Unity for rendering, it isn't your typical Unity game, in fact the large majority of the game is not in unity at all.
5. It allows us extra flexibility to change the modloader directly as we see fit instead of needing an additional layer on another modloader to change what it is doing.

## As a content creator, when is a mod the right solution?

Check out our documentation describing various [Problem Solving Techniques](https://github.com/resonite-modding-group/ResoniteModLoader/blob/main/doc/problem_solving_techniques.md) to determine if a mod may be the solution.

## As a mod developer, why should I use ResoniteModLoader over a Resonite Plugin?

If you are trying to make a new Component or ProtoFlux node, you should use a plugin. The plugin system is specifically designed for that and is the supported method of extending the functionality of the engine directly.

If you are trying to modify Resonite's existing behavior without adding any new components and while maintaining compatibility with all users, ResoniteModLoader offers the following:

- [LibHarmony] is a dependency of ResoniteModLoader, so as a mod developer you don't need to worry about making sure it's installed
- Resonite Plugins can 'break' multiplayer compatibility. ResoniteModLoader does not add to the data model to remain compatible with vanilla players.
- Resonite Plugins can normally execute around when the Local Home loads at the earliest. ResoniteModLoader begins executing significantly earlier, giving you more room to alter Resonite's behavior before it finishes initializing.
- Steam has a relatively small character limit on launch options, and every Resonite plugin you install pushes you closer to that limit. Having more than a handful plugins will start to make it harder to use Steam to launch the game, mods using ResoniteModLoader are unaffected by this as you only need the one launch option.

## Can mods depend on other mods?

Yes. All mod assemblies are loaded before any mod hooks are called, so no special setup is needed if your mod provides public methods. Harmony patches can also be ordered before or after patches in another mod are applied if specific ordering is needed.

Mod hooks are called alphabetically by the mod filename, so you can purposefully alter your filename (`0_mod.dll`) to make sure your hooks run first. Please only do this after trying other avenues of resolving mod dependencies.

## Can ResoniteModLoader load Resonite plugins?

No. You need to use `-LoadAssembly <path>` to load plugins. There is important plugin handling code that does not run for ResoniteModLoader mods.

## Are ResoniteModLoader mods plugins?

No. ResoniteModLoader mods will not work if used as a Resonite plugin.

<!--- Link References -->
[LibHarmony]: https://github.com/pardeike/Harmony
[Resonite Policies]: https://policies.resonite.com/
[Mod & Plugin Policy]: https://policies.resonite.com/ModAndPlugin
[Resonite Discord]: https://discord.gg/resonite
[Resonite Modding Discord]: https://discord.gg/ZMRyQ8bryN
