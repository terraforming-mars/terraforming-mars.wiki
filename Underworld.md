# Underworld

Designer: https://boardgamegeek.com/user/Eps01

Status: [ _**In Development**_ | α | β - Beta | Available ] | [Reference implementation](https://www.dropbox.com/s/013g1jrant1qhzg/TM%20Underworld.zip?dl=0) | [Underworld 2](https://www.dropbox.com/scl/fi/bg1d1bh5zzcp9j8glomz3/TM-Underworld-2.zip?rlkey=fizal1zrc5d43hso1zgidsl6z&e=1&dl=0) | [BGG page](https://boardgamegeek.com/thread/2907313/fan-expansion-tm-underworld)

**NOTE: Underworld is being slowly replaced with its successor, Underworld 2. As such, the expansion
is moving back to alpha status.**

Terraforming Mars: Underworld is a fan-expansion that re-focuses the game on the main Mars
board, by introducing a second layer of resources on it, buried deep beneath the surface. It also
introduces a new resource: Corruption, which adds depth to corporate warfare, as well as to cards with
negative score.

## Status

* Patent Manipulation (U26): Drawing a prelude back in hand and replayable, eeeep.
* Space Wargames (U48): Takes control of the first player marker. That's not broken? The player to their right is going to be miserable.
* Space Privateers (U50): Probably a little hard, not terribly hard.
* Micro-Geodesics (U56): now spelled Micro-geodezics? Spending one of your claimed resource tokens requires a lot of visual work.
* Corporate Theft (U61): I have the basics for this, but tests will be difficult. It's doable.
* Monopoly (U65): Steal 2 units of a resource from each player. Not so hard I think.
* Underground Shelters (U72): Requires a new form of visualization for resource tokens.
* Aeron Genomics: Spending 2 of your underground resources requires yet another visualization bit of work.
* Kingdom of Tauraro: I forget why this is so hard. It'll get there.
* New underground resources: 
  * mcprod1pertemp: not hard
  * sciencetag: not too hard
  * planttag: not too hard
  * volcanicoceanspace: medium hard
  * place6mc: I think not too hard?
  * oceanrequirementmod: gonna need some work.
  * oxygenrequirementmod: gonna need some work.
  * temprequirementmod: gonna need some work.
};

## Theme

This new expansion focuses on the Mars board and all of the riches hidden beneath its surface. Identify spaces on the board to find valuable underground resources, then Excavate them in your bid for victory. As a side benefit, the network of tunnels you’ll create is an ideal place for various shady activities, outside of UNMI’s prying sight. Use your connections with the criminal world to stave off assaults and act with impunity. But watch out! Get too corrupt too quickly, and you’ll find yourself on the receiving end of a Class-Action Lawsuit.

# Details about status

## Underworld 2 Status

Underworld 2 is going to replace Underworld in place. Right now, some of the cards have been reimplemented, including 9 new cards. The new Crime tag is also in the game.

## Overall Status

The basic functionality is available, including
* Identifying and excavating underground resources
* Collecting corruption, using it to block damage, engage in Turmoil collusion, and end-game score bribing
* 86 project cards (of 90)
* 11 corporations (of 12)
* 14 preludes (of 15)
* 5 global events
* 2 awards
* 2 milestones
* No colonies or anything not mentioned.

## Cards unlikely to be implemented:
* **U12: Social Engineering** - Using another player's action crosses too many issues.
* **[Corp] Ares Media.** It's doable, but it's another "event cards are face up" corporation, but we don't need another one.
* [**Prelude] Intellectual Property Theft** - Copying another player's face-up Prelude might clash with Prelude 2. _Maybe_ it can be literally duplicated in an online format, but that also leads to issues not worth chasing down for one card.
* **[Colonies] Amalthea, Phobos, Oberon** They all seem kinda OP, don't they?
