## Initial setup:

This setup wiki page will **not** cover all items inside the plugin, This wiki is made for the purpose of learning to understand the workings of LegendaryGenerator and it's config files to provide a smoother setup.

We will begin the setup of LegendaryGenerator inside the **legendarygenerator.conf**\

## Setting your Legendary Spawn Period.
Upon opening the **legendarygenerator.conf** file, you will find a small list of settings.\
Example:
```
Legendary-Spawn-Interval-Max=80
Legendary-Spawn-Interval-Min=50
```
Now as you can see the *Min* is set to 50, while *Max* is set to 80.\
This means that every 50 **minutes** there is a 30 minute long period where the plugin will randomly spawn **1 Legendary** Pokémon.
Once a Pokémon is spawned within those 30 minutes, it will reset it's timer back to 50 minutes until a new 30 minute window opens up.

> The Meltan in the Black and Whitelist of the example given above has been added there to prevent the Generations version from spawning Meltan's as a Legendary Pokémon every XX spawn window, and it allows Pixelmon to spawn a Meltan normally due to the Whitelist.

## Setting up the whitelist and blacklist

**Normal Biome spawning**\
Copy/Paste the conf file below into your **custom-spawn-settings.conf**

```
Biomes {
    Blacklist {
        "minecraft:ocean"=[
            ""
        ]
    }
    Whitelist {
        "minecraft:plains"=[
            ""
        ]
    }
}
Custom-Spawns {
    "biomesoplenty:shrubland"=[
        ""
    ]
}
Dimensions {
    Blacklist {
        "minecraft:nether"=[
            ""
        ]
    }
    Whitelist {
        "pixelmon:ultra_space"=[
            "",
            ""
        ]
    }
}
Worlds {
    Blacklist {
        "pixelbuilt"=[
            ""
        ]
    }
    Whitelist {
        "legendaryworld"=[
            ""
        ]
    }
}
```
## Let's customize the spawns.
Basic information first.\
The *Blacklist* prevents the Legendary from spawning inside that Biome.\
The *Whitelist* allows the Legendary to be spawned in that Biome.\

**Note:**\
Always try to use only **one** type of black/white list at a time!\
When disabling worlds with a Biome list this is possible.\
But make sure you do not add the survival/play world to the blacklist!\


**Example of a Biome blacklist-list:**
```
    Blacklist {
        "minecraft:ocean"=[
            "Lugia"
        ]
        "minecraft:plains"=[
            "Solgaleo"
        ]
    }
```
**Example of a Biome whitelist-list:**
```
    Whitelist {
        "minecraft:plains"=[
            "Lunala"
        ]
        "minecraft:jungle"=[
            "Mew"
        ]
    }
```

## Messages
To edit all the messages and find the special perms on the message types, open the **messages.conf.**\
All perms are handled by Luckperms and can easily be added to groups.\

When a message appears to *double* broadcast for a group, you can add the default perm:\
**legendarygenerator.broadcast.default** to the Default group.\
**legendarygenerator.broadcast.donor** to a bought or won rank.\
and **legendarygenerator.broadcast.staff** to your staff ranks.\
To disable the messages from **Duplicating** you can add context to perms.
Example:
![perms setup](https://i.imgur.com/YCEL89w.png)

Of course this will need to be duplicated at staff ranks.\

> In version 3.1.0, Generations version of LegendaryGenerator is a small issue present concerning a placeholder. to fix it go [here.](https://github.com/angelo-pokecraft/LypakaWiki/wiki/LegendaryGenerator-Generations-hotfix-nullpointer-error)

## GCES and LegendaryGenerator
To learn more about GCES add-on options and plugins please go [here.](https://github.com/angelo-pokecraft/LypakaWiki/wiki/GCES-Add-on(s))

