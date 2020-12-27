## LegendaryGenerator version: 3.1.0-Generations

**Issue:**
There appears to be a small mistake in the code to pull the %moves% placeholder present in the **messages.conf**\
To quickly fix this issue change this:
```
Messages {
        "legendarygenerator.broadcast.donor"=[
			"&cLevel: &e%level%",
			"&cAbility: &e%ability%",
			"&cIVs: &e%ivs%",
			"&cNature: &e%nature%",
			"&cMoves: &e%moves%"
        ]
		"legendarygenerator.broadcast.staff"=[
			"&cLevel: &e%level%"
			"&cAbility: &e%ability%",
			"&cIVs: &e%ivs%",
			"&cNature: &e%nature%",
			"&cMoves: &e%moves%",
			"&cLocation: &e%location%"
        ]
    }
}
```
to this:
```
Messages {
        "legendarygenerator.broadcast.donor"=[
			"&cLevel: &e%level%",
			"&cAbility: &e%ability%",
			"&cIVs: &e%ivs%",
			"&cNature: &e%nature%",
        ]
		"legendarygenerator.broadcast.staff"=[
			"&cLevel: &e%level%"
			"&cAbility: &e%ability%",
			"&cIVs: &e%ivs%",
			"&cNature: &e%nature%",
			"&cLocation: &e%location%"
        ]
    }
}
```
While this is not a **full** fix, it for sure helps the server by not causing errors every time a donator rank is online or a staff member is online.\
This issue should be fixed fairly soon, Granted Pixelmon Generations their code even allows to read out a movelist on a Pokémon.