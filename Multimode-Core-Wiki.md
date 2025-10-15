## Multimode Core Wiki

Here in this wiki, we will be covering tutorials about the multimode core and questions about the plugin.

## Multimode Core Information

This is a utility plugin for Source Mod that recreates the mapchooser/UMC for multimode gamemode selector for multimode servers.

An alternative map chooser for community servers for multi-mode servers.

Inspired by Map Chooser from Source Mode and UMC (Ultimate Map Chooser).

Before using our plugin, please check the plugin compatibility for the following games... Multimode Core only works for games:

- Team Fortress 2
- Counter-Strike Source
- Half-Life 2 Deathmatch
- Left 4 Dead 2 (Not Tested)
- Left 4 Dead 1 (Not Tested)

> ***(Warning: Remembering that this plugin is completely in beta and you need permission from the owner to use it on your server.)***

# Features

Here you can find some of the things that the multimode core contains, it's worth taking a look!

### Multimode Administration

Contains an administration menu for multimode with useful options for administrators such as forcing a map, starting an administrator or normal vote, and forcing a separate vote for just that group/subgroup.

### Multi Choose Map Chooser

Multimode Core was made to focus on multimode servers and to be a great alternative map chooser for developers to use, you can choose between doing a map cycle of groups and maps or just maps.

### Sub Groups

Subgroups are useful for voting with multiple choices, having two votes between groups and subgroups, if you are looking for this, you have found the right place.

### Rock The Vote

Multimode Core contains its own rock the vote system, users can choose to force a vote to vote for the gamemodes or maps they want.

### Nominations

Multimode has its own nominate system focused on groups of gamemodes and maps to appear in the next vote if a user selects not to nominate, you can nominate groups, subgroups and maps to appear in the next vote, containing only one nomination per map (this limit can be turned off).

### End Vote System

Multimode contains its own automatic end vote system, which creates a vote when a certain limit is reached, whether by time limit, frags or rounds.

### Run Off Votes

The Multimode core has run-off votes. When a vote does not reach the required percentage of players for an option to win, or when there is a tie between items, a run-off vote starts with only those items, aiming to achieve a fair result.

### Random Cycle

The Multimode core has a random cycle system, where it chooses a random group, subgroup and map to define as the next map, either in the next round or when a map is initialized.

### Vote Open/Close Sounds

Multimode Core contain customizable sounds for opening vote and closing vote.

### Native Votes Support

Multimode Core contains support for native votes that use the L4D/L4D2/TF2/CSGO built-in vote screens.

### Workshop Support

Multimode Core contains support for workshop maps, and is the easiest way to configure workshop maps, great for cloud maps.

### Dynamic Countdown System

Multimode Core contains a dynamic countdown system involving end vote, useful for showing players that an end vote is about to take place.

### Discord Support

Multimode Core has support for discord, with support for dynamic third-party applications that is fully customizable and accessible for all developers to use.

## Installing Multimode Core

This is a tutorial on how to install Multimode Core.

Install all files within the repository, this installs all files necessary for the plugin to work.

[Click Here To Install Multimode Core!](https://codeload.github.com/TheDGB/multimode_core/zip/refs/heads/main)

Our plugin needs some dependencies to work, install the dependencies to make the plugin work:
#### Dependencies.
- [Sourcemod 1.12+](https://www.sourcemod.net/downloads.php)
- [Discord API](https://github.com/Cruze03/sourcemod-discord/tree/master)
- [More Colors](https://github.com/DoctorMcKay/sourcemod-plugins/blob/master/scripting/include/morecolors.inc)
- [Native Votes](https://github.com/sapphonie/sourcemod-nativevotes-updated/tree/master)

With the Multimode Core installed in your computer, drop all the necessary files into the "/gamedir/addons/sourcemod" folder, the installation order should be like this:

```Game Dir/
└── addons/
    └── sourcemod/
        ├── configs/
        │   ├── mmc_mapcycle.txt
        │   └── countdown.txt
        ├── plugins/
        │   ├── multimode_core.smx
        │   └── multimode_extra.smx
        └── scripting/
            ├── multimode_core.sp
            ├── multimode_extra.sp
            └── include/
                └── multimode/
                    ├── base.inc
```

If everything is ok, congratulations! You have installed the multimode core!

## Configuring Multimode Core

Now that we have installed the multimode core, we need to configure it to work the way we want.

When running the plugin on the server, the plugin itself creates a CFG inside the source mod cfg folder.

```"gamedir/cfg/sourcemod/multimode_core.cfg"```

Where we will have all the commands to configure and executed when the plugin is started.

To see all the commands of our plugin, you can view in: [Multimode Core Commands Wiki](https://github.com/TheDGB/Multimode-Wiki/wiki/Multimode-Core-Commands)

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
                               "command" "exec test.cfg" // Commands, now functional, but must be the same as the name used to initialize the map on the server, for example "workshop/tf2ware_ultimate.ugc3413262999", maps with only the id do not work, "workshop/3413262999".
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

## Configuring Sub Group map cycle.

Along with the map cycle configuration, we have subgroups, subgroups is useful for groups in another group, providing more customization for voting.

This will change the entire voting process of this group, from gamemode and map voting to gamemode voting, to subgroup voting and subgroup map voting.

But don't worry, the voting process will only change if that specific group is voted. Now, groups that only have maps will follow the same voting process as desired.

```
"Mapcycle"
{
	"Test Gamemode"
    {
	    "enabled" "1"
		
    	"subgroup" // Sub Groups, you add a subgroup and then a map, this will create another vote.
    	{
	    	"Test Gamemode Sub Group 1" // The subgroup that contains a map for subgroup voting within that group.
        	{
	        	"enabled" "1"
		
    	    	"maps" // The maps of this sub group.
    	    	{
					"testmap_subgroup1"
					{
						"command"		"command" "exec server.cfg"
						"display"		"Test Map Sub Group"
					}
		    	}
			}
			
	    	"Test Gamemode Sub Group 2"
        	{
	        	"enabled" "1"
		
    	    	"maps"
    	    	{
					"testmap_subgroup2"
					{
						"command"		"command" "exec server.cfg"
						"display"		"Test Map Sub Group 2"
					}
		    	}
			}
			
			... // add more as needed.
		}
	}
}
```

## Map Cycle Commands

Some commands to place within the group or maps of your available gamemode are:

```"command" "command here"```

Command executes a command on the server when this map is initialized and with the command defined in the map cycle of the voted map...

```"pre-command" "command here"```

Pre-command executes a command when the map is finished, when it is on the game over screen...

```"vote-command" "command here"```

Vote-command executes a command when the map is selected in the vote...

> [!IMPORTANT]\
> **Remember that this commands only works with the exact map name; server maps can be easily ignored. Now, for workshop maps, you need to enter the exact map name for it to work, as the gamemode voter only analyzes maps that are actually on the server...**

```"config" "cfghere"```

Config, executes a configuration for that specific group, subgroup or map, an alternative to the "command" variants for executing CFG's.

```"display" "Name a map here"```

Display, custom display shows a new name of items for voting and in general everything involving the name of the gamemode and the map, removing the name of the map and putting a new custom one...

```"enabled" "1 / 0"```

Enabled, it activates and deactivates the mode for everyone, including administrators... (unless forced)

```"adminonly" "1 / 0"```

Adminonly, activates and deactivates the admin only mode of the mode or map, only administrators can use this mode or map in their votes or force this map or gamemode...

```"maxplayers" "Def"```

Maxplayers, the maximum number of players for this map or gamemode...

```"minplayers" "Def"```

Minplayers, the minimum number of players for this map or gamemode...

```"mintime" "Def"```

MinTime, the real-life time range in which the group, subgroup, or map will be active.

```"maxtime" "Def"```

MaxTime, outside of this range, the content will be automatically disabled.

> [!IMPORTANT]\
> **When a group, subgroup or map has exceeded the "maxtime", you need to wait for the next map for the group, subgroup or map to no longer be available...**

```"maps_invote" "Def"```

Invote item limit of map for votes...

```"subgroups_invote" "Def"```

Set the invote subgroup item limit for subgroup votes, only works for "subgroup" sections.

```"nominate_frags" "Def"```

Restrict players nominations of a group, subgroup or maps by admin frags.

> [!IMPORTANT]\
> **As this plugin is under development, still in beta, we will have to make more commands for the map cycle, so stay tuned for updates!**