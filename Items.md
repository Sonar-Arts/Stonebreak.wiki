This page documents all the items in Stonebreak and their properties. Item data comes from the SBO files under `sbo/items/`. Item IDs live in the 1000 range to stay clear of block IDs. Each item's sprite is shown next to its name.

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
| ![sword](Images/Items/sword.png) Sword | `stonebreak:sword` | 1009 | 1 | Basic blade. Deals 6 damage. |
| ![war axe](Images/Items/war_axe.png) War Axe | `stonebreak:war_axe` | 1019 | 1 | Heavy axe. Deals 4 damage. |
| ![dagger](Images/Items/dagger.png) Dagger | `stonebreak:dagger` | 1014 | 1 | Small blade. Deals 1 damage. |
| ![patty smacker](Images/Items/patty_smacker.png) Patty Smacker | `stonebreak:patty_smacker` | 1006 | 1 | A bat (weapon) used to smack enemies. |
| ![staff](Images/Items/staff.png) Staff | `stonebreak:staff` | 1015 | 1 | Magic staff for the Arcanist. |
| ![bow](Images/Items/bow.png) Bow | `stonebreak:bow` | 1022 | 1 | Fires arrows. Has four draw states. |
| ![arrow](Images/Items/arrow.png) Arrow | `stonebreak:arrow` | 1023 | 64 | Ammunition for the bow. |

### Tools

| Item | Object ID | ID | Max Stack | Description |
|------|-----------|----|-----------|-------------|
| ![wooden pickaxe](Images/Items/wooden_pickaxe.png) Wooden Pickaxe | `stonebreak:wooden_pickaxe` | 1002 | 1 | Mines stone and ores. Wooden tier: mines matching materials 2× faster than hand. PNG-backed, no SBO yet. |
| ![wooden axe](Images/Items/wooden_axe.png) Wooden Axe | `stonebreak:wooden_axe` | 1003 | 1 | Chops wood. Wooden tier: chops matching materials 2× faster than hand. Deals 4 damage. PNG-backed, no SBO yet. |
| ![wooden shovel](Images/Items/wooden_shovel.png) Wooden Shovel | `stonebreak:wooden_shovel` | 1011 | 1 | Digs dirt and sand. |
| ![stone shovel](Images/Items/stone_shovel.png) Stone Shovel | `stonebreak:stone_shovel` | 1008 | 1 | Digs faster than the wooden shovel. |
| ![wooden bucket](Images/Items/wooden_bucket.png) Wooden Bucket | `stonebreak:wooden_bucket` | 1010 | 64 | Carries water. Two states: empty and water-filled. |
| ![fishing rod](Images/Items/fishing_rod.png) Fishing Rod | `stonebreak:fishing_rod` | 1018 | 1 | Catches fish. Two states: cast and reeled in. |
| ![stone pickaxe](Images/Items/stone_pickaxe.png) Stone Pickaxe | `stonebreak:stone_pickaxe` | 1029 | 1 | Mines stone and ores. Stone tier: mines matching materials 5× faster than hand. Deals 2 damage. SBO-backed. |
| ![stone axe](Images/Items/stone_axe.png) Stone Axe | `stonebreak:stone_axe` | 1030 | 1 | Chops wood. Stone tier: chops matching materials 5× faster than hand. Deals 5 damage. SBO-backed. |
| ![torch](Images/Items/torch.png) Torch | `stonebreak:torch` | 1028 | 64 | Placeable light source. Places a torch block on the ground or a wall that emits a pulsing point light. |

### Materials

| Item | Object ID | ID | Max Stack | Description |
|------|-----------|----|-----------|-------------|
| ![stick](Images/Items/stick.png) Stick | `stonebreak:stick` | 1001 | 64 | Crafting component. PNG-backed, no SBO yet. |
| ![coal chunk](Images/Items/coal_chunk.png) Coal Chunk | `stonebreak:coal_chunk` | 1021 | 64 | Loose coal, used for fuel or crafting. |
| ![leather](Images/Items/leather.png) Leather | `stonebreak:leather` | 1000 | 64 | Dropped by cows. Used for crafting. |
| ![feather](Images/Items/feather.png) Feather | `stonebreak:feather` | 1024 | 64 | Dropped by chickens and geese. Used for crafting. |
| ![snowball](Images/Items/snowball.png) Snowball | `stonebreak:snowball` | 1007 | 16 | Packed snow that can be thrown. |
| ![brick](Images/Items/brick.png) Brick | `stonebreak:brick` | 1026 | 32 | Smelted from Clay Chunks in a furnace. Building material. |
| ![clay chunk](Images/Items/clay_chunk.png) Clay Chunk | `stonebreak:clay_chunk` | 1027 | 64 | Dropped by Clay blocks (3–4 per block). Smelts into Brick. |

### Food

| Item | Object ID | ID | Max Stack | Description |
|------|-----------|----|-----------|-------------|
| ![banana](Images/Items/banana.png) Banana | `stonebreak:banana` | 1017 | 64 | Restores 4 health. |
| ![bass](Images/Items/bass.png) Bass | `stonebreak:bass` | 1025 | 64 | A fish caught with the fishing rod. |

## Mining Speed

Mining speed is decided by the tool you hold breaking a matching material:

- **Kind** — pickaxes match stone-family blocks (stone, cobblestone, sandstone, ores, brick, stone bricks, furnace, crystal, magma, ice); axes match wood-family blocks (logs, planks, stairs, workbench, door).
- **Tier** — wooden tools break matching materials **2×** faster than hand; stone tools break them **5×** faster. A non-matching tool breaks at full hardness.

## Notes

- Item categories come from each SBO's `gameProperties`. The category field currently labels most non-food items as tools, including some you would expect to be materials (Leather, Feather) and the Snowball.
- Stick, Wooden Pickaxe, and Wooden Axe are still PNG-backed and keep hardcoded IDs (1001/1002/1003). Their SBO files exist but are not loaded. The newer Stone Pickaxe and Stone Axe are fully SBO-backed with their own icons.
- The wooden bucket, fishing rod, and bow use item states. The bucket switches between empty and water-filled, the rod between cast and reeled in, and the bow between four draw levels.
