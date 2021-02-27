TODO: **This page will replace [Variants] once reviewed and once I make sure the links from game creation don't break.**
TODO: Consider closer alignment between the organization of this page and the organization of the game creation pages.

# Game Options

The [Terraforming Mars web app](https://terraforming-mars.herokuapp.com) is programmed by enthusiasts who have played the game thousands of times. You can create a game using almost any mix of the expansions, variants, and other options detailed below.

## Expansions

Besides what the brief description below says, most expansions also adds more corporations and project cards.

* All (a shortcut button to select all official expansions with a single click)
* Corporate Era (the complete base game; most never play without it)
* [Venus Next](https://boardgamegeek.com/boardgameexpansion/231965/terraforming-mars-venus-next) (a fourth, optional global parameter)
* [Prelude](https://boardgamegeek.com/boardgameexpansion/247030/terraforming-mars-prelude) (two free cards to jump-start your engine)
* [Colonies](https://boardgamegeek.com/boardgameexpansion/255681/terraforming-mars-colonies) (compete over growing piles of resources)
* [Turmoil](https://boardgamegeek.com/boardgameexpansion/273473/terraforming-mars-turmoil) (influence the new Martian government to your benefit)
* [Promo Cards](https://ssimeonoff.github.io/cards-list#X20#209#210#211#X01#212#X02#X08#X07#X06#X05#X04#X03#CORP40#CORP39#CORP33#CORP34GE36GE35#CORP35#CORP36#CORP37#CORP38#X30#X29#X28#X27#X21#X22#X23#X24#X25#X26#X19#X18#X17#X16#X15#X09#X10#X11#X12#X13#X14) (includes all of them as a single batch, except any that require an expansion you aren't using)
* Fan-made
   * [Ares](https://github.com/bafolts/terraforming-mars/wiki/Ares) (a cohesive fan expansion that focuses the game more on the planet's surface)
   * [Agendas](https://www.notion.so/Political-Agendas-8c6b0b018a884692be29b3ef44b340a9) (requires Turmoil; provides alternative ruling policies and bonuses)
   * [Moon (alpha)](../The-Moon) (insert short description here)
   * [Community](https://www.notion.so/Community-Add-ons-98a78a03dc6b4006926bf14e046309c8) (a mixture of other fan-made stuff selected by the devs)

## Boards

* Tharsis (the default map, milestones, and awards that come with the base game)
* [Hellas and Elysium](https://boardgamegeek.com/boardgameexpansion/218127/terraforming-mars-hellas-elysium) (two new boards with unique milestones and awards)
* Random (use a randomly chosen board from the three above)

Also see the "Randomize board tiles" option below.

## Official Variants

### Draft variant (multiplayer only)
For each "regular" Research phase, upon drawing 4 cards the players then select one at a time, passing the rest (alternating direction per generation), finally choosing which of their four selected cards to buy in the usual way.
### World Government Terraforming
Standard when Venus Next is included, but can be enabled or disabled separately. Each generation, the World Government raises one non-maxed global parameter (the outgoing start player chooses which one). Include to shorten the game.
### Solo mode (1-player only)
See [Solo Rules](../Solo-Rules). A score-attack game -- but if you don't *fully* terraform the planet before the generation clock runs out, you lose! (No button: you get this mode automatically if there's only one player.)
### TR63 Solo mode (1-player only)
Changes the victory condition: now reach 63 TR any way you can. A new Standard Project "Buffer Gas" (16 MC -> 1 TR), available only in this game mode, can help.

## Unofficial Variants

These mostly apply to multiplayer games only, except Starting Corporations and Randomize Board Tiles.

### Six-player game
To play this variant... add a sixth player. And maybe prepare for severe claustrophobia. No rule changes.
### Starting Corporations
Set the number of corporations each player will select from during initial research.
### Initial Draft variant
Use drafting in the initial research phase. When drawing starting cards, draw only 5 project cards. Perform the usual select-one-pass-repeat routine with these 5 (passing in turn-order direction). Draw another 5 and do it again (passing against turn order). For Prelude cards, if present, do the procedure a third time. Now the game begins as usual.
### Fast Mode
The player on turn must perform two actions, or be forced to pass. For a group who tend to be clear on their top two priorities most of the time, the game will play faster this way.
### Venus Milestone/Award (Venus Next only)
Add Hoverlord/Venuphile to the game – or to the random pool (below). On by default (disabling it is the variant).
### Mandatory Venus Terraforming (Venus Next, non-solo only)
Endgame will not trigger until Venus is completed as well.
### Mandatory Moon Terraforming (The Moon, non-solo only)
Endgame will not trigger until the Moon tracks are completed as well.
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

### Randomize board tiles
Rearranges the hex spaces of your selected map randomly, to provide a unique layout with every game.

## Filtering

### Custom Corporation List
Take the corps you hate out of the deck, add some from expansions you aren't using, or try a few community corporations.
### Exclude certain cards
List project and prelude cards by name (with autocompletion) to leave out of this game.
### Custom Colonies List (Colonies only)
Choose what's in the colony pool, including community colonies.
### Remove Negative Global Events (Turmoil only)
Exclude all global events that decrease player resources, production, or global parameters.

## Interface Options

### Set Predefined Game
Note the "game id" seen at the start or end of a Game Log; choose it here to replay that game, down to the exact shuffled order of every deck. Unselect "Random first player" to control which seat players are sent to.
### Allow Undo
Lets players undo their first action of any Action Phase turn (requires browser refresh afterward). In Solo, you can undo repeatedly, all the way back to the start of the phase (refresh after *each*!). Note that in either case, Undo can be abused to peek at the deck.
### Random first player (multiplayer only)
Seats *all* players at the table randomly (otherwise, exactly as entered, beginning with the generation-one start player).
### Show real-time VP (multiplayer only)
Everyone will see a real-time VP total for their opponents, not just for themselves. Includes all point sources, but chairperson/party-leader VPs appear only once the endgame is triggered. Award VPs are assigned as shown on the award tracker (i.e., ignoring that a final production will happen).
### Show timers
A stopwatch is displayed for each player, counting upward whenever the game is waiting on that player. For informational value only - there are no consequences on the game. 
### Beginner Corporation (per-player, under Beginner Options)
Technically the game would start by offering each player a B.C., but that would get very old. So if anyone does want it, choose it here. Gets them into the game quicker without having to make big decisions up front. Expansions except Corporate Era disable this option. In solo just flip the switch called "Beginner".
