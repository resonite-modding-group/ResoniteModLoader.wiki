Adding ResoniteModLoader to your launch arguments is required for the mod loader to run and for your mods to be loaded. 

# Adding on Steam
1. Go to Steam and find Resonite in your library
2. Right click on Resonite, and go to "Properties"<br>
   ![right click properties screenshot](https://github.com/resonite-modding-group/ResoniteModLoader/raw/main/doc/img/steam_game_properties_1.png)
3. At the bottom of the General tab, you will have a field where you can enter Launch Options.<br>
   ![launch option field screenshot](https://github.com/resonite-modding-group/ResoniteModLoader/raw/main/doc/img/steam_game_properties_2.png)
4. Enter in `-LoadAssembly Libraries/ResoniteModLoader.dll`
 - Surrounding the path here with quotation marks `" "` is optional if the relative path is used and doesn't contain spaces
 - If the mod loader is in another location, you will need to use an absolute path surrounded by quotation marks

Additional options for what can be used here can be found on the Resonite wiki page for [Command Line Arguments](https://wiki.resonite.com/Command_Line_Arguments).
