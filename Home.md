## Multimode Core Wiki

Here in this wiki, we will be covering tutorials about the multimode core and questions about the plugin.

## Multimode Core Information

This is a utility plugin for Source Mod that recreates the mapchooser/UMC for multimode gamemode selector for multimode servers.

Inspired by Map Chooser from Source Mode and UMC (Ultimate Map Chooser).

Before using our plugin, please check the plugin compatibility for the following games... Multimode Core only works for games:

- Team Fortress 2
- Counter-Strike Source
- Left 4 Dead 2 (Not Tested)
- Left 4 Dead 1 (Not Tested)

> ***(Warning: Remembering that this plugin is completely in beta and you need permission from the owner to use it on your server.)***

## Installing Multimode Core

This is a tutorial on how to install Multimode Core.

Install all files within the repository, this installs all files necessary for the plugin to work.

[Click Here To Install Multimode Core!](https://codeload.github.com/TheDGB/multimode_core/zip/refs/heads/main)

Our plugin needs some dependencies to work, install the dependencies to make the plugin work:
#### Dependencies.
- [Sourcemod 1.12+](https://www.sourcemod.net/downloads.php)
- [Discord API](https://github.com/Cruze03/sourcemod-discord/tree/master)
- [More Colors](https://github.com/DoctorMcKay/sourcemod-plugins/blob/master/scripting/include/morecolors.inc)

With the Multimode Core installed in your computer, drop all the necessary files into the "/gamedir/addons/sourcemod" folder, the installation order should be like this:

```Game Dir/
└── addons/
    └── sourcemod/
        ├── configs/
        │   └── gamemodes.cfg
        ├── plugins/
        │   ├── multimode_core.smx
        │   └── multimode_extra.smx
        └── scripting/
            ├── multimode_core.sp
            ├── multimode_extra.sp
            └── include/
                └── multimode/
                    ├── base.inc
                    └── votemanager.inc
```

If everything is ok, congratulations! You have installed the multimode core!

## Configuring Multimode Core

Now that we have installed the multimode core, we need to configure it to work the way we want.

When running the plugin on the server, the plugin itself creates a CFG inside the source mod cfg folder.

```"gamedir/cfg/sourcemod/multimode_core.cfg"```

Where we will have all the commands to configure and executed when the plugin is started.

To see all the commands of our plugin, you can view in: [Multimode Core Commands Wiki](https://github.com/TheDGB/multimode_core/wiki/Multimode-Core-Commands)

## Configuring Multimode Core Map Cycle

Once everything is configured, we will now configure the map cycle of the multimode core.

> [!IMPORTANT]\
> **This part is a bit complex so pay attention!**

When we install the multimode core, we will have the map cycle configuration in the "gamemode.cfg" file inside the "/gamedir/addons/sourcemod/configs" folder, I left some example inside this file so as not to confuse users.

The map cycle environment looks the same as the UMC, but different to our gamemode voter...

I will share the example within this wiki...
```
"Mapcycle"
{
	"Test Gamemode" // Gamemode Group, You can put any name, this name will appear in the gamemodes vote...
        {               // You can disable groups in the "multimode_method" command but you will still need to make groups for the map cycle.
                "enabled" "1" // Enable and disabled the gamemodes...
                "minplayers" "6"
                "maxplayers" "24"

		"maps"  // Within the group, we will have maps, which will be chosen by players when they vote for the group...
		{
			"cs_" {} // Wildcard maps, when a map name is "map_" the plugin will get all maps involving that name in game's maps folder and put them in the vote...
			"balloon_race_v2b" {} // Normal maps (NO .bsp IN THE MAP NAME), manually inserted, this is great because you can use some commands just for this, where there is no wild card...

                        "balloon_race_v2b" 
                        {
                               "command" "exec gamemodes/ballon_race" // Commands, executed when the map is initialized on the server...
                               "display" "Ballon Race Test Map!" // Display, replace the official map name with a custom one, appears in votes and nominates...
                        }

                        "dm_" 
                        {
                               "command" "exec gamemodes/ballon_race" // Commands, wild cards can also use commands, but the "display" may not be compatible with wild cards, so we do not recommend using it on wildcards!
                        }

                        "workshop/tf2ware_ultimate.ugc3413262999" // Supports workshop maps
                        {
                               "command" "exec test.cfg" // Commands, do not work on workshop maps, we will still fix this in the next update, to make the map settings work, you need to make your own map cfg inside the folder "/gamedir/cfg/workshop/tf2ware_ultimate.ugc3413262999.cfg", the game itself will execute this cfg when the map is initialized
                               "display" "TF2 Ware Ultimate" // Display, displays work for workshop maps. 
                        }
		} // Close the maps tab...

	} // Close the gamemodes tab...
	
	"Test Gamemode 2"
	{
                "enabled" "1" // Enable and disabled the gamemodes...

		"maps"
		{
			"de_" {}

			"surf_utopia_v3" {}

                        "ctf_turbine" 
                        {
                             "display" "CTF Turbine"
                             "command" "mp_timelimit 20"
                        }
		}
	}

	"Test Gamemode 3 Not Working Exemple :("
	{
                "enabled" "0" // Gamemode not working, disabled... :(
                "adminonly" "1" // Only for admin tests...

		"maps"
		{
			"de_" {}
		}
	}
}
```

Some commands to place within the group or maps of your available gamemode are:

```"command" "command here"```

```"display" "Name a map here"```

```"enabled" "1 / 0"```

```"adminonly" "1 / 0"```

```"maxplayers" "Def"```

```"minplayers" "Def"```

As this plugin is under development, still in beta, we will have to make more commands for the map cycle, so stay tuned for updates!