This page documents all the blocks in Stonebreak and their properties. Block data comes from the SBO files under `sbo/blocks/`.

## Block Properties

Each block in Stonebreak has the following properties:

- ID: Unique numerical identifier
- Object ID: Namespaced identifier, e.g. `stonebreak:dirt`
- Name: Display name
- Solid: Whether the block has collision
- Breakable: Whether the block can be broken
- Hardness: Time in seconds to break with bare hands
- Transparent: Whether faces behind it render through the block
- Max Stack Size: Usually 64 for blocks
- Visual/Collision Height: Snow has partial height and stackable layers

## Block Types

### Natural Terrain

| Block | Object ID | ID | Solid | Breakable | Hardness | Transparent | Description |
|-------|-----------|----|-------|-----------|----------|-------------|-------------|
| Air | None | 0 | No | No | 0.0 | Yes | Empty space |
| Grass | `stonebreak:grass` | 1 | Yes | Yes | 1.0 | No | Grass block in temperate biomes |
| Dirt | `stonebreak:dirt` | 2 | Yes | Yes | 2.0 | No | Under grass and in patches |
| Stone | `stonebreak:stone` | 3 | Yes | Yes | 4.0 | No | Common underground rock |
| Bedrock | `stonebreak:bedrock` | 4 | Yes | No | Unbreakable | No | Bottom layer, unbreakable |
| Sand | `stonebreak:sand` | 7 | Yes | Yes | 1.5 | No | Desert surface block |
| Red Sand | `stonebreak:red_sand` | 11 | Yes | Yes | 1.5 | No | Red desert surface block |
| Water | `stonebreak:water` | 8 | No | No | 0.0 | Yes | Water source block |
| Snowy Dirt | `stonebreak:snowy_dirt` | 18 | Yes | Yes | 1.0 | No | Dirt with snow top in cold biomes |
| Ice | `stonebreak:ice` | 21 | Yes | Yes | 2.0 | Yes | Transparent ice in snowy biomes |
| Snow | `stonebreak:snow` | 22 | No | Yes | 0.1 | Yes | Layered snow (stackable up to 8) |
| Gravel | `stonebreak:gravel` | 30 | Yes | Yes | 1.5 | No | Loose stone aggregate |
| Clay | `stonebreak:clay` | 31 | Yes | Yes | 2.0 | No | Soft sediment found near water; drops 3–4 Clay Chunks when mined |
| Sponge Block | `stonebreak:sponge` | 35 | Yes | Yes | 1.0 | No | Absorbent porous block |

### Stone Variants

| Block | Object ID | ID | Solid | Breakable | Hardness | Transparent | Description |
|-------|-----------|----|-------|-----------|----------|-------------|-------------|
| Sand Stone | `stonebreak:sand_stone` | 14 | Yes | Yes | 5.0 | No | Below sand in deserts |
| Red Sand Stone | `stonebreak:red_sand_stone` | 15 | Yes | Yes | 5.0 | No | Below red sand in red deserts |
| Cobblestone | `stonebreak:cobblestone` | 29 | Yes | Yes | 4.0 | No | Rough cut stone |
| Sand Cobblestone | `stonebreak:sand_cobblestone` | 33 | Yes | Yes | 4.0 | No | Rough cut sandstone |
| Red Sand Cobblestone | `stonebreak:red_sand_cobblestone` | 32 | Yes | Yes | 4.0 | No | Rough cut red sandstone |
| Magma | `stonebreak:magma` | 12 | Yes | Yes | 10.0 | No | Hot igneous rock deep underground |
| Stone Bricks | `stonebreak:stone_bricks` | 42 | Yes | Yes | 1.0 | No | Chiseled stone building block; mined fastest with a pickaxe |

### Ores

| Block | Object ID | ID | Solid | Breakable | Hardness | Transparent | Description |
|-------|-----------|----|-------|-----------|----------|-------------|-------------|
| Coal Ore | `stonebreak:coal_ore` | 9 | Yes | Yes | 6.0 | No | Common combustible ore |
| Iron Ore | `stonebreak:iron_ore` | 10 | Yes | Yes | 8.0 | No | Metallic ore |
| Crystal | `stonebreak:crystal` | 13 | Yes | Yes | 12.0 | No | Crystalline material |

### Wood & Trees

| Block | Object ID | ID | Solid | Breakable | Hardness | Transparent | Description |
|-------|-----------|----|-------|-----------|----------|-------------|-------------|
| Wood Log | `stonebreak:wood` | 5 | Yes | Yes | 3.0 | No | Common tree trunk |
| Leaves | `stonebreak:leaves` | 6 | Yes | Yes | 0.5 | Yes | Common tree foliage |
| Pine Log | `stonebreak:pine_wood_log` | 20 | Yes | Yes | 3.0 | No | Pine tree trunk |
| Pine Leaves | `stonebreak:pine_leaves` | 19 | Yes | Yes | 0.5 | Yes | Pine foliage with snow |
| Elm Log | `stonebreak:elm_wood_log` | 26 | Yes | Yes | 3.0 | No | Elm tree trunk |
| Elm Leaves | `stonebreak:elm_leaves` | 28 | Yes | Yes | 0.5 | Yes | Elm tree foliage |

### Crafted Blocks

| Block | Object ID | ID | Solid | Breakable | Hardness | Transparent | Description |
|-------|-----------|----|-------|-----------|----------|-------------|-------------|
| Workbench | `stonebreak:workbench` | 23 | Yes | Yes | 3.0 | No | Crafting station for 3x3 recipes |
| Wood Planks | `stonebreak:wood_planks` | 24 | Yes | Yes | 3.0 | No | Crafted from Wood logs |
| Pine Planks | `stonebreak:pine_wood_planks` | 25 | Yes | Yes | 3.0 | No | Crafted from Pine logs |
| Elm Wood Planks | `stonebreak:elm_wood_planks` | 27 | Yes | Yes | 3.0 | No | Crafted from Elm logs |
| Furnace | `stonebreak:furnace` | 36 | Yes | Yes | 1.0 | No | Smelting and cooking station |
| Oak Door | `stonebreak:oak_door` | 37 | Yes | Yes | 1.0 | No | Animated door |
| Block of Bricks | `stonebreak:bricks_block` | 41 | Yes | Yes | 1.0 | No | Solid brick building block; mined fastest with a pickaxe |

### Stairs

Stairs face toward the player when placed. Their collision profile is stepped rather than a full block.

| Block | Object ID | ID | Solid | Breakable | Hardness | Transparent | Description |
|-------|-----------|----|-------|-----------|----------|-------------|-------------|
| Elm Stairs | `stonebreak:elm_stairs` | 38 | Yes | Yes | 1.0 | No | Elm wood stairs |
| Oak Stairs | `stonebreak:oak_stairs` | 39 | Yes | Yes | 1.0 | No | Oak wood stairs |
| Pine Stairs | `stonebreak:pine_stairs` | 40 | Yes | Yes | 1.0 | No | Pine wood stairs |

### Light Sources

| Block | Object ID | ID | Solid | Breakable | Hardness | Transparent | Description |
|-------|-----------|----|-------|-----------|----------|-------------|-------------|
| Torch | `stonebreak:torch_placed` | 43 | No | Yes | 1.0 | Yes | Placed by the torch item. No collision; sits on the ground or leans off a wall; emits a pulsing point light. Pops off when its support is removed and washes away in water. |

### Plants & Decorative

| Block | Object ID | ID | Solid | Breakable | Hardness | Transparent | Description |
|-------|-----------|----|-------|-----------|----------|-------------|-------------|
| Rose | `stonebreak:rose` | 16 | No | Yes | 0.1 | Yes | Decorative flower in plains |
| Dandelion | `stonebreak:dandelion` | 17 | No | Yes | 0.1 | Yes | Decorative flower in plains |
| Wildgrass | `stonebreak:wildgrass` | 34 | No | Yes | 0.1 | Yes | Decorative tall grass in plains |

## Block Behavior

### Transparent Blocks

These blocks render faces behind them:
- Air
- Water
- Leaves, Pine Leaves, Elm Leaves (toggleable in the settings)
- Ice
- Snow (layered)
- Rose, Dandelion, Wildgrass
- Oak Door
- Torch

### Partial-Height & Stackable

- Snow supports layered placement (1-8 layers). Height scales with layer count (0.125 per layer).

### Placeable & Stacking

- All blocks are placeable. Max stack size is 64.
