# Delta Project

Designed by the organizers of the Dutch Open, for the **Dutch Open 2026** Terraforming Mars tournament.

Implemented by [@TarunTheo13](https://github.com/TarunTheo13).

Status: [ In Development | **α - Alpha** | β - Beta | Available ] | [Source page (rules, print-and-play)](https://terraformingmars.nl/delta-project/) | [How-to-play video (2 min)](https://youtu.be/4GBAgCDW7kA)

## What is it?

Delta Project is a mini-expansion built around a single new Prelude card and a shared progress track. Players spend energy to advance their token along the Delta Project track, claiming a reward at each position they land on, and racing for two limited Victory Point spots at the top.

## What's New

- A single new Prelude card: **Delta Project** (DP01)
- A shared Delta Project track with 12 positions (0–11), each (except start and the VP spots) associated with a different tag
- A new repeatable player action that converts energy into track progress and resource rewards
- Two end-game VP spots on the track, each claimable by only one player

## Enabling the expansion

The Delta Project is an opt-in game option. When enabled, **every player automatically starts with the Delta Project prelude in their tableau**. The card is not drafted, is not part of any deck, and cannot be discarded — its action is available to every player from generation 1 onwards.

The card respects `customPreludes` and `bannedCards`, so it can be removed from the game via the standard expansion-tweaking options if a host wants the track to appear only for some players or not at all.

## The Track

The Delta Project track has 12 positions. Each player starts on position 0.

| Position | Tag required | Reward when landed on |
|---|---|---|
| 0 | — | _(starting space)_ |
| 1 | Building | Gain 2 steel **or** 2 plants |
| 2 | Power | +1 energy production **or** +1 heat production |
| 3 | Earth | +2 M€ production |
| 4 | Space | +1 titanium production |
| 5 | Science | Look at the top 4 cards of the deck, take up to 2, discard the rest |
| 6 | Plant | Gain 1 plant for each plant tag you have in play |
| 7 | Microbe | Take an action of a blue card you have already used this generation |
| 8 | Jovian | Gain a permanent Jovian tag (triggers Saturn Systems, Ringcom, etc.) |
| 9 | Animal | Add 2 animals to any one card |
| 10 | — | **2 VP** at end of game (only one player may hold this spot) |
| 11 | — | **5 VP** at end of game (only one player may hold this spot) |

## The Action

The Delta Project card has a single action:

> Spend X energy to move X steps along the Delta Project track.

The tag requirement at each position is checked against the tags you have in play. To advance from your current position by X steps, you must have **every** tag listed between your current position (exclusive) and your destination (inclusive). Wild tags substitute for any missing tag — **one wild tag covers one missing tag**.

- Energy cost equals the number of steps you advance.
- You may only land on the VP positions if no other player already occupies that position.
- When you make a multi-step jump, you only collect the reward of the position you **land on** — the rewards on the intermediate positions are skipped.

### Examples

**Example (single step):** You have a Building tag and 1 energy. You spend 1 energy to advance from 0 to 1, and choose to gain 2 steel.

**Example (multi-step):** You have Building, Power, and Earth tags in play, and 3 energy. You can spend 3 energy in one action to advance from 0 directly to 3, gaining +2 M€ production. You do **not** also collect the rewards for prior positions.

**Example (wild tags):** You have Building and Earth tags but no Power tag, plus one Wild tag. The wild covers the missing Power requirement, so you may still advance to position 3 (or further, as long as your wild tags cover all missing requirements between here and the destination).

**Example (Jovian bonus):** When you reach the Jovian Tag position, you gain a permanent Jovian tag.

**Example (VP spots):** Two players are racing for the VP spaces. The first player to land on position 10 claims the 2 VP spot. A second player who would land on 10 must instead overshoot to 11 (paying more energy) to claim the 5 VP spot - they cannot share the 2 VP space.

## End-game scoring

- A player whose token ends the game on position 10 scores **2 VP**.
- A player whose token ends the game on position 11 scores **5 VP**.
- No VP is awarded for being on any other position.

## Compatibility

Because the prelude is granted automatically to every player, it bypasses Prelude drafting. If you are playing **without** the Prelude expansion, Delta Project can still be enabled — the card is added directly to each player's tableau independently of the Prelude deck.