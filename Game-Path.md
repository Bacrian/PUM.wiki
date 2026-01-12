_Searching for the game path has changed between 1.0-1.1.x and 1.2_

Currently, game path searching can be done out of three different ways:

## Auto-finding (From Steam)
Upon opening, PUM will check Steam registries to locate where the game is installed, if PUM doesn't find the game automatically, it will get logged into the console. _(Make sure to have it activated tho, otherwise, check config.json, if "game_path" has something, then it found the game)_

## Select .exe
To search for the game path via .exe, you have to locate the "start_protected_game.exe" file inside your game folder, once selected, PUM will make the rest of the searching on its own.

## Manual Select (from Folder)
This is the **previous** method to check for your game path. You have to locate your Paks folder (the path should be something like "My Hero Ultra Rumble\HerovsGame\Content\Paks") and select it, once done PUM will save it as your game location