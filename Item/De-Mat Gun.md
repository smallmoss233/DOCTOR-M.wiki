# De-Mat Gun

The **De-Mat Gun** is a single-shot, high-consequence energy weapon derived from Time Lord technology. It does not deal damage in the traditional sense—it **unmakes** its target, erasing them from existence with a beam of golden light.

&gt; ⚠️ **Warning:** This weapon is brutally unforgiving. Against players, it performs a **total character wipe**. Against bosses, it is lethal. Treat it as a weapon of last resort.

---

## Table of Contents

- [Obtaining](#obtaining)
- [Weapon Stats](#weapon-stats)
- [Firing Mechanics](#firing-mechanics)
- [Erasure Effects by Target](#erasure-effects-by-target)
- [The Key to Time Protection](#the-key-to-time-protection)
- [Visuals & Audio](#visuals--audio)
- [Player Erasure Details](#player-erasure-details)
- [Compatibility](#compatibility)
- [Trivia](#trivia)

---

## Obtaining

*(Add your crafting recipe, creative tab placement, or loot source here.)*

---

## Weapon Stats

| Stat | Value |
|------|-------|
| **Max Ammo** | 128 |
| **Cooldown** | 60 ticks (3 seconds) |
| **ADS Deviation** | 0.15 |
| **Hip-Fire Deviation** | 1.2 |
| **Effective Range** | Raycast-based (configurable by caller) |

The De-Mat Gun inherits from AIT's `BaseGunItem` but overrides firing behavior to trigger its unique erasure logic instead of standard projectile damage.

---

## Firing Mechanics

When fired, the gun performs an **instant raycast** from the shooter's eyes:

1. A golden particle beam traces the line of fire.
2. A fire sound plays regardless of hit or miss.
3. If the ray intersects a valid living entity, erasure begins.
4. If nothing is hit, a faint amethyst "whiff" sound plays.

The ray ignores:
- The shooter themselves
- Spectator entities
- Already-dead entities

---

## Erasure Effects by Target

| Target Type | Result |
|-------------|--------|
| **Item Entity (drops)** | Instant discard. **Unless** it is a **Key to Time**—those are protected. |
| **Player** | **Total erasure.** See [Player Erasure Details](#player-erasure-details) below. |
| **Ender Dragon** | Forced `kill()` (triggers death sequence and portal). |
| **Any other entity** | Instant `discard()`. No drops, no death animation, no trace. |

---

## The Key to Time Protection

If a **player** possesses any **Key to Time** (`KeytoTime`) item in their **main inventory or Ender Chest**, they receive partial protection:

- Their **inventory and Ender Chest are NOT wiped.**
- They are **killed**, but **not discarded** from the world.
- Without the Key, they suffer the full erasure (inventory wiped + entity discarded).

This makes the Key to Time a literal lifeline against the De-Mat Gun.

---

## Visuals & Audio

### Firing
- **Sound:** `DE_MAT_GUN_FIRE`
- **Particles:** Dense stream of golden `DustParticleEffect` (RGB 255, 215, 0) traveling along the beam path with slight jitter

### Hit / Erasure
- **Sound:** `DE_MAT_GUN_ERASE`
- **Particles:**
    - 80 golden dust particles exploding outward
    - 30 Totem of Undying particles
    - 1 Flash particle

### Miss
- **Sound:** `BLOCK_AMETHYST_BLOCK_HIT` (quiet, high-pitched)

---

## Player Erasure Details

When a player is hit, the following happens in strict order:

| Step | Action |
|------|--------|
| 1 | **Timelord Regen Check:** If the Timelord Regeneration mod is loaded and the player is a Timelord, their remaining regenerations are set to **0**. |
| 2 | **Clear Status Effects:** All active potion effects removed. |
| 3 | **Strip Experience:** Levels and progress zeroed out. |
| 4 | **Inventory Wipe:** Main inventory and Ender Chest cleared *(unless protected by Key to Time)*. |
| 5 | **Advancements Wiped:** All progress entries cleared via reflection. |
| 6 | **Recipes Wiped:** Known recipes and displayed recipes cleared. Unlock packet resent. |
| 7 | **Statistics Wiped:** All stat tracking zeroed. Stat sync packet resent. |
| 8 | **Force Save:** Player data immediately flushed to disk. |
| 9 | **Dismount & Clear Passengers:** Vehicle discarded, all passengers removed. |
| 10 | **Kill:** `player.kill()` called. If not Key-protected, `player.discard()` follows. |

&gt; **Result:** The player is effectively reset to a **brand-new character state** while still logged in. It is as if they never existed.

---

## Compatibility

| Mod | Interaction |
|-----|-------------|
| **AIT (Adventures in Time)** | Required base. Gun extends `BaseGunItem`. |
| **Timelord Regeneration** | If present, regenerations are zeroed before the player is killed. |

---

## Trivia

- The De-Mat Gun is a reference to the classic *Doctor Who* weapon of the same name—capable of erasing a target from time itself.
- It is one of the few items in the mod that can bypass death protections and directly `discard()` a player entity.
- The golden beam color (`#FFD700`) was chosen to evoke a "reverse regeneration" or anti-time aesthetic.
- Despite its power, it respects the **Key to Time** as a narrative safeguard.

---

&gt; 📌 **Last Updated:** Based on `DeMatGunItem.java` and `DeMatGunEntityEraser.java`.