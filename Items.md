This page documents all the items in Stonebreak and their properties. Item data comes from the SBO files under `sbo/items/`. Item IDs live in the 1000 range to stay clear of block IDs. Each item's sprite is shown next to its name.

## Item Properties

Each item in Stonebreak has the following properties:

- ID: Unique numerical identifier
- Object ID: Namespaced identifier, e.g. `stonebreak:sword`
- Name: Display name
- Max Stack Size: How many can stack in one slot
- Weapon stats (optional): damage, damage type (slashing, piercing or blunt), one- or two-handed, and swing time. Items without weapon stats hit like a bare fist (1 blunt damage, 0.3 s swing).
- Tool stats (optional): tool kind, tier, mining speed and the block materials it works on. See [Mining Speed](#mining-speed).

## Items

### Weaponry

| Item | Object ID | ID | Max Stack | Damage | Type | Hands | Swing | Description |
|------|-----------|----|-----------|--------|------|-------|-------|-------------|
| ![sword](Images/Items/sword.png) Sword | `stonebreak:sword` | 1009 | 1 | 6 | Slashing | One | 0.5 s | Basic blade. |
| ![war axe](Images/Items/war_axe.png) War Axe | `stonebreak:war_axe` | 1019 | 1 | 4 | Slashing | Two | 0.8 s | Heavy axe. Crafted from 5 cobblestone and 2 sticks. |
| ![dagger](Images/Items/dagger.png) Dagger | `stonebreak:dagger` | 1014 | 1 | 3 | Piercing | One | 0.35 s | Small, fast blade. Crafted from 1 cobblestone and 1 stick. |
| ![patty smacker](Images/Items/patty_smacker.png) Patty Smacker | `stonebreak:patty_smacker` | 1006 | 1 | 5 | Blunt | Two | 0.9 s | A bat (weapon) used to smack enemies. Crafted from 2 planks and 1 stick. |
| ![staff](Images/Items/staff.png) Staff | `stonebreak:staff` | 1015 | 1 | 2 | Blunt | Two | 0.6 s | Magic staff for the Arcanist. Crafted from 3 sticks and 2 leaves. |
| ![bow](Images/Items/bow.png) Bow | `stonebreak:bow` | 1022 | 1 | — | — | — | — | Fires arrows. Has four draw states. |
| ![arrow](Images/Items/arrow.png) Arrow | `stonebreak:arrow` | 1023 | 64 | — | — | — | — | Ammunition for the bow. Crafted 10 at a time from cobblestone, a stick and a feather. |

### Tools

| Item | Object ID | ID | Max Stack | Description |
|------|-----------|----|-----------|-------------|
| ![wooden pickaxe](Images/Items/wooden_pickaxe.png) Wooden Pickaxe | `stonebreak:wooden_pickaxe` | 1002 | 1 | Mines stone, ores, crystal and ice. Wooden tier: 2× faster than hand. Part of the starting kit. |
| ![wooden axe](Images/Items/wooden_axe.png) Wooden Axe | `stonebreak:wooden_axe` | 1003 | 1 | Chops wood. Wooden tier: 2× faster than hand. Deals 4 slashing damage. |
| ![wooden shovel](Images/Items/wooden_shovel.png) Wooden Shovel | `stonebreak:wooden_shovel` | 1011 | 1 | Digs dirt, sand, gravel, clay and snow. Wooden tier: 2× faster than hand. |
| ![stone pickaxe](Images/Items/stone_pickaxe.png) Stone Pickaxe | `stonebreak:stone_pickaxe` | 1029 | 1 | Mines stone, ores, crystal and ice. Stone tier: 5× faster than hand. Deals 2 piercing damage. |
| ![stone axe](Images/Items/stone_axe.png) Stone Axe | `stonebreak:stone_axe` | 1030 | 1 | Chops wood. Stone tier: 5× faster than hand. Deals 5 slashing damage. |
| ![stone shovel](Images/Items/stone_shovel.png) Stone Shovel | `stonebreak:stone_shovel` | 1008 | 1 | Digs dirt, sand, gravel, clay and snow. Stone tier: 5× faster than hand. |
| ![shears](Images/Items/shears.png) Shears | `stonebreak:shears` | 1034 | 1 | Right-click a sheep to shear it. Crafted from 2 Iron Chunks, 2 sticks and 1 plank. |
| ![wooden bucket](Images/Items/wooden_bucket.png) Wooden Bucket | `stonebreak:wooden_bucket` | 1010 | 64 | Carries water. Two states: empty and water-filled. |
| ![fishing rod](Images/Items/fishing_rod.png) Fishing Rod | `stonebreak:fishing_rod` | 1018 | 1 | Catches fish. Two states: cast and reeled in. |
| ![torch](Images/Items/torch.png) Torch | `stonebreak:torch` | 1028 | 64 | Placeable light source. Places a torch block on the ground or a wall that emits a pulsing point light. Crafted 4 at a time from a Coal Chunk and a stick. |
| ![dinghy](Images/Items/dinghy.png) Dinghy | `stonebreak:dinghy` | 1037 | 1 | A two-seat rowing boat. Right-click to place it. Only the rower's seat by the oars can row; the stern seat carries a second player or a mob. Crafted from 5 planks, 2 Wooden Shovels (the oars) and 1 Iron Chunk. |

### Materials

| Item | Object ID | ID | Max Stack | Description |
|------|-----------|----|-----------|-------------|
| ![stick](Images/Items/stick.png) Stick | `stonebreak:stick` | 1001 | 64 | Crafting component. Crafted 4 at a time from 2 planks. |
| ![coal chunk](Images/Items/coal_chunk.png) Coal Chunk | `stonebreak:coal_chunk` | 1021 | 64 | Dropped by Coal Ore. Furnace fuel (burns for 800 ticks) and used to craft Torches. |
| ![iron chunk](Images/Items/iron_chunk.png) Iron Chunk | `stonebreak:iron_chunk` | 1035 | 64 | Unrefined iron. Smelted from Iron Ore in a furnace. Used to craft Shears and the Dinghy. |
| ![clay chunk](Images/Items/clay_chunk.png) Clay Chunk | `stonebreak:clay_chunk` | 1027 | 64 | Dropped by Clay blocks (3–4 per block). Smelts into Brick. |
| ![brick](Images/Items/brick.png) Brick | `stonebreak:brick` | 1026 | 32 | Smelted from Clay Chunks in a furnace. Building material. |
| ![leather](Images/Items/leather.png) Leather | `stonebreak:leather` | 1000 | 64 | Dropped by cows. Used for crafting. |
| ![feather](Images/Items/feather.png) Feather | `stonebreak:feather` | 1024 | 64 | Dropped by chickens and geese. Used to craft Arrows. |
| ![snowball](Images/Items/snowball.png) Snowball | `stonebreak:snowball` | 1007 | 16 | Packed snow. Breaking snow drops one per snow layer. |

### Food

| Item | Object ID | ID | Max Stack | Description |
|------|-----------|----|-----------|-------------|
| ![banana](Images/Items/banana.png) Banana | `stonebreak:banana` | 1017 | 64 | Restores 4 health (2 hearts). 5% chance to drop from oak, pine and elm leaves. |
| ![blueberry](Images/Items/blueberry.png) Blueberry | `stonebreak:blueberry` | 1031 | 64 | Restores 4 health (2 hearts). Picked from ripe blueberry bushes (1–3 per bush). Right-click grass with one to plant a new bush. |
| ![orange](Images/Items/orange.png) Orange | `stonebreak:orange` | 1036 | 64 | A fruit. It does not restore health yet, and nothing drops it yet. |
| ![bass](Images/Items/bass.png) Bass | `stonebreak:bass` | 1025 | 64 | A fish caught with the fishing rod. It does not restore health yet. |

## Mining Speed

Mining speed is decided by the tool you hold and the material of the block you break. Each tool's SBO lists the materials it works on:

- **Pickaxes** work on `stone` (stone, cobblestone, sandstone, limestone, brick, stone bricks, furnace, magma), `ore` (coal, iron, copper, tin, silver and gold ore), `crystal` and `ice`.
- **Axes** work on `wood` (logs, planks, stairs, workbench, door).
- **Shovels** work on `dirt` (dirt and grass), `sand` (sand, red sand), `gravel`, `clay` and `snow`.

**Tier** sets how much faster a matching tool breaks a block: wooden tools break matching materials **2×** faster than hand, stone tools **5×** faster. A tool on a block outside its list breaks at normal speed, and no tool makes a break instant. A block can require a minimum tool tier for the bonus to apply, but no block requires one yet.

## Notes

- Item categories come from each SBO's `gameProperties`. The category field currently labels most non-food items as tools, including some you would expect to be materials (Leather, Feather). Iron Chunk uses `ITEM`, which the game does not know, so it also falls back to tools.
- Stick, Wooden Pickaxe, and Wooden Axe are still drawn from flat PNG sprites and keep hardcoded IDs (1001/1002/1003). Their SBO files list different IDs (1013/1033/1032) that the game ignores, but the game does read their recipes and tool and weapon stats.
- The wooden bucket, fishing rod, and bow use item states. The bucket switches between empty and water-filled, the rod between cast and reeled in, and the bow between four draw levels.
- The Dinghy's inventory icon and held item are drawn from the boat's 3D model rather than its flat sprite.
