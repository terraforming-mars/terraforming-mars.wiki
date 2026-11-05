# FAQ specifically for this app

## You probably want this other FAQ
A richer unofficial FAQ can be found [here](https://github.com/kberg/terraforming-mars-faq/wiki)

## Why can't I play this card?

The most common reasons why you might be surprised about a card you can't play is because:

1. You aren't meeting the card's requirements.
2. The card requires placing a tile in a way that you may not achieve.
3. You're playing with Turmoil, the card grants you a TR bonus, but you don't have the money for it.
4. You're playing with Turmoil, the card adds more delegates than you have. _For example, you cannot take a card action that places 4 delegates, if you only have 2 free delegates._

## Why doesn't the log say that I got resources from an action?

You probably did get the resources. The app doesn't log _everything_ that happens.

Isn't that annoying? Yeah, it is.

If we logged _everything_ a) the log would get harder to read and b) the app would be at higher risk of crashing. So for now some things just don't get logged.

It's a bit awkward. We used to only log things that were special (e.g. we know that you got 1 heat production, you just played Micro Mills.) But we don't often know that your effect got you steel instead of titanium. Partly because code was different back then, and partly because we could run out of disk space of we logged everything.

Redoing how we log might work. /shrug.

## Why aren't tags on my event card taken into consideration?

https://github.com/terraforming-mars/faq/wiki#do-tags-on-event-cards-have-any-effects

In the physical game, event cards, once turned over, are out of play until the end of the game. The tags on those cards are used almost exclusively for discounts (e.g. the building tag for steel) or effects (e.g. earth tag discounts.) So event cards are almost exclusively ignored after they're played. Space events don't count for Toll Station, for instance. They don't count for milestones, and they don't count for awards, and their tags don't count for cards with VP per tag (e.g. Jovian events.)

The only way they count after play is that their VP icons are counted.

## Reds are in power. The app won't let me take an action. I don't have enough M€ but have effects that would cover Reds policy costs.

In the physical game, you can raise your TR before you have the M€ to pay for Reds costs, as long as you pay them by the end of the action. The problem is that it would take too much work to effectively predict whether downstream effects would offset reds costs.

So, this app only counts M€ you have at the start of the action. It's possible this could change, but not for some time.

## Why can't I place greeneries after my last generation?

In solo mode, victory is decided immediately at the end of the last generation. So for instance, if you are playing the standard solo game, you will **only** win if you have maximized all three global parameters **before** placing final greeneries. In fact, placing final greeneries in solo mode **does not raise the oxygen**. And so, you cannot use final greenery placement to turn a loss into a win.

And so, the app behaves like so:

1. If haven't completed your solo objectives by the final generation, you do not get to place greeneries. It serves no point.
2. If you have completed your solo objectives by the final generation, you may place additional greeneries, which will increase your winning score.

   a. When playing the TR63 variant, final greenery placement does not raise the oxygen.

Other references:
https://github.com/terraforming-mars/terraforming-mars/issues/2055
https://boardgamegeek.com/thread/1705209/official-faq-rules-clarifications (see 'Solo endgame')

## <a name="purge"></a><a href="#purge">Why does the server purge games? Can I get an extension?</a>

**NOTE:** Games are temporarily being purged after only 9 days, due to a change in database plan. Hopefully we can get back to 17 days, but not for a while.

On the main server, games are automatically purged after 17 days. Different servers may have different purge rates (which they can do with the `MAX_GAME_DAYS` environment variable.)

Games are purged in order to prevent the server from running out of storage. There was a bug in game purging during December 2022, and we ran out of database space, and nobody could do anything.

Is it possible to extend the game by a day or two? Short answer is no.

Longer answer? Well, anything is possible, but it's manual, difficult, and can put the server at risk. And that's intentional because then everybody would ask for an extension.

Every once in a while we can look at storage and predict whether it's reasonable to add on a day. But we really don't want December 2022 all over again.

## Why can I spend resources or money to raise global parameters that are already at their goal?

Spending resources that would raise a global parameter are legal even after it's reached it's goal. From the rulebook:

![image](https://github.com/terraforming-mars/terraforming-mars/assets/413481/14b11c58-9585-4f5a-a2bc-20168572da73)

> When a global parameter has reached its goal, it can’t be raised any further, and so does not increase your
TR. You may still play cards and actions that increase the parameter - just ignore that part of the effect.

As to why, it's useful in hotly contested games when a player wants to take several actions in order undisturbed. If a player has spare heat (or gasp, spare money) raising the global parameter as an action lets them keep playing without having to pass. This is generally referred to as a "stall action."

## Why does the state of my game reset after a long delay?

The server automatically restarts a couple of times a day, most often because the server runs out of memory. Even with a lot of work, Heroku will still start the server at least once per day. [ref](https://devcenter.heroku.com/articles/dyno-restarts) When it restarts, it loses some of the
game state that was only in memory. So if you have a long delay between draft rounds, the server
might restart, but you'll lose some of your partial draft.

The solution is to store more state, and store it more often.
This is a pretty tricky problem to solve, and would not only cost
engineering time, disk space, and money.

It will be a long time before such a feature goes live. Unfortunately,
the best answer right now is "play a little faster," or don't mind
the delays.

## What official cards are not yet implemented?

* X43 - Head start - It was been implemented, but keeps breaking things. It's been removed.
* X54 - Established Methods - getting Established methods just right is too hard. So there's a local rule: If you cannot afford a second standard project, spend 10 M€ instead, or as much as possible.

<a name="custom-prelude-lists"/>

## Why am I being warned about having not enough preludes?

Some cards in your game require drawing more preludes. If the draw pile of Preludes runs out, the app will reshuffle the discard pile. And if the discard pile runs out, your game will behave in surprising ways, maybe even becoming unplayable.

## Is Prelude 2 implemented? What about the other new things that came from the Kickstarter campaign?

Implemented:
* Prelude 2
* Promos from the campaign (mostly)
* The four new maps: Utopia Planitia, Vastitas Borealis Nova, Terra Cimmeria Nova, and Amazonis Planitia, with their milestones and awards.

Simple implementation:
* New milestones and awards expansion

In development:
* Automa (MarsBot)

## Amazonis Planitia

### How does the two delegate space work?

The two delegates end up in the same political party

### How does the solo mode get impacted with Amazonis Planitia?

Games go 1 generation longer, except when using the TR63 variant.