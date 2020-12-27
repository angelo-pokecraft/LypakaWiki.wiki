## Limiting players and making them unlock more with a progression based system.
GCES, or GottaCatchEmSmall is a plugin that is able to limit players abilities.

**What GCES can limit:**
- Leveling
- Catching
- Z-Moves
- Evolving
- Legendary Restrictions
- Mega Evolving

## The setup
Setting up GCES can either be really quickly and fast, or take a long painful route.\
The best you can do beforehand is listing all your ideas,\
Level caps, restrictions and all others.

### Setting up Level and Catch caps
Inside the files **leveling.conf** and **catching.conf**\
You are able to setup as many Tiers as you'd like.\
Tiers are used to stop players from progressing to far, this can either be of good use on a RPG styled server, or a Grind server.

**Setting up the Tiers, Examples:**
```
Leveling:

        Tier-1=[
            "Cap-Level=20",
            "Warning-Message=You have not reached this Tier yet!"
        ]
        Tier-2=[
            "Cap-Level=40",
            "Warning-Message=You have not reached this Tier yet!"
        ]
```

```
Catching:

        Tiers {
            Tier-1=[
                "Max-Level=20",
                "Min-Level=1",
                "Warning-Message=You have not reached this Tier yet!"
            ]
            Tier-2=[
                "Max-Level=40",
                "Min-Level=1",
                "Warning-Message=You have not reached this Tier yet!"
            ]
```
> To use NPC trainers as tier-up hotspots like gyms etc. Use the TrainerCommands sidemod.

## Limiting Legendary Pokémon's
GCES is the ultimate experience when it comes to limiting players and have them work to unlock special Pokémon's.\
Instead of the regular camping with a MasterBall, They now first need to gain a permission to be able to Catch Legendary Pokémon,\
Have Legendary Pokémon spawn at them, or receive them from others.\
When GCES notices a Legendary Pokémon is being traded to a player, the action get's blocked and reversed.\
Catching is impossible, even with Master Balls, Until they obtain the special permission that allows them to get Legendary Pokémon.

## Perms for unlocking

***
**Evolving:**\
**Mega Evolving:**\
**Z-Moves:**\
**Legendary Catching:**\
**Trade Machine:**

## TrainerCommands sidemod (Tier-Up when the player wins)
*Perm needed in LuckPerms:* gces.command.admin, gces.command.list, trainercommands.command.tedit
```
/tedit add loss gces addperm @pl <perm>
/tedit add loss gces setlvl Catching @pl <number>
/tedit add loss gces setlvl Leveling @pl <number>
```

## Admin Commands
*Perm needed in LuckPerms:* gces.command.admin, gces.command.list
```
/gces getlvl <playername> <Catching/Leveling>
/gces removeperm <playername> <perm>
/gces lvlup <Catching/Leveling> <playername>
```