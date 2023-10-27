# FAQ specifically for this app.

## You probably want this other FAQ
A richer unofficial FAQ can be found [here](https://github.com/kberg/terraforming-mars-faq/wiki)

## Why can't I play this card?

Typically you can't play a card because:

1. You aren't meeting the card's requirements.
2. The card requires placing a tile in a way that you may not achieve.
3. You're playing with Turmoil, and the card grants you a TR bonus, but you don't have the money for it.

## Solo

### Why can't I place greeneries after my last generation?

In solo mode, victory is decided immediately at the end of the last generation. So for instance, if you are playing the standard solo game, you will **only** win if you have maximized all three global parameters **before** placing final greeneries. In fact, placing final greeneries in solo mode **does not raise the oxygen**. And so, you cannot use final greenery placement to turn a loss into a win.

And so, the app behaves like so:

1. If haven't completed your solo objectives by the final generation, you do not get to place greeneries. It serves no point.
2. If you have completed your solo objectives by the final generation, you may place additional greeneries, which will increase your winning score.

   a. When playing the TR63 variant, final greenery placement does not raise the oxygen.

Other references:
https://github.com/terraforming-mars/terraforming-mars/issues/2055
https://boardgamegeek.com/thread/1705209/official-faq-rules-clarifications (see 'Solo endgame')

## <a name="purge"></a><a href="#purge">Why does the server purge games? Can I get an extension?</a>

On the main server, games are automatically purged after 17 days. Different servers may have different purge rates (which they can do with the `MAX_GAME_DAYS` environment variable.)

Games are purged in order to prevent the server from running out of storage. There was a bug in game purging during December 2022, and we ran out of database space, and nobody could do anything.

Is it possible to extend the game by a day or two? Short answer is no.

Longer answer? Well, anything is possible, but it's manual, difficult, and can put the server at risk. And that's intentional because then everybody would ask for an extension.

Every once in a while we can look at storage and predict whether it's reasonable to add on a day. But we really don't want December 2022 all over again.