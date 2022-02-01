# The Moon, by [Yaman YILMAZ](https://boardgamegeek.com/user/Myzrym), Art by [David J](https://boardgamegeek.com/user/dd333)

Status: Released | [Rules](https://github.com/bafolts/terraforming-mars/wiki/The-Moon-Rules) | [BGG source](https://boardgamegeek.com/thread/2273194/fan-made-expansion-moon) 

## What it is
* A separate board, which is the map of Moon itself, where you can place specific tiles.
* Three additional global parameters, Colonization, Logistics and Mining. They also raise TR when increased.
* 100 new project cards, 10 corporations, 5 preludes, 3 standard projects, 2 milestones, 2 awards.
* Colony, Mine, and Road tiles which will be used while building up the Moon map. They award game-end VPs like City-Forest tiles. (ie. Colony and Mine tiles benefit VPs from Road tiles adjacent to them).

You can get a look at all the cards at https://mega.nz/folder/dkY1gITC#VpjykkDlNdzaOoLX6S-iAA. 

<section id="status">

## Game options:

*   **Mandatory Moon Terraforming:** The game end condition also requires completing all three Moon terraforming tracks.

*   **Standard Project Variant:** The three Moon standard projects can be gained without steel or titanium, at a slightly increased cost.

*   **Solo:** When playing solo with The Moon, and including Mandatory Moon Terraforming, the solo player gets two additional generations to complete the game.

</section>

## Issues and AIs

In addition to https://github.com/bafolts/terraforming-mars/issues?q=is%3Aissue+is%3Aopen+moon+in%3Atitle

* Merge addTiles. It won't be that bad.

## Unimplemented Features / Cards

![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) `Unlikely` 
![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+) `Maybe`
![#1589F0](https://via.placeholder.com/15/1589F0/000000?text=+) `Probably`

* ![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+) **54: Road Piracy**: _Steal up to 6 steel or 4 titanium from other players (resources can be stolen from more than 1 opponent.)_: Extra work to implement.

* ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) **61: LunarIndependenceWar**: _Add your player marker to a city tile and greenery tile owned by an opponent. These count as your tiles as well. Place 3 Destruction Tiles adjacent to colony tiles on The Moon. They give bonuses of 1MC production immediately and -1VP to owners of the colony tiles adjacent to those tiles._: Having two player markers on one tile breaks the code in a lot of places, and so makes it very unlikely to get implemented. The second half, about the destruction tiles is pretty simple, actually.

* ![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+)**63: HostileTakeover**: _Add your player marker to a colony tile and mining tile owned by an oponent. These count as your tiles as well._ This is actually less complicated than Lunar Independence War because moon tiles are pretty localized in a game-sense. But the visualization will be interesting. Probably doable, though.

* ![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+) **67: HE3Propulsion**:  _You can trade for free once per 3 mining rate each generation_ I just need some more colonies experience.

* ![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+)**Corp: LunaTradeFederation**: _Effect: You may use titanium resources as 2MC each, but not vice versa._ Originally I thought this would be *too* difficult, but it would just impact SelectHowToPay and SelectHowToPayForProjectCard (in the case where space tags aren't played.) So I think it's doable. Huh.
