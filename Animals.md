# Animals

Stonebreak has four animals: the Cow, Sheep, Chicken, and Goose. All are passive and none attack the player. There are no hostile mobs yet.

## Spawning

Animals spawn continuously around the player. They appear at least 24 blocks away, spread across the visible area up to a cap of about 35 animals, and despawn when they drift out of view. They spawn in groups of 2 to 4 at any time of day.

## Animal Stats

| Animal | Health | Speed | Drops |
|--------|--------|-------|-------|
| Cow | 10 | 1.2 | Leather (40%) |
| Sheep | 8 | 1.3 | None |
| Chicken | 4 | 1.5 | Feather (60%), 1-2 |
| Goose | 6 | 1.45 | Feather (55%), 1-3 |

*Speeds are in blocks per second.*

## Behavior

- **Cow**: Grazes, wanders, and bolts when hurt.
- **Sheep**: Same as the cow, but more restless.
- **Chicken**: Freezes when startled instead of fleeing. Flaps its wings.
- **Goose**: Flies in flocks and migrates long distances. Floats on water.

## Water

All animals can swim. Geese are at home in water and route through it while flying; the others swim more slowly when submerged.

## Interactions

Right-clicking an animal does nothing yet. Milking, shearing, feeding, and taming are not implemented. Cows carry a milk state in their data, but there is no way to use it yet.
