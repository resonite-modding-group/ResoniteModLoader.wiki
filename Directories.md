If you've installed Resonite to a non-default location then finding the path is up to you.

| Directory | Description |
| --------- |------------ |
| Resonite Install Directory | Contains the game install itself, the `Logs` directory, and the `Libraries` directory |
| Log Directory | The `Logs` directory within the Resonite Install Directory. Contains the main game logs. |
| Libraries Directory | A `Libraries` directory within the Resonite Install Directory. Plugin dll files go here. This folder can be created if it is missing.|
| Data Directory | Contains the local db, Unity's player.log, and local assets directory. Location can be changed with `-DataPath <path>` argument. |
| Temporary Directory | Contains crash logs and the cache |
| Cache Directory | Contains cached remote assets. Located inside the Temporary Directory by default. Location can be changed with `-CachePath <path>` argument. |

Additional info can be found on the [Log Files](https://wiki.resonite.com/Log_Files) page on resonite's wiki.

# Windows

| Description | Typical Path |
| ----------- | ------------ |
| Resonite Install Directory | `C:\Program Files (x86)\Steam\steamapps\common\Resonite` |
| Data Directory | `%userprofile%\AppData\LocalLow\Yellow Dog Man Studios\Resonite` |
| Temporary Directory | `%temp%\Yellow Dog Man Studios\Resonite` |
| Cache Directory | `%temp%\Yellow Dog Man Studios\Resonite\Cache` |

# Linux Native

| Description | Typical Path |
| ----------- | ------------ |
| Resonite Install Directory | `$HOME/Steam/steamapps/common/Resonite` |
| Resonite Install Directory (Alt) | `$HOME/.local/share/Steam/steamapps/common/Resonite` |
| Data Directory | `$HOME/.config/unity3d/Yellow Dog Man Studios/Resonite` |
| Temporary Directory | `/tmp/Yellow Dog Man Studios/Resonite` |
| Cache Directory | `/tmp/Yellow Dog Man Studios/Resonite/Cache`, `/home/user/.cache/Resonite/Cache/` |

# Linux Proton/Wine

| Description | Typical Path |
| ----------- | ------------ |
| Resonite Install Directory | `$HOME/Steam/steamapps/common/Resonite` |
| Resonite Install Directory (Alt) | `$HOME/.local/share/Steam/steamapps/common/Resonite` |
| Data Directory | `$HOME/.local/share/Steam/steamapps/compatdata/2519830/pfx/drive_c/users/steamuser/AppData/LocalLow/Yellow Dog Man Studios/Resonite` |
| Temporary Directory | `$HOME/.local/share/Steam/steamapps/compatdata/2519830/pfx/drive_c/users/steamuser/Temp/Yellow Dog Man Studios/Resonite` |
| Cache Directory | `$HOME/.local/share/Steam/steamapps/compatdata/2519830/pfx/drive_c/users/steamuser/Temp/Yellow Dog Man Studios/Resonite/Cache`, `/home/user/.steam/steam/steamapps/compatdata/2519830/pfx/drive_c/users/steamuser/Temp/Yellow Dog Man Studios/Resonite/Cache/` |

# Mod Loader Specific

| Directory | Description |
| --------- |------------ |
| `/rml_config` | Mod configs will be generated and stored here |
| `/rml_libs` | Any non-mod libraries used by mods |
| `/rml_mods` | All mods will be loaded from here |

# Storage Notes

- The actual Resonite install should be less than 1GB, but the log files can in certain cases be very large.
- The cache can get very large, upwards of 30GB so make sure the drive you save cache to has plenty of space. Resonite will benefit by having this on a faster drive such as a SSD. The cache directory can be deleted whenever you need without breaking Resonite. The cache directory can be changed with the `-CachePath <file path>` launch option.
- The data directory contains your localDB as well as locally saved assets. This can become fairly large if you store a lot in your local home. The data directory can be changed with the `-DataPath <file path>` launch option. **It is not recommended to delete this as you will lose data**.  Deleting this will:
  - Reset any non-cloud-synced Resonite settings. For example, you will be sent back to the tutorial (unless you use `-SkipIntroTutorial`)
  - Reset your local home and nuke anything that was stored in it.
  - Regenerate your machine ID
