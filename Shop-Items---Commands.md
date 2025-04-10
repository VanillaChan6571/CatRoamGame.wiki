# Twitch Cat Roaming Game Shop System

This document explains the new shop system added to the Cat Roaming a Twitch game.

## Shop Items

The shop offers the following items:

1. **Cat Namer** (20,000 VC)
   - Names your cat instead of using the default message
   - Example: "@User's "Mittens" is now in purrsuit~!" instead of "@User's cat is now in purrsuit~!"
   - Usage: `!roamapply collar <Name>` (max 10 characters)

2. **Lick Vanilla's Cream** (7,000 VC)
   - Increases the chances of getting luck multipliers on items for 30 minutes
   - Benefits stack if multiple are used (extends duration and multiplies effect)
   - Usage: `!roamapply creamies`

3. **Epic Vanilla Coin Booster** (14,250 VC)
   - 2.50x coin multiplier for 30 minutes
   - Benefits stack with other boosters
   - Usage: `!roamapply epicboost`

4. **Rare Vanilla Coin Booster** (9,500 VC)
   - 1.75x coin multiplier for 30 minutes
   - Benefits stack with other boosters
   - Usage: `!roamapply rareboost`

5. **Common Vanilla Coin Booster** (6,500 VC)
   - 1.25x coin multiplier for 30 minutes
   - Benefits stack with other boosters
   - Usage: `!roamapply boost`

6. **Catnip 5x** (1,400 VC)
   - Boosts chances of finding better rarities for 5 roams
   - Usage: `!roamapply catnip` (applies 1) or `!roamapply catnip <number>` to use multiple at once

7. **Catnip 1x** (350 VC)
   - Boosts chances of finding better rarities for 1 roam
   - Usage: `!roamapply catnip` (applies 1) or `!roamapply catnip <number>` to use multiple at once

## Commands

### Shop Commands

- `!roamshop` - View the shop and your current coin balance
- `!roamshop <1-7>` - View details about a specific shop item
- `!roambuy <1-7>` - Purchase an item from the shop
- `!roaminv` - View your inventory and active effects
- `!roamapply <command> [params]` - Apply an item from your inventory

### Using Items

When using `!roamapply`, the command used depends on the item:

- Cat Namer: `!roamapply collar Fluffy` (sets your cat's name to "Fluffy")
- Lick Vanilla's Cream: `!roamapply creamies`
- Epic Booster: `!roamapply epicboost`
- Rare Booster: `!roamapply rareboost`
- Common Booster: `!roamapply boost`
- Catnip: `!roamapply catnip` or `!roamapply catnip 3` (to use 3 at once)

If you are currently in a roam when applying a timed item, it will active on your next roam.

## Effect Stacking

- **Coin Boosters**: Multiple boosters multiply together. For example, if you have both a 1.25x and a 1.75x boost active, your final multiplier will be 2.1875x.
- **Lick Vanilla's Cream**: Each application doubles your chance of getting a luck tag.
- **Catnip**: Each application increases your chances of finding better rarities.