**TODO: This is a proposed new "Help" page. Its goal is to convey complete and correct understanding to readers, in as simple a manner as humanly possible. If the proposal is not accepted, please delete it.**

# Rule changes for Solo (1-player) play

Try to meet the victory condition in time, and score as many VPs as you can in the process.

## How it works

* You always play a fixed number of generations: 14 for the base game, but subject to "Expansion changes" below. Maxing parameters early does not end the game.
* In the final generation, victory is checked immediately after production. The victory condition depends on the game option you chose:
   * **Standard Solo Mode:** win if every global parameter is maxed at this time.
   * **TR Solo Mode:** win if your TR is 63 or higher at this time. In this mode an extra Standard Project is available, called "Buffer Gas": pay 16 MC for 1 TR.
* Then the endgame proceeds normally. During final plant conversion, you can still get TR to improve your score, but you can't reverse a loss. (See "Known issues" below.)

## Other changes

* You'll start with a Terraform Rating of 14, not 20.
* There are no milestones or awards.
* You have an invisible opponent. This player doesn't *do* anything, but:
   * has 2 city tiles, and a greenery tile next to each, placed randomly (details on [page 13](https://www.fryxgames.se/TerraformingMars/TMRULESFINAL.pdf#page=13)). Though already visible on the board from the start, they are technically played just after your corporation and *can* trigger [its effects](https://raw.githubusercontent.com/vsrisuknimit/tm-discord-bot/master/TM_cards/corp08-tharsis_republic.png). They have no player cube, but are real [opponent tiles](https://raw.githubusercontent.com/vsrisuknimit/tm-discord-bot/master/TM_cards/corp35-philares.png).
   * has infinite production and resources of all kinds. Your cards can reduce/remove them, and it's treated as having [actually happened](https://ssimeonoff.github.io/cards-list#024#035#124#C02#X16#CORP34) despite being invisible.

## Expansion changes/clarifications

Either solo mode can be played with any combination of expansions, except that the Corporate Era expansion is always mandatory.

* **Prelude:** The game ends 2 generations earlier (e.g., 12 instead of 14).
* **Colonies:** At game start, lose 2 MC production. During Initial Research, draw 4 colony tiles and discard one.
* **Turmoil:** The Reds Party ruling bonus is awarded if your TR is 20 or less. Your invisible opponent has no delegates; there are only yours and the neutral ones.
* **Venus Next:** In Standard Solo Mode only: the Venus track must also be maxed to win. You get to control every World Government Terraforming.
* **The Moon** [fan expansion]: *(experimental rule)* In Standard Solo Mode only: all Moon tracks must also be maxed to win, but you get to play 2 extra generations.

## Known issues

Small deviations from the rules above are tracked here: [#2861](https://github.com/bafolts/terraforming-mars/issues/2861) [#2055](https://github.com/bafolts/terraforming-mars/issues/2055) [#2848](https://github.com/bafolts/terraforming-mars/issues/2848).
