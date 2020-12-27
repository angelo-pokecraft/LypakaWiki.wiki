## Custom Spawn Settings

The **custom-spawn-settings.conf** allows you to setup custom Pokémon spawn Biomes very easily!

### Biomes:
Example:
```
Biomes {
    Blacklist {
        "minecraft:ocean"=[  < Sets the Biome for this list of Pokémons
            Wooper           
            Lugia            < Add Pokémon names to Blacklist, Prevents the Pokémon from spawning in the Biome it is set to.
            Barboach
       ]
    }
    {
        "minecraft:plains"=[  < Starts a new Blacklisted BiomeSpawn list.
            Ditto           
            Solrock            
            Zorua
       ]
    }
    Whitelist {              < Starts the first Whitelisted BiomeSpawn list
        "minecraft:plains"=[
            Zigzagoon        < Allows only these Pokémons to spawn in said Biome.
        ]
    }
    {              < Starts the first Whitelisted BiomeSpawn list
        "minecraft:ocean"=[
            Relicanth        < Allows only these Pokémons to spawn in said Biome.
        ]
    }
}
```