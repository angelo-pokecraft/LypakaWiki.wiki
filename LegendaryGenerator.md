## Wait, Legendary.. Generator?
Yep, you got it right!
LegendaryGenerator is able to stop all normal Pixelmon Legendaries from spawning, and applying/implementing it's own, *better* system.\
LegendaryGenerator is made in 2 version, for **Generations** and **Reforged!**

**Note: This is ONLY the legendarygenerator.conf**

## Setting your Legendary Spawn Period.
Upon opening the **legendarygenerator.conf** file, you will find a small list of settings.\
Example:
```
    Legendary-Shiny-Chance=0.01
    Legendary-Spawn-Chance=0.5
    Legendary-Spawn-Interval-Max=80
    Legendary-Spawn-Interval-Min=50
    Radius=15
    Spawn-Mode=biome
    Spawner-System-Enabled=true
    Spawning-Blacklist=[
        Meltan
    ]
    Spawning-Whitelist=[
        Meltan
    ]
}
```
Now as you can see the *Min* is set to 50, while *Max* is set to 80.\
This means that every 50 **minutes** there is a 30 minute long period where the plugin will randomly spawn **1 Legendary** Pokémon.
Once a Pokémon is spawned within those 30 minutes, it will reset it's timer back to 50 minutes until a new 30 minute window opens up.

> The Meltan in the Black and Whitelist of the example given above has been added there to prevent the Generations version from spawning Meltan's as a Legendary Pokémon every XX spawn window, and it allows Pixelmon to spawn a Meltan normally due to the Whitelist.

## What more options are there?

* **Broadcast-Message=""**\
Adjust the spawn message to your liking!
* **Shiny-Chance**\
Let's you set the random chance a spawned **Legendary** is shiny or not.
* **Legendary-Spawn-Chance**\
The chance it has to *actually* spawn a Legendary and does not fail.\
Closest to 1.0 is a 100% guaranteed spawn.
* **Radius:**\
The Radius option is how far away a Legendary can spawn from a player.
A Radius of 10, would spawn the Pokémon on a block not further away then 10 blocks from the player.
* **Spawner-System-Enabled:**\
Turns on/off the LegendaryGenerator spawning system for Legendaries and the White/Blacklist.
* **Disable-Default-Pixelmon-Spawner:**\
Prevents the PixelmonMod from spawning regular Legendary pokémons, This will make sure **only** Legendaries spawned by LegendaryGenerator are accepted on the server.
* **Spawn-Mode:**\
Either choose *Biome* for the normal Legendary spawns in each Biome, or *Random* for randomized Legendary spawns. (Ignoring Biome restrictions)
* **Does-Chance-Increase-With-Failed-Attempts:**\
When set to *true* you can edit the Increasing effect at the Updater part of the conf.
```
Updater {
    Modifier {
        Base-Amount=1
        Function=add
        Number=1
        Result=multiply
    }
    New-Chance-Value=1
}
```
Keeping this as an overall 1, Somewhat boosts the chance, slowly and steady after each failed attempt.
This does **not** affect any config settings or command outputs.

## Commands and Perms
```
Permission: legendarygenerator.command.admin
Admins:
        /legendarygenerator, /legendgen, /leggen

Usages:
        /legendgen spawn <random|player> <mode> [<shiny>]

        /legendgen giverand <random|player> [<shiny>]

        /leggen setspawnint <max|min> <time setting>

        /leggen setspawnchance <chance>

        /leggen setshinychance <chance>
```

```
Users:
Permission: legendarygenerator.command.settings
        /leggen settings

shows the current values for spawn interval, spawn chance, and shiny chance - for players,
if the server owner decides to want to have their players able to view that information to avoid having to ask.

Permission: legendarygenerator.command.list
        /leggen list

Works just like the LastLegend plugin, only this removes the blocked normal Pixelmon spawn attempts from the list.
```

## LegendaryGenerator and GCES
To learn more about all the GCES add-on plugins, please come back soon once the page has been added!