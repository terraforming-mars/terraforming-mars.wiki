## Terraforming Mars: Ares	

### What is it?

Ares is a fan-made expansion to Terraforming Mars that refocuses the game on the map of Mars, promoting player interaction on the board. The expansion includes new mechanics, new tiles, new cards as well as replacement cards and tiles. You can read the [rules](https://www.dropbox.com/s/3akc8e6lt3vqrdf/TM%20-%20Ares%20Expansion%20v1-0.pdf?dl=0), watch a [tutorial video](https://www.youtube.com/watch?v=o-QapI2YtX0) or discuss it on [boardgamegeek](https://boardgamegeek.com/thread/2218211/tm-ares-fan-expansion-more-interaction-map-mars).

### Where can I play it?

It’s part of the main repo and available on [http://terraforming-mars.herokuapp.com](http://terraforming-mars.herokuapp.com). Create a new game and select it under `Fan-made`

![](https://user-images.githubusercontent.com/413481/97135104-c1590e80-1725-11eb-9df9-c99131346ff4.png)

### Known game discrepancies

#### Geological Survey vs Mars First

`Mars First` from `Turmoil` has a ruling policy: When you place any tile on Mars, receive 1 steel. It's unclear whether this applies to the `Geological Survey` benefit.

This has turned out to be a tricky decision. The term _grant_ isn't used in the main rulebook, but it appears on `Geological Survey`:
> Effect: When placing a tile grants you any steel, titanium, or heat, you gain one additional of each of those resources that you gain.

So, what _grants_ steel? Is it just those things which with the word "grant" in them, limited to Ares cards and behavior? Makes one wonder whether Geological Survey should even apply to standard placement bonuses.

The current behavior includes the Mars First steel bonus in Geological Survey. I have [asked for a ruling from the expansion designer](https://boardgamegeek.com/thread/2218211/article/36029430#36029430) but they haven't been on bgg since June. Almost the entire time I have designed the code around Ares with the notion that _grant_ as it pertains to tile placement means _any resources received during the call to addTile._

Of course this makes the card more valuable, but players just need to take that into account when calculating their best interests for placing delegates.

So for now, this stands - Geological Survey includes bonuses from a Mars First policy.

#### Ecological Survey vs Arctic Algae

`Arctic Algae` says

> "When anyone places an ocean tile, gain 2 Plants."

`Ecological Survey` says

> When placing a tile grants you any plants, animals or microbes, you gain one additional of each of those resources that you gain.

1. If you place an ocean on a space without plants and Arctic Algae grants you 2 plants. Do you gain a third?
2. If someone else places an ocean, do you gain 2 plants or 3 plants?

For the moment the answer to 1) is yes, and 2) is no. This is the way it's coded up. [I also asked about this on bgg](https://boardgamegeek.com/thread/2218211/article/35853075#35853075). No response yet, and if there is we can open a tracking issue and change it.