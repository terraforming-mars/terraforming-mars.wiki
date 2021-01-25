# The Moon, by [Yaman YILMAZ](https://boardgamegeek.com/user/Myzrym)

State: very early feedback testing only.

There's a [discussion thread here on BGG](https://boardgamegeek.com/thread/2273194/fan-made-expansion-moon), From that page:

* A separate board, which is the map of Moon itself, where you can place specific tiles.
* Three additional global parameters, Colonization, Logistics and Mining. They also raise TR when increased.
* 100 new project cards, 10 corporations, 5 preludes, 3 standard projects, 2 milestones, 2 awards.
* Colony, Mine, and Road tiles which will be used while building up the Moon map. They award game-end VPs like City-Forest tiles. (ie. Colony and Mine tiles benefit VPs from Road tiles adjacent to them).

https://github.com/bafolts/terraforming-mars/issues/2146 is the main tracking bug, where major updates will go.

It is available for preview at http://terraforming-mars-kberg.herokuapp.com

You can get a look at all the cards, and the new map, at https://mega.nz/folder/dkY1gITC#VpjykkDlNdzaOoLX6S-iAA. At the moment I'm not planning on using the version of the map with space bonuses.

## Known issues
* Of the 100 project cards, 84 have behavior, 53 have decent rendering.
* Of the 10 corporation cards, 2 have behavior and rendering.
* All standard projects and preludes have behavior and rendering.
* Both milestones and awards have been coded, not rendered.
* This game relies on being able to pay units of steel and titanium as part of a card's cost, and not because of building or space tags. It is VERY EASY to circumvent this in certain circumstances, where you will wind up with a negative number of steel or titanium units.