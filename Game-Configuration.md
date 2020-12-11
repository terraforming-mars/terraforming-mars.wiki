TODO: **This page will replace [Variants] once reviewed and once I make sure the links from game creation don't break.** I also plan to organize the game creation interface and this page more consistently.

# Game Configuration

The [Terraforming Mars web app](https://terraforming-mars.herokuapp.com) is programmed by enthusiasts who have played the game thousands of times. You can create a game using almost any mix of the expansions, variants, and other options detailed below.

## Expansions

Besides what the brief description says, each expansion also adds more corporations and project cards.

* All (a shortcut button to select all official expansions with a single click)
* Corporate Era (the complete base game; most never play without it)
* [Venus Next](https://boardgamegeek.com/boardgameexpansion/231965/terraforming-mars-venus-next) (a fourth, optional global parameter)
* [Prelude](https://boardgamegeek.com/boardgameexpansion/247030/terraforming-mars-prelude) (two free cards to jump-start your engine)
* [Colonies](https://boardgamegeek.com/boardgameexpansion/255681/terraforming-mars-colonies) (compete over growing piles of resources)
* [Turmoil](https://boardgamegeek.com/boardgameexpansion/273473/terraforming-mars-turmoil) (influence the new Martian government to your benefit)
* [Promo Cards](https://ssimeonoff.github.io/cards-list#X20#209#210#211#X01#212#X02#X08#X07#X06#X05#X04#X03#CORP40#CORP39#CORP33#CORP34GE36GE35#CORP35#CORP36#CORP37#CORP38#X30#X29#X28#X27#X21#X22#X23#X24#X25#X26#X19#X18#X17#X16#X15#X09#X10#X11#X12#X13#X14) (includes all of them as a single batch, except any that require an expansion you aren't using)
* Fan-made
   * [Ares](https://github.com/bafolts/terraforming-mars/wiki/Ares) (a cohesive fan expansion that focuses the game more on the planet's surface)
   * [Community](https://www.notion.so/Community-Add-ons-98a78a03dc6b4006926bf14e046309c8) (a mixture of other fan-made stuff selected by the devs)

## Boards

* Tharsis (the default map, milestones, and awards that come with the base game)
* [Hellas and Elysium](https://boardgamegeek.com/boardgameexpansion/218127/terraforming-mars-hellas-elysium) (two new boards with unique milestones and awards)
* Random (use a randomly chosen board from the three above)

Also see the "Randomize board tiles" option below.

## Official Variants

### Draft variant
For each "regular" Research phase, upon drawing 4 cards the players then select one at a time, passing the rest (alternating direction per generation), finally choosing which of their four selected cards to buy in the usual way.
### World Government Terraforming
Standard when Venus Next is included, but can be enabled or disabled separately. Each generation, the World Government raises one non-maxed global parameter (the outgoing start player chooses which one). Include to shorten the game.
### Beginner Corporation (per-player)
Gets new players into the game without having to make big decisions up front. Such a player will get 42 MC and 10 free cards instead of participating in the initial research phase. Not available if expansions other than Corporate Era are included.
### Solo mode (1-player only)
A score-attack game -- but if you don't *fully* terraform the planet before the generation clock runs out, you lose! See the long list of rule changes (bottom of page) before playing. (No button: you get this mode if there's only one player.)
### TR63 Solo mode (1-player only)
Changes the victory condition: now reach 63 TR any way you can. A new Standard Project "Buffer Gas" (16 MC -> 1 TR) available only in this game mode can help. All other Solo rules are unchanged.

<!-- note: I don't intend this to appear to be *disparaging* unofficial
     variants. I think it won't look like this is looking down on them,
     I mean, why would we even have them all if we thought there was
     something bad about it? But, I just think it's something people
     should be aware of, that's all. -->

## Unofficial Variants

### Six-player game
To play this variant... add a sixth player. And maybe prepare for severe claustrophobia. No rule changes.
### Starting Corporations
Set the number of corporations each player will select from during initial research.
### Initial Draft variant
Use drafting in the initial research phase. When drawing starting cards, draw only 5 project cards. Perform the usual select-one-pass-repeat routine with these 5 (passing in turn-order direction). Draw another 5 and do it again (passing against turn order). For Prelude cards, if present, do the procedure a third time. Now the game begins as usual.
### Fast Mode
The player on turn must perform two actions, or be forced to pass. For a group who tend to be clear on their top two priorities most of the time, the game will play faster this way.
### Venus Milestone/Award (Venus Next only)
Add Hoverlord/Venuphile to the game; or, if Random Milestones/Awards is in use, add them to the pools and choose 1 extra. Standard if using Venus Next (being able to turn it _off_ is the variant).
### Mandatory Venus Terraforming (Venus Next only)
Endgame will not trigger until Venus is completed as well.
### TR Boost (per-player; under Beginner Options)
Give player(s) up to 10 additional starting TR as a game handicap. Or, give all players the same boost to slightly shorten the game.

### Random Milestones/Awards
Normally, each game board comes with a standard 5 Milestones and 5 Awards in play, with the Venus Next and Ares expansions adding an extra of each. These two variants instead choose the appropriate number randomly from a pool of all 15-17.
#### Full Random
You get what you get. They might align too well, letting one player run off with them all.
#### Limited Synergy
Chooses milestones and awards meeting the conditions listed below. Synergy scores are based on [this matrix](https://docs.google.com/spreadsheets/d/1PIUzO9XLF-MHSrTDP9QU2VW3ce7hJNciAR-G7N-RBUA/edit#gid=330638583).

- Total synergy score is 20 or lower. (Tharsis board has a total synergy score around 20. The other two boards have much lower scores.)
- No pair with synergy score 7 or above. (Prohibit landlord & desert settler or terraformer & benefactor.)
- At most two pairs that are 4+ in synergy score. (Allow two mayor & landlord or gardener & polar explorer.)

![Distribution of MA frequencies](https://user-images.githubusercontent.com/14239220/96321571-e7730600-0fe3-11eb-8620-13abb96bbc6a.png)

### Randomize board tiles
Rearranges the hex spaces of your selected map randomly, to provide a unique layout with every game.

## Filtering

### Custom Corporation List
Choose what's in the corporation deck. Exclude the ones you hate, add some from expansions you aren't using, or try community corporations.
### Custom Colonies List (Colonies only)
Similarly for Colonies.
### Exclude certain cards
List project and prelude cards by name to leave out of this game.
### Remove Negative Global Events (Turmoil only)
Exclude all global events that decrease player resources, production or global parameters.

## Interface Options

### Set Predefined Game
Replay a previous game by selecting the game seed. Everything will be the same, even the exact order all the decks are shuffled in.
### Allow Undo
Players can undo only their first action of each turn (requires browser refresh afterward). Note that this can be abused to peek at the deck (but other players would see this happening, at least).
### Random first player
Seats all players at the table randomly.
### Show real-time VP
Display real-time total score for all players, not only your own. All point sources are included, except that VPs for the chairperson and party leaders appear only once the endgame is triggered. Award points are assigned as shown on the award tracker (i.e., final production is not taken into account).

## Solo rules summary

Try to get as many victory points as you can, but don't fail to meet the victory condition!

There are quite a few rule changes:

- Your starting Terraform Rating is 14 instead of 20.
- Maxing global parameters does not trigger the endgame.
- Instead, your win or loss is judged immediately after the production phase of generation 14 (with Prelude: 12).
- The victory condition depends on the mode:
   - **Standard Solo:** you win if every global parameter is maximized at this time. (with Venus Next: this _does_ include the Venus track!)
   - **TR 63 Solo:** you win if your Terraform Rating is 63 or higher at this time.
- Then the endgame proceeds normally, including final plant conversion. You can still get TR and improve your score, _but you can't reverse a loss._

You have an imaginary opponent who doesn't do much:
- Has limitless production and inventory for you to attack and even "steal".
- Has 2 cities, and a greenery tile next to each, placed randomly on the board. They're visible from the beginning, but once you play your corporation they will trigger its effects as though placed just then.

Further details:
- (with Colonies) During initial research, draw 4 colonies, choose 3 to be in the game, and decrease MC production 2 steps.
- (with Turmoil) You get the Reds Party ruling bonus when your TR is 20 or less.
- Officially, you are required to include the Corporate Era expansion (not currently enforced by the app).

Some divergence between the current app and the behavior described here is tracked [here](https://github.com/bafolts/terraforming-mars/issues/2055).
