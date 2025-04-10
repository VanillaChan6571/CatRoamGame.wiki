# Cat Roaming Game Commands Documentation

This document provides a complete reference for all commands available in the Cat Roaming Twitch game.

## Core Game Commands

### `!roam`
Sends your cat on a roaming adventure to find items.

- **Usage**: `!roam`
- **Cooldown**: No personal cooldown, but chat has a 10-second cooldown between messages
- **Description**: Your cat will roam for 2 minutes and return with an item of varying rarity and value
- **Example**: `@User's cat is now in purrsuit~!`

### `!roamboards` or `!roamboard`
Shows the leaderboard of players with the most total Vanilla Coins (VC).

- **Usage**: `!roamboards`
- **Cooldown**: 10 seconds (global chat cooldown)
- **Description**: Displays the top 5 players ranked by total coin value collected
- **Example**: `Top Roamers (Total Coins): #1 @UserA (25000 VC), #2 @UserB (18500 VC), #3 @UserC (12340 VC)`

### `!roamcaughts` or `!roamcaught`
Shows the leaderboard of players with the best single catches.

- **Usage**: `!roamcaughts`
- **Cooldown**: 10 seconds (global chat cooldown)
- **Description**: Displays the top 5 players ranked by their highest value single catch
- **Example**: `Top Catches (Best Single Catch): #1 @UserA (8500 VC), #2 @UserB (4500 VC), #3 @UserC (3200 VC)`
## Shop Commands

### `!roamshop`
View the Vanilla Coin shop and your current coin balance.

- **Usage**: `!roamshop`
- **Cooldown**: 10 seconds (global chat cooldown)
- **Description**: Shows a welcome message with your current coin balance and instructions
- **Example**: `@User, Welcome to the Vanilla Coin Shop! You have 12340 VC. View items with !roamshop 1-7 or buy with !roambuy <item_number>`

### `!roamshop <number>`
View details about a specific shop item.

- **Usage**: `!roamshop <1-7>`
- **Cooldown**: 10 seconds (global chat cooldown)
- **Description**: Provides detailed information about the specified shop item
- **Example**: `@User, Cat Namer (20000 VC): Name your cat (up to 10 characters). Use !roambuy 1 to purchase.`

### `!roambuy <number>`
Purchase an item from the shop.

- **Usage**: `!roambuy <1-7>`
- **Cooldown**: 10 seconds (global chat cooldown)
- **Description**: Buys the specified item if you have enough coins
- **Example**: `@User, Successfully purchased Catnip 1x! Use !roaminv to view your inventory.`

### `!roaminv` or `!roaminventory`
View your inventory and active effects.

- **Usage**: `!roaminv`
- **Cooldown**: 10 seconds (global chat cooldown)
- **Description**: Shows all items in your inventory and any currently active effects
- **Example**: `@User, Your inventory: Cat Namer (1x), Catnip 1x (5x). Use !roamapply <type> to use an item.`
- **Example (active effects)**: `@User, Active effects: Epic Vanilla Coin Booster (25m left), Catnip 1x (3x). Your cat name: "Fluffy"`

### `!roamapply <type> [params]`
Apply an item effect from your inventory.

- **Usage**: 
  - `!roamapply collar <name>` - Name your cat (max 10 characters)
  - `!roamapply creamies` - Apply Lick Vanilla's Cream
  - `!roamapply epicboost` - Apply Epic Vanilla Coin Booster
  - `!roamapply rareboost` - Apply Rare Vanilla Coin Booster
  - `!roamapply boost` - Apply Common Vanilla Coin Booster
  - `!roamapply catnip [number]` - Apply Catnip, optionally specify quantity
- **Cooldown**: 10 seconds (global chat cooldown)
- **Description**: Activates an item from your inventory with its associated effect
- **Example**: `@User, Your cat is now named "Mittens"`
- **Example**: `@User, Applied 2x Catnip 1x (Total active: 3)`
- **Example**: `@User, Applied Epic Vanilla Coin Booster (Active for 30 minutes)`