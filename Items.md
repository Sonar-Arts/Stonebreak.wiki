This page documents all the items in Stonebreak and their properties. Item data comes from the SBO files under `sbo/items/`. Item IDs live in the 1000 range to stay clear of block IDs.

## Item Properties

Each item in Stonebreak has the following properties:

- ID: Unique numerical identifier
- Object ID: Namespaced identifier, e.g. `stonebreak:sword`
- Name: Display name
- Max Stack Size: How many can stack in one slot
- Damage: Base melee damage dealt when used to attack

## Items

### Weaponry

| Item | Object ID | ID | Max Stack | Description |
|------|-----------|----|-----------|-------------|
| Sword | `stonebreak:sword` | 1009 | 1 | Basic blade. Deals 6 damage. |
| War Axe | `stonebreak:war_axe` | 1019 | 1 | Heavy axe. Deals 4 damage. |
| Dagger | `stonebreak:dagger` | 1014 | 1 | Small blade. Deals 1 damage. |
| Patty Smacker | `stonebreak:patty_smacker` | 1006 | 1 | A cooked patty used to smack enemies. |
| Staff | `stonebreak:staff` | 1015 | 1 | Magic staff for the Arcanist. |
| Bow | `stonebreak:bow` | 1022 | 1 | Fires arrows. Has four draw states. |
| Arrow | `stonebreak:arrow` | 1023 | 64 | Ammunition for the bow. |

### Tools

| Item | Object ID | ID | Max Stack | Description |
|------|-----------|----|-----------|-------------|
| Wooden Pickaxe | `stonebreak:wooden_pickaxe` | 1002 | 1 | Mines stone and ores. PNG-backed, no SBO yet. |
| Wooden Axe | `stonebreak:wooden_axe` | 1003 | 1 | Chops wood. Deals 4 damage. PNG-backed, no SBO yet. |
| Wooden Shovel | `stonebreak:wooden_shovel` | 1011 | 1 | Digs dirt and sand. |
| Stone Shovel | `stonebreak:stone_shovel` | 1008 | 1 | Digs faster than the wooden shovel. |
| Wooden Bucket | `stonebreak:wooden_bucket` | 1010 | 64 | Carries water. Two states: empty and water-filled. |
| Fishing Rod | `stonebreak:fishing_rod` | 1018 | 1 | Catches fish. Two states: cast and reeled in. |

### Materials

| Item | Object ID | ID | Max Stack | Description |
|------|-----------|----|-----------|-------------|
| Stick | `stonebreak:stick` | 1001 | 64 | Crafting component. PNG-backed, no SBO yet. |
| Coal Chunk | `stonebreak:coal_chunk` | 1021 | 64 | Loose coal, used for fuel or crafting. |
| Leather | `stonebreak:leather` | 1000 | 64 | Dropped by cows. Used for crafting. |
| Feather | `stonebreak:feather` | 1024 | 64 | Dropped by chickens and geese. Used for crafting. |
| Snowball | `stonebreak:snowball` | 1007 | 16 | Packed snow that can be thrown. |

### Food

| Item | Object ID | ID | Max Stack | Description |
|------|-----------|----|-----------|-------------|
| Banana | `stonebreak:banana` | 1017 | 64 | Restores 4 health. |
| Bass | `stonebreak:bass` | 1025 | 64 | A fish caught with the fishing rod. |

## Notes

- Item categories come from each SBO's `gameProperties`. The category field currently labels most non-food items as tools, including some you would expect to be materials (Leather, Feather) and the Snowball.
- Stick, Wooden Pickaxe, and Wooden Axe are still PNG-backed and keep hardcoded IDs. Their SBO files exist but are not loaded.
- The wooden bucket, fishing rod, and bow use item states. The bucket switches between empty and water-filled, the rod between cast and reeled in, and the bow between four draw levels.
