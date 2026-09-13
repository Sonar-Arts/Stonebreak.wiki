# WIP: All contents on this page will be changed at some point. Also needs a good review to make it look nicer...

# Berserker
*Pure STR - The longer the fight, the more dangerous he becomes.*

A frontline brawler. Builds Rage by dealing and receiving hits. Rage has three thresholds that sharpen speed, damage, and hunger. Abilities hit harder at higher Rage, but each use spends one tier of it.

---

## Rage *(Passive)*
Gained by attacking and being hit. Accumulates through three thresholds. Decays rapidly out of combat.

| Threshold | Bonus |
|-----------|-------|
| T1 | Increased damage |
| T2 | Increased attack speed |
| T3 | Lifesteal on melee hits |

Abilities scale with the active threshold and consume one tier on activation.

---

## Rampage *(Active - costs 1 Rage tier)*
Charge forward, dealing damage to all enemies in your path.

- **T0**: Base charge, moderate damage, short range
- **T1**: Extended range
- **T2**: Leaves a burning trail behind the charge path
- **T3**: Full-width cleave; enemies hit are knocked back and staggered

---

## Skull Crusher *(Active - costs 1 Rage tier)*
A slow, telegraphed overhead slam. The windup is visible, so time it well.

- **T0**: High single-target damage
- **T1**: Emits a shockwave on impact
- **T2**: Shockwave stuns all enemies it reaches
- **T3**: Creates a crater AOE on impact; applies **Armor Break** to nearby enemies


# Ranger
**WIS + DEX - The Hunter**

Fights from mid-to-long range. Studies a target before committing to the kill, learns its resistances, exposes weak points, and closes the distance when the prey has nowhere to go.

---

## Passive - Quarry

The first hit on an enemy marks them as your **Quarry**. Attacks and trap triggers build **Study** stacks (max 3):

- **1 stack**: Reveals the target's armor type and elemental resistances
- **2 stacks**: Exposes a weak point; the next precision hit against it deals bonus damage
- **3 stacks (Marked Prey)**: Target visible through terrain at medium range; below 30% HP triggers a movement speed surge toward them

One Quarry target at a time. Study stacks decay slowly out of combat.

---

## Snare
*Place a ground trap at a target location.*

On trigger it **roots** the enemy and applies **2 Study stacks**. If the target already has stacks, the root is extended and they become **Exposed**, taking increased damage from all sources for a short time.

---

## Culling Shot
*A charged long-range shot. Effect scales with Study stacks on the target.*

- **0-1 stacks**: Strong base damage, applies a Bleed
- **2 stacks**: Strikes the exposed weak point for bonus damage
- **3 stacks**: Guaranteed critical hit, applies **Cripple**; if Marked Prey is below 30% HP, dashes forward after firing

# Arcanist

**Stats:** INT (Pure)
**Role:** Backliner Spellslinger

Wins through precision, not raw power. Sequences spells across different schools to build Resonance toward explosive single-cast payoffs. Fragile at close range, devastating from a distance.

---

## Passive - Resonance

Casting the same school repeatedly makes later casts of that school cheaper but weaker. Casting different schools builds **Resonance stacks** (max 4). At maximum Resonance the next spell is **Overloaded**: an empowered variant with enhanced effects unique to that spell. Casting it consumes all stacks.

---

## Ability Spells

### Leyline Breach
*Conjuration - Ability Spell*

Tears open a rift on the ground that pulses AoE arcane damage, leaves enemies Amplified (increased magical damage), and pulls enemies toward its center. Good for gathering enemies before pouring in more spells.

**Overloaded:** Zone radius expands. Vortex pull intensifies. Enemies caught on cast are rooted for 2 seconds. Pulse damage spikes.

---

### Null Spike
*Arcana - Ability Spell*

Fires a fast arcane bolt at one target. Deals damage and applies **Spellmarked**. The next arcane spell to hit the target detonates the mark for bonus damage. Damage rises with Resonance stacks at the moment of firing.

**Overloaded:** The bolt pierces enemies in a line, applying Spellmarked to each. Spellmarked duration doubles. Detonates in a radial burst on the final target.
