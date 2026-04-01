# Variants

[Terraforming Mars](https://terraforming-mars.herokuapp.com) is programmed by enthusiasts who have played the game thousands of times. The server allows you to create games for up to six players using any mix of official expansions. Players can also further customize a game by using a number of [unofficial variants](https://github.com/terraforming-mars/terraforming-mars/wiki/Variants#unofficial-variants) and [custom game options](https://github.com/terraforming-mars/terraforming-mars/wiki/Variants#custom-game-options).

## Official Expansions
* Corporate Era
* Hellas and Elysium
* Venus Next
* Prelude
* Colonies
* Turmoil
* Prelude 2
* [Milestones and Awards](https://boardgamegeek.com/boardgame/401114/terraforming-mars-milestones-and-awards)

### Promo Cards
Adds all official promo cards to the game. Includes:
* [Small Asteroid](https://boardgamegeek.com/boardgame/202825/terraforming-mars-small-asteroid-promo-card)
* [Penguins](https://boardgamegeek.com/boardgame/230241/terraforming-mars-penguins-promo-card)
* [Snow Algae](https://boardgamegeek.com/boardgame/226297/terraforming-mars-snow-algae-promo-card)
* [Self-Replicating Robots](https://boardgamegeek.com/boardgame/230123/terraforming-mars-self-replicating-robots-promo-ca)
* [BGG User-created Corporations](https://boardgamegeek.com/boardgame/241497/terraforming-mars-bgg-user-created-corporation-pac)
* [Turmoil promos](https://boardgamegeek.com/boardgame/279345/terraforming-mars-turmoil-promos)
* [Big Box promos](https://boardgamegeek.com/boardgame/312319/terraforming-mars-big-box-promo-pack)
* Prelude 2 promos
* Seasonal promos

**NOTE: There's historically a new promo at least once a quarter. Sometimes several come out at once. The set of promos is always growing.**

## Official Variants
### Beginner Corporation
Start with 42 MC and immediately receive 10 cards in hand, without having to pay for any cards during the initial Research phase.
### Draft
During the Research phase, players select cards one at a time and pass the remaining cards clockwise (during even generations) or anti-clockwise (during odd generations), before deciding how many cards to purchase.
### World Government Terraforming
At the end of each generation, the active player raises a global parameter of his/her choice, without gaining any TR or bonuses from this action.
### TR Solo Mode
Win by achieving a Terraform Rating of 63 by game end, instead of the default goal of completing all global parameters.

## Unofficial Variants
### Initial Draft
Adds a draft mechanic for starting cards. Choose 1 project cards among 5 and pass the rest to the player on your left. Then 1 project cards among 4 and pass the rest to the player on your left. Same process with another 5 project cards but pass to the player on your right.
If prelude option is activated, choose 1 prelude card among 4 and pass the rest to the player on your left. Then 1 prelude card among 3 and pass the rest to the player on your left. Repeat.
### Random Milestones and Awards

##### Official random Milestones and Awards
The Milestones and Awards expansion is still under development. It is being made available for you to try out, but it has known bugs.

**KNOWN ISSUES**

* Image visualization is misrendered, and sometimes it is not rendered at all.
* Not all new milestones and awards are available yet.
* All the new random milestones and awards have unlimited synergy regardless of the player selection.

##### Full Random
Picks 5 milestones and awards at random (6 if playing with Venus Next expansion).

##### Limited Synergy
Only allows combinations of milestones and awards that follow the conditions listed below. Synergy scores are based on [this matrix](https://docs.google.com/spreadsheets/d/1edlOzMbM67MnXRIgFxo4sJ0mSNKkb7pRhK9Tgev9Ueo).

- Total synergy score is 20 or lower. (Tharsis board has total synergy score around 20. The other two boards have much lower scores.)
- No pair with synergy score 7 or above. (Prohibit landlord & desert settler or terraformer & benefactor.)
- At most two pairs that are 4+ in synergy score. (Allow two mayor & landlord or gardener & polar explorer.)

![Distribution of MA frequencies](https://user-images.githubusercontent.com/14239220/96321571-e7730600-0fe3-11eb-8620-13abb96bbc6a.png)

### Randomize board tiles
Shuffles all available tiles to generate a dynamic board. Noctis City and volcanic areas will always remain as land areas.
### Community
Adds some [fan-made stuff](https://www.notion.so/Community-Add-ons-98a78a03dc6b4006926bf14e046309c8) to the game.

WARNING: That site is aligned with `tfm-community` and not every feature is on this implementation.

### Ares
Includes a fan-made expansion that focuses the game more on the planet's surface. More on [its dedicated page](https://github.com/terraforming-mars/terraforming-mars/wiki/Ares).
### The Moon
Includes a fan-made expansion that introduces an additional board, more global parameters, and a new tag. More at
[The Moon](The-Moon) and [The Moon rules](The-Moon#rules)

## Custom Game Options
### Custom Corporation List
Include or exclude specific corporations from a game.
### Random First Player
Shuffle player order and randomly pick the first player.
### Show Real-time VP
Display real-time total score for other players.
### Custom Starting Corporations Count
Set the number of starting corporations dealt to each player.
### TR Boost
Give player(s) up to 10 additional starting TR as a game handicap.
### Allow Undo
Enable players to undo their first move of each turn (requires refresh).
### Fast Mode
Cannot end turn after one action (either play 2 actions or pass for the current generation).
### Remove Negative Global Events
Exclude all global events that decrease player resources, production or global parameters.
### Set Predefined Game
Replay a previous game by selecting the game seed.
### Merger
In this variant, everybody gets a Merge prelude, which gives everybody two corporations.

### Venus Terraforming
Require Venus track to be completed to trigger game end.
### Alternative Venus Board
Provides a new Air Scrapping standard project and resource bonuses on the higher end of the track. [See here for more information.](Alternative-Venus-Board)

### Moon Terraforming
Require Moon track to be completed to trigger game end.

### Moon Standard Project Variant

![image](https://github.com/terraforming-mars/terraforming-mars/assets/413481/9f964ac0-6581-45f1-bab3-15a93ce148aa)

There are two Moon standard project variants. Each raise the cost by 1 MC.

Variant 1 lets you spend more steel and titanium at its normal rate. This favors players who have more steel and titanium than they can use.
Variant 2 lets you pay for the standard project without alloys. This favors players who have a lack of steel or titanium.
