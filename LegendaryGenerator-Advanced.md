## Custom Spawn Settings for Legendaries 

The **custom-spawn-settings.conf** allows you to setup custom Pokémon spawn Biomes very easily,\
\
**ONLY works on Legendaries!**

### Biomes:
Example:
```
Biomes {
    Blacklist {
        "minecraft:ocean"=[  < Sets the Biome for this list of Legendaries 
            Lugia            < Add Pokémon names to Blacklist, Prevents the Legendaries from spawning in the Biome it is set to.
       ]
    }
    {
        "minecraft:plains"=[  < Starts a new Blacklisted BiomeSpawn list.
            Solgaleo           
       ]
    }
    Whitelist {              < Starts the first Whitelisted BiomeSpawn list
        "minecraft:plains"=[
            Lunala        < Allows only these Legendaries to spawn in said Biome.
        ]
    }
    {              < Starts the first Whitelisted BiomeSpawn list
        "minecraft:ocean"=[
            Manaphy        < Allows only these Legendaries to spawn in said Biome.
        ]
    }
}
```
## Normal Biome spawning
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