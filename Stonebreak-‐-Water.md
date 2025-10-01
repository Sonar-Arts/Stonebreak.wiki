# Water

Water is a unique block in Stonebreak that has fluid mechanics that allow it to spread across various surfaces in the game world. It is a naturally occurring block that currently generates whenever the world generator detects an exposed surface below y63 during chunk creation. As of right now, water does not naturally spread as there is no river, waterfall, or any natural water body generation in the game besides the generation described before. 

Water has the appearance of an opaque blue texture that is partially animated. A shader is also applied to this block to simulate water waves, which can be disabled in the quality section of the settings menu.

<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/238fc3c9-87a5-4058-847a-890f1ce92d90" />

_Water, in its most natural state_

## Water Mechanics

### Level-Based Depth System
- Water exists as discrete levels: **0-7**
- Each tile stores its water level value
- Level 0 = full source block (strongest)
- Level 7 = thinnest flow
- Level 8 = empty (no water)

#### Flow Priorities


Water follows a two-stage priority system that mimics natural water behavior. The primary priority is always **downward flow**, where water immediately seeks the lowest available position. This creates waterfalls and vertical streams before any horizontal movement occurs. Only after the downward path is blocked or fully saturated will water begin its secondary behavior of **lateral spreading**.

During lateral flow, water equalizes across horizontal tiles by gradually weakening as it moves away from the source. Each tile away from the source increases the level value by 1, representing diminishing flow strength. This natural gradient prevents infinite spreading. Flow automatically stops when it reaches level 7, the minimum sustainable flow strength. When water encounters a downward path during horizontal spreading, it resets to source level (0) and resumes its downward priority. Multiple sources flowing together will merge at their strongest (lowest) level value.


### Flow Examples
<img width="938" height="667" alt="Screenshot 2025-10-01 094637" src="https://github.com/user-attachments/assets/da8862d0-c89b-474e-b21b-48a0a61e2d74" />

_As shown, the max water flow from a single water source._

<img width="938" height="667" alt="image" src="https://github.com/user-attachments/assets/6783a04a-cd75-4914-90d4-3d58a6e12b54" />

_As shown, water flowing down multiple steps. Causing utter chaos as it flows_

### Player Interaction

**Placement**

Currently, the player spawns with 5 water blocks that can be placed. Water cannot be collected, but buckets are going to be implemented as of Issue #16
- It is advised to plan placement carefully at this time.
- Water can also break non-solid blocks such as flowers. So keep this in mind when placing.

**Building Underwater**

Building underwater is as simple as placing a block adjacent to a solid block underwater. This block will destroy whatever flow or source is in its way. Functionally, building in water is similar to how building works on the surface with air blocks. 
- You cannot place blocks against the faces of water. You can only replace water. This means you cannot place blocks in the middle of a pond without a solid surface being present first.

**Swimming**

Swimming in water behaves differently from normal movement. Horizontal movement speed is reduced to 11.5 blocks per second (compared to 13.5 on land), making underwater navigation about 15% slower. The jump key functions as a swim-up control—tapping it provides a small boost, while holding it continuously applies buoyancy force, allowing you to ascend steadily through the water. A subtle blue-green overlay fades in when your camera enters water, providing clear visual feedback of submersion. All other controls remain fully functional underwater, meaning you can freely build, break blocks, and interact with the world while swimming.

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/90b81e1f-f676-4ff2-a1ae-729e9b9ee2dc" />

_The water overlay as shown._

### Simulation Behavior

**Multiple Sources**

Water sources operate independently, each maintaining their level 0 strength regardless of nearby sources. When flows from different sources meet, they merge by selecting the strongest (lowest) level value from their neighbors. An interesting emergent behavior occurs when two or more source blocks are placed adjacent to each other—they can spontaneously generate a new source block between them, effectively creating infinite water if configured properly.

<img width="900" height="600" alt="Screenshot 2025-10-01 092152" src="https://github.com/user-attachments/assets/a59d2477-f7d9-4a5a-9602-d5dee6841934" />

_Bankrupt your local water utility company with one simple trick_

**Flow Updates**

The water simulation updates propagate gradually through the world with a 10-tick delay between updates, creating realistic flowing animations. Each water block recalculates its level by examining neighboring water blocks and adopting the minimum neighbor level plus one. This ensures water naturally weakens as it spreads. Water cannot flow beyond level 7.

### Quality Settings

The water rendering system includes a performance optimization option to disable wave animations. When disabled, the wave shape is flattened to reduce GPU load while still maintaining visual depth variations where water flows into lower areas.



### Planned Features
- **Buckets** (Issue #16): Collect, transport, and pour water
- **Breath System**
- **Ambient Effects and Sounds**

