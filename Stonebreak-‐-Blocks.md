# Blocks

This page documents all the blocks available in Stonebreak, their properties, and behaviors.

## Block Properties

Each block in Stonebreak has the following properties:

- **ID**: Unique numerical identifier
- **Name**: Display name
- **Solid**: Whether the block has collision
- **Breakable**: Whether the block can be broken
- **Hardness**: Time in seconds to break with bare hands
- **Transparency**: Whether blocks behind it are visible
- **Max Stack Size**: Maximum number of blocks in one inventory slot (typically 64)
- **Visual Height**: Height of the block visually (0.0 to 1.0, most blocks are 1.0)
- **Collision Height**: Height used for collision detection

## Block Types

### Natural Terrain

| Block | ID | Solid | Breakable | Hardness | Description |
|-------|----|----|----|----|-------------|
| Air | 0 | ❌ | ❌ | 0.0 | Empty Space |
| Grass | 1 | ✅ | ✅ | 1.0 | Grass block that spawns in temperate biomes |
| Dirt | 2 | ✅ | ✅ | 2.0 | Spawns underneath grass and sometimes underground in patches |
| Stone | 3 | ✅ | ✅ | 4.0 | Stone material that typically generates starting at the underground layer |
| Bedrock | 4 | ✅ | ❌ | ∞ | Unbreakable stone block at the bottom of the world |
| Sand | 7 | ✅ | ✅ | 1.5 | Base block for deserts |
| Red Sand | 11 | ✅ | ✅ | 1.5 | Base block for red deserts |
| Water | 8 | ❌ | ❌ | 0.0 | Water block that acts as a source of flowing water |
| Snowy Dirt | 18 | ✅ | ✅ | 1.0 | Base block for colder biomes |
| Ice | 21 | ✅ | ✅ | 2.0 | Frozen water that generates on the surface of the snow biome |
| Snow | 22 | ✅ | ✅ | 0.1 | Layered snow block that can stack up to 8 layers |

### Stone Variants

| Block | ID | Solid | Breakable | Hardness | Description |
|-------|----|----|----|----|-------------|
| Sandstone | 14 | ✅ | ✅ | 5.0 | Found under Sand in Desert biomes |
| Red Sandstone | 15 | ✅ | ✅ | 5.0 | Found under Red Sand in Red Sand Desert biomes |
| Magma | 12 | ✅ | ✅ | 10.0 | Found deep underground in Red Sand Desert biomes |

### Ores

| Block | ID | Solid | Breakable | Hardness | Description |
|-------|----|----|----|----|-------------|
| Coal Ore | 9 | ✅ | ✅ | 6.0 | Common ore found throughout the underground |
| Iron Ore | 10 | ✅ | ✅ | 8.0 | Metallic ore found in the underground|
| Crystal | 13 | ✅ | ✅ | 12.0 | A rare material found underneath Red Sand Desert biomes |

### Wood & Trees

| Block | ID | Solid | Breakable | Hardness | Description |
|-------|----|----|----|----|-------------|
| Wood | 5 | ✅ | ✅ | 3.0 | Tree trunk block from common trees |
| Leaves | 6 | ✅ | ✅ | 0.5 | Foliage block from common trees |
| Pine | 20 | ✅ | ✅ | 3.0 | Tree trunk block from pine trees |
| Snowy Leaves | 19 | ✅ | ✅ | 0.5 | Foliage block from pine trees |
| Elm Wood Log | 26 | ✅ | ✅ | 3.0 | Tree trunk block from elm trees |
| Elm Leaves | 28 | ✅ | ✅ | 0.5 | Foliage block from elm trees |

### Crafted Blocks

| Block | ID | Solid | Breakable | Hardness | Description |
|-------|----|----|----|----|-------------|
| Wood Planks | 24 | ✅ | ✅ | 2.0 | Crafted from Wood logs |
| Pine Wood Planks | 25 | ✅ | ✅ | 2.0 | Crafted from Pine logs |
| Elm Wood Planks | 27 | ✅ | ✅ | 2.0 | Crafted from Elm Wood logs |
| Workbench | 23 | ✅ | ✅ | 3.0 | Crafting station for 3x3 recipes |

### Plants & Decorative

| Block | ID | Solid | Breakable | Hardness | Description |
|-------|----|----|----|----|-------------|
| Rose | 16 | ❌ | ✅ | 0.1 | Decorative flower found in Plains biome |
| Dandelion | 17 | ❌ | ✅ | 0.1 | Decorative flower found in Plains biome |

## Block Behavior

### Transparent Blocks

The following blocks are transparent, allowing blocks behind them to be visible:
- Air
- Water
- Snow (base slices are transparent, full blocks are not)
- Rose
- Dandelion

