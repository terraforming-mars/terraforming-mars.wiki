# The Moon, by [Yaman YILMAZ](https://boardgamegeek.com/user/Myzrym), Art by [David J](https://boardgamegeek.com/user/dd333)

State: Alpha.

## Game options:

*   **Mandatory Moon Terraforming:** The game end condition also requires completing all three Moon terraforming tracks.

*   **Solo:** When playing solo with The Moon, and including Mandatory Moon Terraforming, the solo player gets two extra generations to complete the game.

## Current status
Game is in alpha. Some cards are still being added, most cards work. A new board is in flight. Many of the cards look TERRIBLE.
</section>

### Things to fix before Beta

1.  New moon board (:heavy_check_mark:)
2.  Fix the cards with the most egregous visualization issues. (In review)
3.  Include the milestone and award. (Under development)

### Known issues and AIs

* Merge addTiles. It won't be that bad.

* Fix the SelectHowToPayForProjectCard ui to confirm alloys are well used.

* Both milestones and awards have been coded, not rendered.

* https://github.com/bafolts/terraforming-mars/issues/2858: [The Moon] Luna Project Office is kinda broken #2858

* https://github.com/bafolts/terraforming-mars/issues/2781: Moon: Colonist shuttles made alloys negative, and player couldn't play cards #2781

* https://github.com/bafolts/terraforming-mars/issues/2765 - decide on whether moon parameters are global parameters.
  * Remember to  add TurmoilHandler.onGlobalParameterIncrease(player, GlobalParameter.TEMPERATURE, steps);

* https://github.com/bafolts/terraforming-mars/issues/2241 - New Standard Projects cards are too small for The Moon.

* Rename Logistic rate Logistics rate, and Colony rate Colonization rate.

## What it is
There's a [discussion thread here on BGG](https://boardgamegeek.com/thread/2273194/fan-made-expansion-moon), From that page:

* A separate board, which is the map of Moon itself, where you can place specific tiles.
* Three additional global parameters, Colonization, Logistics and Mining. They also raise TR when increased.
* 100 new project cards, 10 corporations, 5 preludes, 3 standard projects, 2 milestones, 2 awards.
* Colony, Mine, and Road tiles which will be used while building up the Moon map. They award game-end VPs like City-Forest tiles. (ie. Colony and Mine tiles benefit VPs from Road tiles adjacent to them).

https://github.com/bafolts/terraforming-mars/issues/2146 is the main tracking bug, where major updates will go.

You can get a look at all the cards at https://mega.nz/folder/dkY1gITC#VpjykkDlNdzaOoLX6S-iAA. It's currently using the map from the first link on the main discussion thread (5 rows) but will be adapted to use the 6 rows on this map, including the space and track bonuses.
<section id="status">

## Remaining cards with viz issues

Medium: Darkside Incubation Plant, Darkside Mining Syndicate, Darkside Observatory, Earth Embassy, Luna Political Institute, Luna Project Office, Luna Train Station, Mooncrate Block Factory, Staging Station Behemoth

Medium-Low: Luna Resort, Luna Senate, Lunar Security Stations, Microsingularity Plant

Low: Restore the Moon custom icon, HE3 Production Quotas, Ancient Shipyards, Grand Luna Academy, Luna Trade Station, Mare Serenitatis Mine, We Grow As One, The two standard projects Lunar Habitat and Lunar Mine, Every Corporation, Luna Mining hub