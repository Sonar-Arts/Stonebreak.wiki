# Water

Water is a fluid block that spreads across the world. It generates as ocean below sea level. There are no natural rivers or waterfalls yet. Water only appears where the world spawns it below sea level, or where the player places it.

Water is semi-transparent blue. A shader animates its surface with waves. This animation can be turned off in the settings.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/bed431d7-aa86-446a-9f15-a394fbbe8828" />

_Water, in its most natural state_

## Water Mechanics

### Levels

Water uses levels from 0 to 7. Level 0 is a source block, the strongest. Each block a flow travels weakens it by one level. Flow stops at level 7. Water also has a falling state for water dropping straight down a column.

### Flow

- Water always flows downward first. It falls to the lowest open spot before spreading sideways.
- Spreading water loses one level per block of distance. Flow stops at level 7.
- Flowing water searches up to 4 blocks away for a lower spot and flows toward it.
- Water that lands after a fall spreads at full strength.
- Two or more sources next to each other over solid ground can produce a new source between them. Two sources placed side by side can become an infinite source.
- The simulation updates water on a 5-tick delay between flow steps.

### Flow Examples

<img width="938" height="667" alt="Screenshot 2025-10-01 094637" src="https://github.com/user-attachments/assets/da8862d0-c89b-474e-b21b-48a0a61e2d74" />

_The max flow from a single water source._

<img width="938" height="667" alt="image" src="https://github.com/user-attachments/assets/6783a04a-cd75-4914-90d4-3d58a6e12b54" />

_Water flowing down multiple steps._

### Block Interaction

Flowing water fills air and replaces fragile blocks. Flowers (rose, dandelion, wildgrass) break and drop when water floods them.

## Player Interaction

### Placement

- The player starts with 5 water blocks in the inventory.
- An empty wooden bucket collects a water source with a right click. A full bucket places a new source.
- Placing water on a flowing cell turns it into a source.

### Building Underwater

Placing a block underwater replaces the water in that cell. Building underwater works the same as on the surface. You cannot place a block against the side of a water block; you can only place it directly into the water.

### Swimming

- Swimming is slower than running. Swim speed is 13 blocks per second. Run speed on land is 20.
- Hold the jump key to swim up. Tapping jump gives a small boost. Crouch or Ctrl dives down.
- A blue overlay fades in when the camera is underwater. Underwater sounds are quieter.
- Building, breaking, and interacting all still work while swimming.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/7af297b9-412f-4591-847c-f610ace4548b" />

_The water overlay._

## Settings

The Water Animation option turns the wave shader on or off. It is on by default. When off, the surface stays flat and static instead of animating.

## Planned Features

- Breath system
- Ambient effects and sounds
