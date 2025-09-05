## Multimode Core Countdown Wiki

We will be covering a new wiki about our new countdown mechanism, which displays messages and events when the end vote is about to happen...

> [!IMPORTANT]\
> **This feature is still in beta, any bugs, please report, it will help a lot!**

## Installing Countdown

When you download the Multimode Core project, you automatically download the cooldowns as well, check your folder if it contains cooldown.txt...

```Game Dir/
└── addons/
    └── sourcemod/
        ├── configs/
        │   └── countdown.txt *NEW*
        ├──────────────────── 
```

> ***(Warning: You can change the file type or file name to anything with the command "multimode_countdown_filename", default file name "countdown.txt".)***

If you have this file on the server, you can now use cooldowns!

## Configuring Multimode Core Countdown

As for the new countdown mechanism, we'll talk about how to configure and use it

> ***(Warning: If you want to disable the feature, you can use the command "multimode_countdown 0" to disable it)***

Looking at the file, let's see some of the contents inside:

```
"Countdown"
{
    "TimeLeft" // Tab for end vote timeleft notifications...
    {
        "600" // Send a message in 10 minutes when the end vote is happening.
        {
            "hint"    "[Multimode Core] {TIME} minutes until voting begins, get ready!" // Send a message in hint.
            "chat"    "{green}[Multimode Core] {default}{TIME} minutes until voting begins, {olive}get ready!" // Send a message in chat.
            "center"  "[Multimode Core] {TIME} minutes until voting begins, get ready!" // Send a message in the center of the screen.
            "sound"   "buttons/custom1.wav" // Plays a sound when this message is transmitted to the server.
            "sound_download"   "1" // If your sound is custom, use the "sound_download" command to add it to the downloads table.
        }
    
        "10;1" // Countsdown from 10 to 1 second when the end vote is happening.
        {
            "hint"    "[Multimode Core] {TIME} minutes until voting begins!"
            "chat"    "{green}[Multimode Core] {default}{TIME} minutes until voting {olive}begins!"
            "sound"   "buttons/blip{TIME}.wav" // Plays a sound with the remaining time, great for specific audio sequences... works for {ROUNDS} and {FRAGS}.
        }

        ...
    }
	
    "Frags" // Tab for end vote frag notifications
    {
        "30"
        {
            "hint"    "[Multimode Core] {FRAGS} Frags until voting begins!"
        }

        ...
    }

    "Rounds" // Tab for end vote round notifications
    {
        "3"
        {
            "hint"    "[Multimode Core] {ROUNDS} More rounds until voting begins, get ready!"
        }

        ...
    }
}
```

# Countdown Commands

```"chat" "message"``` 

Send a message in chat, you can color as you wish, visit the website [More Colors Website](https://www.doctormckay.com/morecolors.php) for colors...

```"hint" "message"``` 

Send a message in hint box.

```"center" "message"``` 

Send a message in the center of the screen.

```"sound" "buttons/blip1.wav"``` 

Plays a sound when the defined message has been transmitted on the server, it can be any sound, whether custom or standard in the game, it will be automatically precache

```"sound_download" "Pref (1 or 0)"```

Adds the sound to the download table on the server, great for custom sounds...

# Countdown Messages Type

```"{TIME}"``` 

Shows the time remaining for the end vote to happen.

```"{FRAGS}"``` 

Shows the frags remaining for the end vote to happen.

```"{ROUNDS}"``` 

Shows the rounds remaining for the end vote to happen.