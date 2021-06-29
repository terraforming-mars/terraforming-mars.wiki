# The Moon, by [Yaman YILMAZ](https://boardgamegeek.com/user/Myzrym), Art by [David J](https://boardgamegeek.com/user/dd333)

Status: Beta | [Rules](https://github.com/bafolts/terraforming-mars/wiki/The-Moon-Rules) | [BGG source](https://boardgamegeek.com/thread/2273194/fan-made-expansion-moon) 

## What it is
* A separate board, which is the map of Moon itself, where you can place specific tiles.
* Three additional global parameters, Colonization, Logistics and Mining. They also raise TR when increased.
* 100 new project cards, 10 corporations, 5 preludes, 3 standard projects, 2 milestones, 2 awards.
* Colony, Mine, and Road tiles which will be used while building up the Moon map. They award game-end VPs like City-Forest tiles. (ie. Colony and Mine tiles benefit VPs from Road tiles adjacent to them).

You can get a look at all the cards at https://mega.nz/folder/dkY1gITC#VpjykkDlNdzaOoLX6S-iAA. 

<section id="status">

## Game options:

*   **Mandatory Moon Terraforming:** The game end condition also requires completing all three Moon terraforming tracks.

*   **Solo:** When playing solo with The Moon, and including Mandatory Moon Terraforming, the solo player gets two extra generations to complete the game.

</section>

## Issues and AIs

In addition to https://github.com/bafolts/terraforming-mars/issues?q=is%3Aissue+is%3Aopen+moon+in%3Atitle

* Merge addTiles. It won't be that bad.

## Missing Cards

Some cards haven't been implemented. They are listed below with reasons why they aren't implemented.

Mapping the remaining cards:

### 54: Road Piracy

Description: Steal up to 6 steel or 4 titanium from other players (resources can be stolen from more than 1 opponent.)

Problem: Extra work to implement.

### 60: Mooncrate Convoys To Mars

Description: Raise Logistic Rate 1 step. All play ers can sell their steel resources for 3MC each.

Problem: Setting up an interim disruption to the entire flow probably needs some special code. I'm sure it's doable, it's just *work.*

### 61: LunarIndependenceWar

Description: Add your player marker to a city tile and greenery tile owned by an opponent. These count as your tiles as well. Place 3 Destruction Tiles adjacent to colony tiles on The Moon. They give bonuses of 1MC production immediately and -1VP to owners of the colony tiles adjacent to those tiles.

Problem: Having two player markers on one tile breaks the code in a lot of places, and so makes it very unlikely to get implemented. The second half, about the destruction tiles is pretty simple, actually.

### 62: AnOfferHeCannotRefuse

Description: Replace one of the opponents' non-leader delegates with yours, and then you may move it to another party.

Problem: I just don't know enough about Turmoil. This can probably get done.

### 63: HostileTakeover

Description: Add your player marker to a colony tile and mining tile owned by an oponent. These count as your tiles as well.

Problem: This is actually less complicated than Lunar Independence War because moon tiles are pretty localized in a game-sense. But the visualization will be interesting. Probably doable, though.

### 67: HE3Propulsion

Description: You can trade for free once per 3 minung rate each generation

Problem: I just need some more colonies experience.

### 69: LunaArchives

Description: Add 1 science resource for each moon tag you have. You can use resources here as MC to pay for Moon tag cards for 1MC each.

Problem: This will expand and impact SelectHowToPayForProjectCard.

### 76: MartianEmbassy

Description: Raise Mars Planetary Track 1 step for each 3 Moon tags you have.

Problem: Requires the Pathfinder expansion.

### 84: LunaEcumenopolis

Description: Spend 2 Titanium. Place 2 colony tiles adjacent to at least 2 other colony tiles and raise Colony rate 2 steps. Increase your TR 1 step per each colony rate

Problem: This is doable. There are some edge cases to deal with (What if there aren't 2 places where 2 colony tiles are next to each other, etc?) that kept me from being particularly focused on it.

### xx: LunaTradeFederation

Description: Effect: You may use titanium resources as 2MC each, but not vice versa.

Problem: Originally I thought this would be *too* difficult, but it would just impact SelectHowToPay and SelectHowToPayForProjectCard (in the case where space tags aren't played.) So I think it's doable. Huh.
