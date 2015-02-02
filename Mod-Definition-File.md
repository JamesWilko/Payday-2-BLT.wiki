Mods are created and defined in their own folders inside of the `mods` directory relative to `payday2_win32_release.exe`. To create a new mod, simply create a folder with your mods name (eg. `MyCoolMod`) and create the `mod.txt` file inside of it.

## mod.txt
`mod.txt` is your definition file for you mod, it tells the game what files should be loaded by your mod, and when they should be loaded. The file uses json formatting, and has a number of keys that need to be set for your mod to load correctly, or to display in the in-game mod manager properly.

### mod.txt data
`name` The name of your mod.  
`description` A description of your mod.  
`author` Yours, and any collaborators, names.  
`contact` An email, a Steam ID, a forum, a twitter account, some way to contact you.  
`version` A version number for this mod, can be a number or a string.  

### hooks
`hooks` An array of objects with a `hook_id` and a `script_path` key. Hooks are loaded after the specified Payday lua file (`hook_id`) is ran. Hooks are equivalent to post-require scripts in the old Lua hook.  
`hook_id` The name and path of the Payday lua file for which to run the `script_path` before.  
`script_path` The name of the script file to run, relative to your mod directory.  

	wrong: mods/MyCoolMod/lua/hello_world.lua  
	right: lua/hello_world.lua  

### pre_hooks
`pre_hooks` An array of objects with a `hook_id` and a `script_path` key. Pre-hooks are loaded before the specified Payday lua file (`hook_id`) is ran.  Pre-hooks are equivalent to pre-require scripts in the old Lua hook.  
`hook_id` The name and path of the Payday lua file for which to run the `script_path` before.  
`script_path` The name of the script file to run, relative to your mod directory.  

### persist_scripts
`persist_scripts` An array of objects with a `global` and a `script_path` key. `script_path` will be every frame ran once the menu/game update loop begins until the `global` is set to anything other than `false` or `nil`.  
`global` A unique global variable that must be set by your `script_path` file.  
`script_path` The name of the script file to run every frame until `global` is set.  

### keybinds
`keybinds` An array of objects containing generic keybind information. Will be automatically added to a `Mods Keybinds` menu in the options menu if defined. Keybinds can be set and customized in this menu, and will automatically be saved and loaded by the mod manager.  
`keybind_id` A unique identifier for your keybind, name this something to do with your mod.  
`name` The menu name for your keybind, something descriptive.  
`description` A short description of what your keybind does.  
`script_path` The name of the script file to run once your keybind has been pressed.  
`run_in_menu` A boolean stating whether your keybind should work if pressed in a menu state (ie. Main menu, lobby) or not.  
`run_in_game` A boolean stating whether your keybind should work if pressed in a game state (ie. In-heist) or not.  

## Example mod.txts

	{
		"name" : "Example Mod",
		"description" : "An example mod to show off how to make a mod definition"
		"author" : "Your Name Here",
		"hooks" : [
			{ 	"hook_id" : "lib/managers/playermanager",
				"script_path" : "lua/DoStuffAfterPlayerManager.lua"
			}
		],
		"persist_scripts" : [
			{ "global" : "global_variable", "script_path" : "lua/persist_script_to_run.lua" }
		]
	}
-----
	{
		"name" : "Example Mod",
		"description" : "An example mod to show off how to make a mod definition"
		"author" : "Your Name Here",
		"contact" : "Your Email or Steam or Whatever",
		"version" : "1.0",
		"pre_hooks" : [
			{ "hook_id" : "lib/entry", "script_path" : "lua/utils.lua" },
			{ "hook_id" : "lib/entry", "script_path" : "req/hooks.lua" }
		],
		"hooks" : [
			{ 	"hook_id" : "lib/managers/playermanager",
				"script_path" : "lua/DoStuffAfterPlayerManager.lua"
			},
			{ 	"hook_id" : "lib/managers/localizationmanager",
				"script_path" : "lua/DoStuffAfterLocalizationManager.lua"
			}
		],
		"persist_scripts" : [
			{ "global" : "global_variable", "script_path" : "lua/persist_script_to_run.lua" }
		],
		"keybinds" : [
			{
				"keybind_id" : "unique_keybind_id",
				"name" : "Menu Name of Your Keybind",
				"description" : "Description of what your keybind does here"
				"script_path" : "lua/hello_world.lua",
				"run_in_menu" : true,
				"run_in_game" : false,
			}
		]
	}