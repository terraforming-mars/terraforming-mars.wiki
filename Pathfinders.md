# Pathfinders

**Status: Available**

**Bugs:** [link](https://github.com/terraforming-mars/terraforming-mars/issues?q=is%3Aissue+is%3Aopen+%5Bpf%5D)

## Rules

The expansion focuses on the theme of expansion of humanity in the solar system. Building new societies and
culture. Focusing on some extra projects on Mars connected with information and culture.

### What’s New
<table>
<tr><td valign="top">
<ul>
<li> ~70 new project cards
<li> 12 new corporation cards
<li> ~15 new preludes
<li> 6 new global events
<li> Planetary influence track
<li> New tags (mars, clone)
<li> New resource type (data)
</td>
<td>
<img src="https://user-images.githubusercontent.com/413481/181871102-092ba636-be79-405b-a533-f672618c077c.png" width="225" height="300">
</td>
</tr>
</table>

### The Clone tag

When playing a card with a Clone tag, you get to choose which planet it represents when you play it. That's
Venus, Earth, Mars, Jupiter (or The Moon, when you're playing with The Moon expansion.) The tag remains that
new type for the rest of the game, and any effect for playing a card of that tag type takes immediate effect.

**Example**: You previously played the _Saturn Systems_ corporation which gives you 1 M€  production anytime someone plays a Jovian tag. Somebody then plays _Lobby Halls_ which has a Clone tag, and chooses to turn the it into a Jovian tag. The Jovian track rises one step, and you gain 1 M€ production.

**Example**: You previously played _Venus Waystation_ which gives you a 2 M€  discount on all cards with a Venus Tag. You then play _Lobby Halls_ which has a Clone tag, and you choose to turn the Clone tag into a Venus tag. While the Venus track rises one step, _Venus Waystation_'s effect does not apply, since the discount only applies to paying for the project card, which happened before you chose the tag type.

### The Data resource

Pathfinders also introduces a new resource: Data! Data represents information that may be of value in
the development of the solar system. Data is collected on cards and work in the same way as microbes and animals.

(Data is also used in [The Moon](https://github.com/terraforming-mars/terraforming-mars/wiki/The-Moon) expansion.)

### The Planetary Influence Tracks

Planetary influence tracks represent the cultural impact of each planet upon the nascent Solar civilization.
They are **not** Global Parameters, although they can be increased in a similar fashion. Instead of cards or
Standard Projects increasing planetary influence tracks, each time ANY player plays a card with any planetary
tag(s) (Venus, Earth, Mars, Jupiter, or the Moon*), that player immediately increases the matching planetary
influence track by one space for each such tag on that card.

\* Yeah. The Moon is not a planet, we know.

**Example**: When you play the *Rare-Earth Elements* card which has an Earth and a Mars tag, you increase
both the Earth and Mars tracks one step each.

### Bonus steps

This way the society that gains more attention and progress gives something back to the corporations.
Every few steps every player receives a small reward. Rewards are connected thematically to the planet.
Everyone receives the reward so everyone has an incentive to work on increasing the planetary tracks.
Since everyone has a reason to contribute, some new strategies arise.

Rewards become better the higher the tracks go. Additionally, in most cases, the player who increased
the track to that level gains an _additional_ reward.

Track symbols as follows:

`^` - the player who increased the track to that step gains this reward;

`*` - every player gets this reward, including the player who increased the track (in addition to the `^` reward);

`!` - the player with the most of that planetary tag gains the reward (always the last space of the track for the biggest contributor).

Do not expect to reach the highest level each game but every maximum level is achievable. Make your
own story of the exploration and which planet progressed the furthest.

## Compatibility issues

This expansion, more than most, has its variants out on the web, and [this is the implementation we use](https://www.dropbox.com/s/9clquiozumkassy/Terraforming%20Mars%20Pathfinders%20Duststorm%20Edition%20ENG.rar?dl=0). It contains the rulebook and a list of all the cards.

The expansion has components that touch on Colonies, Turmoil, Venus, and also The Moon. The Moon track comes from [David J.](https://boardgamegeek.com/thread/2492137/article/35678290#35678290) (see the Solar Board without the Mercurial Market.)

### Rule Adjustments

Many rules in the game are not clear, and so we had to make some decisions, such as:

* VP rewards on the planetary track are gained at the time the track position is reached, and not re-evaluated at game end.

*  If The New Space Race is in the same deck as By-Election (Promo), one will be randomly removed from the game. This is because they both change the Ruling Party for the first generation.

## Unimplemented features / cards

![#f03c15](http://via.placeholder.com/15/f03c15/000000?text=+) `Unlikely`
![#c5f015](http://via.placeholder.com/15/c5f015/000000?text=+) `Maybe`
![#1589F0](http://via.placeholder.com/15/1589F0/000000?text=+) `Probably`
### Project cards:
* ![#c5f015](http://via.placeholder.com/15/c5f015/000000?text=+) **59 Curiosity Labs:** _You can gather microbes or data on
this card._ Making the app support one card with two resource types is nearly impossible. (MAYBE I can do it with a proxy card.)
* ![#f03c15](http://via.placeholder.com/15/f03c15/000000?text=+) **13 Martian Transhipment Station:** _For every Mars or space tag you play
(including these), add 1 data to this card. You can use
any data on this card as steel or plant or energy or heat._ That might be doable, but what a mess. I think it's too much work.
* ![#f03c15](http://via.placeholder.com/15/f03c15/000000?text=+) **T4 Gateway Station:** _Place a city tile on the orbit of Mars (adjacent to but outside of its areas)._ Wow, a board space outside the map grid? Don't expect it. I mean, it's doable, but I'm not putting that kind of stress on the rest of the game.

### Corporation cards:

* ![#c5f015](http://via.placeholder.com/15/c5f015/000000?text=+) SolBank: _Effect: Whenever you spend M€ (or steel or titanium) add 1 data to this card. Effect: During production phase convert each data from this card into 1M€ each._ Spending resources like this isn't that easily centralized.
* ![#c5f015](http://via.placeholder.com/15/c5f015/000000?text=+) MarsFrontierAlliance: _When you reveal this card, select any remaining political program tile (you may use its effect as a passive effect of your corporation or as ruling party this generation). Effect: After new ruling party is chosen, place the political program tile of the second most popular party on this card (you may use its effect as a  passive effect of your corporation or as ruling party this generation)._
Card viz might be tricky, but it's doable.
* ![#f03c15](http://via.placeholder.com/15/f03c15/000000?text=+) Planet PR: _Each time you play 2 of the same planetary tags in a row (including this), raise the planetary influence track by 1 extra level and get 2M€._ Looks neat, but tricky, and also a weak card.
* ![#f03c15](http://via.placeholder.com/15/f03c15/000000?text=+) Sistemas Seebeck: _You can use energy and heat (and production of energy and heat) interchangeably as one resource._ Having this card work as both heat and energy seems not possible.
* ![#f03c15](http://via.placeholder.com/15/f03c15/000000?text=+) Spire: _Effect: When you play a given tag put a corresponding resource on this card. OR When you play a given tag, take a corresponding resource from this card and put it on a card you play or on the production board. If you cannot, put it on any other eligible card._ This is a visualization nightmare.
* ![#f03c15](http://via.placeholder.com/15/f03c15/000000?text=+) Gagarin Mobile Base: _Action: move the Gagarin Mobile Base marker to any (even reserved) nearest empty area. Collect the bonus from this area. Mark the previous area with a bronze cube. When another player places a tile on the station's location, move it to any nearest area and collect the bonus from that area. Gagarin can only move to areas where it havent been before._ I wish this was easy to add. I love the idea of driving a vehicle across the surface.

### Preludes
* ![#1589F0](http://via.placeholder.com/15/1589F0/000000?text=+)  Consolidation: Once Merger is complete, this is a quick follow. Of course, it means that a player could have three corporations, wow.