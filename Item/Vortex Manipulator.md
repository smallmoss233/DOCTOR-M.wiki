# Vortex Manipulator

The **Vortex Manipulator** is a handheld teleportation device that allows players to set custom destinations across dimensions—at a cost. It features a fuel & overheat management system, waypoint support, and a fully interactive GUI.

&gt; ⚠️ **Warning:** This device is not a toy. Push it too hard and it will overheat, locking you out for **3 in-game days**.

---

## Table of Contents

- [Obtaining](#obtaining)
- [Overview](#overview)
- [The GUI](#the-gui)
- [Fuel & Overheat](#fuel--overheat)
- [Teleport Cost Calculation](#teleport-cost-calculation)
- [Time Sickness](#time-sickness)
- [Breakdown & Repairs](#breakdown--repairs)
- [Charging](#charging)
- [Waypoints](#waypoints)
- [Restrictions](#restrictions)
- [NBT Data](#nbt-data)
- [Tips](#tips)

---

## Obtaining

*(Add your crafting recipe or loot table info here.)*

---

## Overview

| Property | Value |
|----------|-------|
| Max Fuel | **1,500 AU** |
| Max Overheat | **100** |
| Use Cooldown | **60 seconds** |
| Breakdown Duration | **3 in-game days** (72,000 ticks) |
| Passive Cooling | **-1 heat per 4 seconds** (while in inventory) |

### Item Bar Colors
The manipulator displays a colored durability-style bar:

| Color | Meaning |
|-------|---------|
| **Gold** `§6` | Normal; shows remaining fuel percentage |
| **Red** `§c` | On cooldown |
| **Dark Red** `§4` | **Broken**; unusable until repaired |

---

## The GUI

Right-click with the Vortex Manipulator to open its interface.

### Layout

<pre>
┌─────────────────────────────────────┐
│         Vortex Manipulator          │
│                                     │
│  [Z]          <  [Dimension]  >     │
│  [Y]          [Set to Current]      │
│  [X]          [Set to Previous]     │
│                                     │
│  Fuel: 1420/1500                    │
│  Heat: 23                           │
│                                     │
│       [Close]      [GO]             │
└─────────────────────────────────────┘
</pre>

### Controls

| Element | Action |
|---------|--------|
| **Z / Y / X Fields** | Manually input destination coordinates. Real-time syncs with the item's NBT if edited externally. |
| **< / > Buttons** | Cycles through available travel dimensions (skips `ait-tardis` internals). |
| **Set to Current** | Saves your current position & dimension as the destination. |
| **Set to Previous** | Swaps the current destination with your **previous** destination (handy for return trips). |
| **GO** | Attempts teleportation. Validates fuel, heat, cooldown, and dimension locks server-side. |

> **Note:** The coordinate fields display as **Z, Y, X** top-to-bottom.

---

## Fuel & Overheat

Every teleport consumes **Fuel (AU)** and generates **Overheat**. These are independent resources.

### Fuel
- Stored as integer **0–1500**
- If fuel drops below **100**, the tooltip turns red
- If you lack enough fuel for a jump, the teleport is cancelled

### Overheat
- Stored as integer **0–100**
- Grows with distance traveled
- Passively cools by **1 point every 4 seconds** while in your inventory
- If overheat reaches **100**, the device **breaks**

---

## Teleport Cost Calculation

Costs are calculated server-side before every jump.

### Base Formulas

| Cost | Formula |
|------|---------|
| **Fuel** | `ceil(5 + dist/50 + dist² / 10,000,000)` |
| **Overheat** | `ceil(dist/800 + dist² / 4,000,000)` |

> *`dist` = Euclidean distance from player to destination.*

### Multipliers

The base fuel cost is multiplied by **all applicable** factors:

| Condition | Multiplier | Rationale |
|-----------|------------|-----------|
| **Cross-Dimension** | ×1.5 | Jumping between dimensions is expensive |
| **Extreme Altitude** (Y > 200 or Y < 16) | ×1.15 | High/low atmosphere is unstable |
| **Moving** (velocity² > 0.01) | ×1.1 | Locking onto a moving target costs more |
| **Unsafe Landing** (no solid block within 5 blocks below target) | ×1.2 | Extra energy needed to stabilize arrival |

### Hard Limits
- If the final fuel cost exceeds **3,000 AU** (2× max fuel), the jump is **denied outright** for being too far.
- You must have enough fuel **on hand**; partial jumps are not allowed.

---

## Time Sickness

Long-distance jumps carry a risk of **temporal displacement sickness**.

| Distance | Chance | Effects |
|----------|--------|---------|
| **> 500 blocks** | **10%** | Wither I, Nausea I, Weakness V, Slowness IV, Hunger II |
| **> 5,000 blocks** | **15%** | Same effects, higher chance |

- **Duration:** `(distance / 50)` seconds
    - e.g., 1,000 blocks = 20 seconds; 5,000 blocks = 100 seconds
- Effects are applied **after** you land

---

## Breakdown & Repairs

If overheat reaches **100**, the Vortex Manipulator **breaks**:

- Sets a **3-day repair timer** (72,000 Overworld ticks)
- Deals **4 HP** damage to the player
- Inflicts **Poison** (5s)
- Displays a bold dark-red warning

### While Broken
- The item bar turns **dark red**
- Any attempt to use it results in:
    - **6 HP** damage
    - **Poison II** (10s)
    - **Slowness II** (10s)
    - **Blindness** (5s)
    - A chat message telling you how many days remain

### Auto-Repair
After the 3-day timer expires, the device **automatically repairs itself**:
- Clears the broken flag
- Resets overheat to **0**
- Displays a green "cooled down" message

> There is no manual repair item. You must wait.

---

## Charging

Hold an **Artron Collector** in your off-hand and **sneak + right-click** with the Vortex Manipulator in your main hand.

- Transfers AU from the collector into the device
- Transfers up to the device's remaining capacity
- If the device is full or the collector is empty, the action fails with a chat message

---

## Waypoints

You can load coordinates from compatible waypoint items:

1. Place a waypoint item in your **off-hand**
2. **Sneak + right-click** with the Vortex Manipulator
3. If the off-hand item has NBT path `pos.{X,Y,Z,dimension}`, the destination is instantly overwritten

A confirmation message displays the loaded waypoint's name.

---

## Restrictions

The Vortex Manipulator cannot teleport to:

| Restriction | Result |
|-------------|--------|
| `ait-tardis:*` dimensions | Blocked; these are internal TARDIS dimensions |
| Locked dimensions (AIT config) | Blocked if `lockDimensions` is enabled |
| Coordinates outside ±30,000,000 (X/Z) or Y < -128 / Y > 512 | Blocked; prevents world-gen crashes |
| Destinations requiring >3,000 AU | Blocked; beyond safe operational range |

---

## NBT Data

The item stores the following NBT fields:

| Key | Type | Description |
|-----|------|-------------|
| `DestX` / `DestY` / `DestZ` | double | Target coordinates |
| `DestDim` | string | Target dimension ID |
| `PrevX` / `PrevY` / `PrevZ` | double | Previous coordinates (for swap-back) |
| `PrevDim` | string | Previous dimension ID |
| `Fuel` | int | Current fuel (0–1500) |
| `Overheat` | int | Current heat (0–100) |
| `LastUsed` | long | Overworld tick of last teleport |
| `BrokenUntil` | long | Overworld tick when repair completes |
| `CooldownEndSys` | long | `System.currentTimeMillis()` for client display |

---

## Tips

- **Always check your landing zone.** The "Unsafe Landing" multiplier can inflate costs by 20%.
- **Stand still before jumping.** Moving adds a 10% fuel penalty.
- **Plan return trips.** Use "Set to Previous" to instantly swap your destination back to where you came from.
- **Don't spam long jumps.** Overheat accumulates faster than you think, and 3 days is a long time to be grounded.
- **Keep an Artron Collector handy.** 1,500 AU drains quickly when crossing dimensions.

---

> 📌 **Last Updated:** Based on `VortexManipulatorItem.java`, `VortexManipulatorScreen.java`, and `VMServerHandler.java`.