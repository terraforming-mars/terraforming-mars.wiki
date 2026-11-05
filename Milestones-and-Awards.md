# Milestones and Awards

There are several ways to play with milestones and awards on this server:

* Default: The milestones and awards on the map you choose are the ones you play with. Venus Next, Ares, and The Moon each add their own goals on top of those. Hollandia has no goals of its own, so it uses Limited Synergy random selection instead.
* Random: The app will assemble a random set of milestones and awards for you to play with. More on that below.
* Manual: You may choose the milestones and awards in the game. More on that below.

From here on, the term _goals_ will fill in for both milestones and awards.

## Selecting the pool

When selecting a set of goals, either randomly or manually, you have three pools to choose from:

1. Official: The goals in the Milestones and Awards expansion.
2. Unofficial: The goals on Tharsis, Hellas, and Elysium.
3. Unofficial + Fan Goals: The goals on Tharsis, Hellas, and Elysium, and the goals on all the other maps, combined.

## Manual selection

_Note: As of 2026-11-05, manual selection isn't available in the create game screen yet, but it is available by importing JSON. Set `"randomMA": "Manual"` and give a `customMA` with `milestones` and `awards` lists._

When choosing the set of milestones and awards, you are currently limited to any set of 5 milestones and 5 awards. When including the Venus Next expansion its goals are automatically included as a sixth option.

## Random selection

When letting the server choose randomly, first you must choose a pool (see above) and then you can choose from a type of randomness: limited synergy and full random. Either way you get 5 milestones and 5 awards (6 of each if playing with Venus Next expansion). Ares and The Moon don't add goals when selecting randomly. When using the Milestones and Awards expansion pool, Geologist is left out on maps without volcanic spaces (Hellas, Utopia Planitia, and Hollandia).

### Full Random
Picks 5 milestones and 5 awards at random (6 of each if playing with Venus Next expansion).

### Limited Synergy
Limited synergy is a feature that ensures your goals are broadly distributed, not favoring one strategy over another. For instance with full random it is possible to have goals that are all focused on tags, or on card resources, or tiles on the board.

Synergy scores are going through a big change right now, so this information is out of date, but:

Only allows combinations of milestones and awards that follow the conditions listed below. This is a matrix of the synergy scores: https://htmlpreview.github.io/?https://gist.githubusercontent.com/kberg/cb6dd4b42239376d1bccdad79e9f59ca/raw/synergies.html

- Total synergy score is 20 or lower.
- No pair with synergy score 7 or above. (Prohibit Landlord & Desert Settler or Terraformer & Benefactor.)

(based on based on [this matrix](https://docs.google.com/spreadsheets/d/1edlOzMbM67MnXRIgFxo4sJ0mSNKkb7pRhK9Tgev9Ueo))
