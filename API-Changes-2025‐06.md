There's some inconsistencies with cards that are going to change in a single big PR.
The purpose of the change is to standardize some APIs. This means that if you have
custom code on top of these APIs, you **must** update your cards to match.

## Summary of changes

### ICard
1. `ICard.onCardPlayedFromAnyPlayer` is renamed to `onCardPlayedByAnyPlayer`,
   and its parameter order has changed from
   * `(cardOwner, activePlayer, card)` to
   * `(cardOwner, card, activePlayer)`.
2. `ICard.onIncreaseTerraformRating` is renamed to `onIncreaseTerraformRatingByAnyPlayer`,
   and its parameter order has changed from
   * `(active_player, card_owner, ...)` to
   * `(card_owner, active_player, ...)`.
3. `ICard.onIdentification` is renamed to `onIdentificationByAnyPlayer`, and its
   parameter order has changed from
   * `(identifying_player, card_owner, ...)` to
   * `(card_owner, identifying_player, ...)`.
4. `ICard.onColonyAdded` is renamed to `onColonyAddedByAnyPlayer`, and its
   parameter order has changed from
   * `(colony_owner, card_owner, ...)` to
   * `(card_owner, colony_owner, ...)`.
5. These definitions will appear, to help catch migration issues at
   ```ts
   onCardPlayedFromAnyPlayer?: never;
   onIncreaseTerraformRating?: never;
   onIdentification?: never;
   onColonyAdded?: never;
   ```
### ICorporationCard
6. `ICorporationCard` no longer uses `onCardPlayed`.

    When the action is for cards played by any player, use
   `onCardPlayedByAnyPlayer` and when it's only for the card owner, use
   `onCardPlayedForCorps`.
7. `ICorporationCard.playAdditionalCorporationCard` is removed. Just use
   `playCorporationCard`.

8. The following definitions will appear, to help catch migration issues at
   ```ts
   onCorpCardPlayedByAnyPlayer?: never;
   onCardPlayed?: never;
   ```
9. When corporations are played, active project cards with onPlayedEffects will
   be triggered. They are currently not triggered.

## Summary of impact

* Corporation cards will be less sloppy. For instance, this is Point Luna, before and after.

Before
```ts
public onCorpCardPlayed(player: IPlayer, card: ICard) {
  return this.onCardPlayed(player, card);
}

public onCardPlayed(player: IPlayer, card: ICard) {
  if (player.isCorporation(this.name)) {
    const tagCount = player.tags.cardTagCount(card, Tag.EARTH);
    if (tagCount > 0) {
      player.drawCard(tagCount);
    }
  }
}
```

After
```ts
public onCardPlayedForCorps(player: IPlayer, card: ICard) {
  const tagCount = player.tags.cardTagCount(card, Tag.EARTH);
  if (tagCount > 0) {
    player.drawCard(tagCount);
  }
}
```

* `onCardPlayedForCorps` is only necessary because, while it would be better if it were called
  `onCardPlayed`, it already had an `onCardPlayed` and it would be riskier for migration if
   someone skipped the name.
   The method can be named back to `onCardPlayed` sometime near the end of 2025.

* Eventually, within the software, corporation cards will behave as if they were just like
  any other project card or prelude.

## Behavior

Behavior changes when changing the "including this" behavior. For instance,
Pharmacy Union starts with 54 M€. But becase it has 2 microbes, you gain 2
diseases and lose 8 M€ immediately. So Pharmacy Union used to sidestep this:

```ts
startingMegaCredits: 46, // 54 minus 8 for the 2 diseases
```

But because now its own `onCardPlayedByAnyPlayer` is called when it's put into
play, the M€ are deducted as part of the effect, so its starting megacredits
match the original value

```
startingMegaCredits: 54,
```

## Testing
Testing is key when changing an "including this" behavior.
Because now instead of being part of the card's initial behavior, it's
invoked as the card's effect. For instance,

IntragenSanctuaryHeadquarters.spec.ts
```ts
  it('on play', () => {
    expect(card.resourceCount).eq(0);
    card.play(player); // old
    runAllActions(player.game);
    expect(card.resourceCount).eq(1);
  });
```
This used to work because ISH had custom code in `bespokePlay` to apply its
tag. You can choose to directly call code, like so,

```ts
expect(card.resourceCount).eq(0);
card.play(player);
expect(card.resourceCount).eq(0);

card.onCardPlayedByAnyPlayer(player, card, player);
runAllActions(player.game);
expect(card.resourceCount).eq(1);
```
or you can replace `card.play` with `card.playCorporationCard`.
    IntragenSanctuaryHeadquarters.spec.ts
```ts
  it('on play', () => {
    expect(card.resourceCount).eq(0);
    player.playCorporationCard(player); // new
    runAllActions(player.game);
    expect(card.resourceCount).eq(1);
  });
```

## Details

The main issues are:

1. Inconsistent field orders.

    `ICard` and `ICorporationCard` have several callbacks with parameters
    representing two different players. In these cases, one is the active
    player, and one is the card owner. Of course, most of the time they are the
    same person. But, their order is inconsistent.

    Callbacks with the order `card owner, active player`:
    * `onCardPlayedFromAnyPlayer`
    * `onTilePlaced`

    Callbacks with the order `active player, card owner`:
    * `onIncreaseTerraformRating`
    * `onIdentification`
    * `onColonyAdded`
    * `ICorporationCard.onCorpCardPlayed`

    For consistency, the first player parameter will always be the card owner.
    That means three of methods listed will be reordered and given a new name,
    and the fourth will be eliminated.

    `onIncreaseTerraformRatingByAnyPlayer`
    `onIdentificationByAnyPlayer`
    `onColonyAddedByAnyPlayer`

2. `onCardPlayedFromAnyPlayer` is in an awkward order.

   `onCardPlayedFromAnyPlayer` has parameters in this order:
   `(card owner, active player, card)`. Almost every call to `onCardPlayedFromAnyPlayer`
   actually ignores card owner. So this will be reordered to
   `(card owner, card, active player)`, which is a little inconsistent, but OK.

   To prevent issues for migration, `onCardPlayedFromAnyPlayer` will also be
   renamed to `onCardPlayedByAnyPlayer`, and `onCardPlayedFromAnyPlayer` will
   get the type `never`. This will give you compiler errors.

3. `onCardPlayed` for corporations is different from every other card type.

    `onCardPlayed` has one behavior for corporations and one for all other card
    types. That is:
    * The `ICard.onCardPlayed` effect is called only for cards played by the
    owner of that effect.
    * The `ICorporationCard.onCardPlayed` effect is called for cards played by
    any player.

    To alleviate that, `onCardPlayed` will tagged with `never` for
    `ICorporationCard` and corporations will be able to use eithe
    r`onCardPlayedByEveryPlayer` or a custom method for corporations called
    `onCardPlayedForCorps` which works just like `onCardPlayed` for non-corps,
    that is, called only for the player who played the card.

4. `onCorpCardPlayed` is too special, and other functions do nearly the same
   thing.

    This should really just be `onCardPlayedByAnyPlayer`, but also, it's invoked
    for the corporations themselves.

    `onCorpCardPlayed` is being removed in favor of `onCardPlayedByAnyPlayer`.
    This has some serious impact for correctness because `onCardPlayedByAnyPlayer`
    applies to every card played, including the corporation itself.

5. Corporations are played but project cards don't have their effects when the
   corp gets played.

    When corporations are played, `onCardPlayedForCorps` and `onCardPlayedByEveryPlayer`
    will be called, and `onCorpCardPlayed` is phased out. `onCardPlayedByEveryPlayer`
    will also be called for every corp, including itself. So corps with an
    "including this" behavior, behavior which is probably custom-written,
    can be removed. (See HecateSpeditions for an example.)
