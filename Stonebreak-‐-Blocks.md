This page documents all the blocks available in Stonebreak, their properties, and behaviors. 
## Block Properties

Each block in Stonebreak has the following properties:

- ID: Unique numerical identifier
- Name: Display name
- Solid: Whether the block has collision
- Breakable: Whether the block can be broken
- Hardness: Time in seconds to break with bare hands
- Transparent: Whether faces behind it render through the block
- Max Stack Size: Usually 64 for blocks
- Visual/Collision Height: Some blocks (e.g., Snow) have partial height and stackable layers

## Block Types

### Natural Terrain

| Block | ID | Solid | Breakable | Hardness | Transparent | Description |
|-------|----|-------|-----------|----------|-------------|-------------|
| Air | 0 | No | No | 0.0 | Yes | Empty space |
| Grass | 1 | Yes | Yes | 1.0 | No | Grass block in temperate biomes |
| Dirt | 2 | Yes | Yes | 2.0 | No | Under grass and in patches |
| Stone | 3 | Yes | Yes | 4.0 | No | Common underground rock |
| Bedrock | 4 | Yes | No | Unbreakable | No | Bottom layer, unbreakable |
| Sand | 7 | Yes | Yes | 1.5 | No | Desert surface block |
| Red Sand | 11 | Yes | Yes | 1.5 | No | Red desert surface block |
| Water | 8 | No | No | 0.0 | Yes | Water source block |
| Snowy Dirt | 18 | Yes | Yes | 1.0 | No | Dirt with snow top in cold biomes |
| Ice | 21 | Yes | Yes | 2.0 | Yes | Transparent ice in snowy biomes |
| Snow | 22 | No | Yes | 0.1 | Yes | Layered snow (stackable up to 8) |
| Gravel | 30 | Yes | Yes | 1.5 | No | Loose stone aggregate |
| Clay | 31 | Yes | Yes | 2.0 | No | Soft sediment found near water |
| Sponge | 35 | Yes | Yes | 1.0 | No | Absorbent porous block |

### Stone Variants

| Block | ID | Solid | Breakable | Hardness | Transparent | Description |
|-------|----|-------|-----------|----------|-------------|-------------|
| Sandstone | 14 | Yes | Yes | 5.0 | No | Below sand in deserts |
| Red Sandstone | 15 | Yes | Yes | 5.0 | No | Below red sand in red deserts |
| Cobblestone | 29 | Yes | Yes | 4.0 | No | Rough cut stone |
| Sand Cobblestone | 33 | Yes | Yes | 4.0 | No | Rough cut sandstone |
| Red Sand Cobblestone | 32 | Yes | Yes | 4.0 | No | Rough cut red sandstone |
| Magma | 12 | Yes | Yes | 10.0 | No | Hot igneous rock deep underground |

### Ores

| Block | ID | Solid | Breakable | Hardness | Transparent | Description |
|-------|----|-------|-----------|----------|-------------|-------------|
| Coal Ore | 9 | Yes | Yes | 6.0 | No | Common combustible ore |
| Iron Ore | 10 | Yes | Yes | 8.0 | No | Metallic ore |
| Crystal | 13 | Yes | Yes | 12.0 | No | Rare crystalline material |

### Wood & Trees

| Block | ID | Solid | Breakable | Hardness | Transparent | Description |
|-------|----|-------|-----------|----------|-------------|-------------|
| Wood | 5 | Yes | Yes | 3.0 | No | Common tree trunk |
| Leaves | 6 | Yes | Yes | 0.5 | Yes | Common tree foliage |
| Pine | 20 | Yes | Yes | 3.0 | No | Pine tree trunk |
| Snowy Leaves | 19 | Yes | Yes | 0.5 | Yes | Pine foliage with snow |
| Elm Wood Log | 26 | Yes | Yes | 3.0 | No | Elm tree trunk |
| Elm Leaves | 28 | Yes | Yes | 0.5 | Yes | Elm tree foliage |

### Crafted Blocks

| Block | ID | Solid | Breakable | Hardness | Transparent | Description |
|-------|----|-------|-----------|----------|-------------|-------------|
| Workbench | 23 | Yes | Yes | 3.0 | No | Crafting station for 3x3 recipes |
| Wood Planks | 24 | Yes | Yes | 3.0 | No | Crafted from Wood logs |
| Pine Wood Planks | 25 | Yes | Yes | 3.0 | No | Crafted from Pine logs |
| Elm Wood Planks | 27 | Yes | Yes | 3.0 | No | Crafted from Elm Wood logs |

### Plants & Decorative

| Block | ID | Solid | Breakable | Hardness | Transparent | Description |
|-------|----|-------|-----------|----------|-------------|-------------|
| Rose | 16 | No | Yes | 0.1 | Yes | Decorative flower in plains |
| Dandelion | 17 | No | Yes | 0.1 | Yes | Decorative flower in plains |
| Wildgrass | 34 | No | Yes | 0.1 | Yes | Decorative tall grass in plains |

## Block Behavior

### Transparent Blocks

These blocks render faces behind them (transparent):
- Air
- Water
- Leaves, Snowy Leaves, Elm Leaves (toggleable via the Leaf Transparency setting)
- Ice
- Snow (layered)
- Rose, Dandelion, Wildgrass

### Partial-Height & Stackable

- Snow supports layered placement (1–8 layers). Visual and collision height scale with layer count (0.125 per layer).

### Placeable & Stacking

- All `BlockType` items are placeable. Default max stack size is 64.

