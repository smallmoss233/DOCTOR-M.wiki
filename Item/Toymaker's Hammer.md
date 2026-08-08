# Toymaker's Hammer

The **Toymaker's Hammer** is a single-use creative tool capable of performing the impossible: **creating a perfect, independent clone of an existing TARDIS.**

&gt; ⚠️ **Warning:** This is a high-tier item. It manipulates AIT's internal TARDIS registry and dimension data. Use with caution on multiplayer servers.

---

## Table of Contents

- [Obtaining](#obtaining)
- [Usage](#usage)
- [The Cloning Process](#the-cloning-process)
- [What Gets Copied](#what-gets-copied)
- [Limitations & Failures](#limitations--failures)
- [Technical Details](#technical-details)
- [Trivia](#trivia)

---

## Obtaining

*(Add your crafting recipe, loot table, or creative tab placement here.)*

---

## Usage

### Step-by-Step

| Step | Action |
|------|--------|
| 1 | **Hold Right-Click** on a TARDIS exterior block to begin charging. |
| 2 | **Keep holding for at least 2 seconds** (40 ticks). Releasing early silently cancels the action. |
| 3 | **Release.** If you were looking at a valid, bound TARDIS exterior, the cloning process begins. |

### Targeting Rules
- You must be looking directly at the **Exterior Block** (`ExteriorBlockEntity`).
- The exterior must be **bound to a TARDIS**. Unbound exteriors are ignored.
- The clone spawns **2 blocks in front of you** (based on your horizontal facing).

---

## The Cloning Process

When successful, the hammer performs a **10-step full deep clone**:

| Step | Description |
|------|-------------|
| 1 | **Serialize** the source TARDIS into JSON using AIT's native `FileGson`. |
| 2 | **Scrub the UUID** in the JSON to a new random one. |
| 3 | **Deserialize** the JSON into a fresh `ServerTardis` object. |
| 4 | **Initialize** all TARDIS components. |
| 5 | **Force the new exterior position** 2 blocks in front of the player, preserving the source rotation. |
| 6 | **Trigger interior world creation** (lazy-load). |
| 7 | **Copy the interior dimension** — blocks, block entities, and entities within a 48-block radius. |
| 8 | **Deep-replace all UUID references** inside NBT data so nothing points back to the old TARDIS. |
| 9 | **Register** the new TARDIS with the `ServerTardisManager`. |
| 10 | **Place the exterior** and set the user as a **Companion**. |

### Visual Feedback

Upon success, a dramatic effect plays at both the source and clone locations:

| Location | Effects |
|----------|---------|
| **Source** | Anvil land sound, explosion + flash + cloud particles, end rods, crit sparks |
| **Clone** | End portal spawn sound, portal particles, enchantment particles, end rods, witch magic |

---

## What Gets Copied

### Interior Dimension (48-Block Radius)
- **All blocks** (air is explicitly preserved to avoid ghost blocks)
- **All Block Entities** (chests, consoles, monitors, etc.) with NBT data
- **All Entities** except players (mobs, item frames, armor stands, etc.)
- **Excluded:** `ExteriorBlock` instances inside the interior (prevented from being copied)

### TARDIS State
- Desktop schema
- Exterior variant
- All component data (loyalty, flight, fuel, etc.)
- Stats and name

### What Is New
- **UUID:** Completely regenerated to avoid collisions
- **Position:** Offset to the new exterior location
- **Owner/Companion:** The hammer user is added as a Companion (not owner)

---

## Limitations & Failures

| Condition | Result |
|-----------|--------|
| **Charge &lt; 2 seconds** | Silent cancellation. Nothing happens. |
| **Not looking at a block** | Silent cancellation. |
| **Target is not a TARDIS exterior** | Chat message: *"That is not a TARDIS."* |
| **Exterior is unbound** | Silent cancellation. |
| **TARDIS Manager is full** | Chat message: *"TARDIS manager is full."* |
| **Any exception during clone** | Chat message: *"Cloning failed."* + server log |

&gt; **Note:** The interior copy radius is hardcoded to **48 blocks** from the center `(0, 64, 0)`. Anything outside this sphere is **not** copied.

---

## Technical Details

### UUID Deep Replacement
During interior copying, the hammer recursively crawls through **all NBT data** (compounds, lists, int arrays, strings) and replaces any occurrence of the **old TARDIS UUID** with the **new one**. This prevents cross-contamination between the original and the clone.

### Serialization Method
The clone uses AIT's own `ServerTardisManager.getInstance().getFileGson()` for serialization. This ensures compatibility with AIT's internal data structures but means the hammer is **tightly coupled to AIT's implementation**. Breaking changes in AIT may break this item.

### Chunk Pre-Loading
Before copying blocks, the hammer force-loads all chunks within the 48-block radius in **both** the source and destination interior worlds to prevent null chunk errors.

---

## Trivia

- The item uses the **Bow** use animation (`UseAction.BOW`), so the player appears to draw back the hammer like a bow.
- Despite the explosive visual effects, the original TARDIS is **completely unharmed**.
- The cloned TARDIS is a **true independent instance**—changes to one do not affect the other.
- The name "Toymaker" is a reference to the classic *Doctor Who* villain who treats reality as a game.

---

&gt; 📌 **Last Updated:** Based on `ToymakerHammerItem.java`.