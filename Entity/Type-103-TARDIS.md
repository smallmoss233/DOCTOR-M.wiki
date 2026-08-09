# Type-103 TARDIS

The Type-103 TARDIS is a humanoid TARDIS. For brevity, we will refer to it as **103** below.

In **DOCTOR M**, 103 spawns in **Snowy Biomes** (may be expanded to other biomes in the future). So if you want to meet these interesting humanoid TARDISes, try your luck in the **Snowy Biomes** or the **Trenzalore Dimension**.

---

## Table of Contents

- [Personality System](#personality-system)
- [The Five Personalities](#the-five-personalities)
    - [1. Trader (TRADER)](#1-trader-trader--60)
    - [2. Aggressive (AGGRESSIVE)](#2-aggressive-aggressive--10)
    - [3. Defensive (DEFENSIVE)](#3-defensive-defensive--10)
    - [4. Timid (TIMID)](#4-timid-timid--10)
    - [5. Brave (BRAVE)](#5-brave-brave--10)
- [Universal Mechanics](#universal-mechanics)
- [Retaliation Methods](#retaliation-methods)
- [Trading System](#trading-system)
- [Skins & Appearance](#skins--appearance)
- [Attribute Stats](#attribute-stats)

---

## Personality System

Every 103 is randomly assigned a **Personality** upon spawning. This determines its AI behavior, dialogue style, and reaction pattern when attacked.

There are currently **five personalities**, with the following spawn probabilities:

| Personality | Spawn Chance | Summary |
|-------------|--------------|---------|
| **Trader (TRADER)** | **60%** | Neutral and friendly; supports trading |
| **Aggressive (AGGRESSIVE)** | **10%** | Actively attacks players; extremely dangerous |
| **Defensive (DEFENSIVE)** | **10%** | Prioritizes evasion; retaliates only when cornered |
| **Timid (TIMID)** | **10%** | Extremely cowardly; prefers teleporting away |
| **Brave (BRAVE)** | **10%** | Protects players; actively attacks hostile mobs |

&gt; 💡 **Tip**: Personality is fixed at spawn and does not change over time. You can determine its personality by observing its behavior or interacting with it.

---

## The Five Personalities

### 1. Trader (TRADER) — 60%

The most common 103 form, and the only personality with a full trading system.

**Behavior:**
- **Neutral**: Will not actively attack any mob
- **Trading**: Right-click to view the daily trade list; sneak + right-click to trade directly
- **Fleeing**: Will slowly flee from hostile mobs (speed 0.8~1.0)
- **Wandering**: Moderate activity range; will wander far

**Reaction Chain When Attacked:**
| Hit Count | Reaction |
|-----------|----------|
| 1st | Hurt reaction + requests ceasefire |
| 2nd | **Warning** (final warning) |
| 3rd+ | **Executes retaliation** |

**Retaliation Preference:**
- Melee (MELEE): **40%**
- Energy Beam (ENERGY_BEAM): **30%**
- High Altitude (HIGH_ALTITUDE): **20%**
- Trenzalore Teleport (TELEPORT_TRENZALORE): **8%**
- Vortex Teleport (TELEPORT_VORTEX): **2%**

&gt; 🛒 **Trading Tip**: Trader 103 refreshes its trade list once per in-game day. Successfully trading with it also grants the advancement **"Cross Time Trade"**.

---

### 2. Aggressive (AGGRESSIVE) — 10%

The most dangerous 103 form, with extreme hostility.

**Behavior:**
- **Active Targeting**: Prioritizes players as attack targets
- **Melee Attack**: Attack speed 1.2; pursues aggressively
- **Revenge**: Will immediately retaliate against any attacker
- **Wandering**: Large activity range; speed 0.7

**Reaction Chain When Attacked:**
| Hit Count | Reaction |
|-----------|----------|
| 1st | **Immediate retaliation** (no warning, no ceasefire request) |
| Subsequent | Continues retaliating after cooldown |

&gt; ⚠️ **Warning**: Aggressive 103 **has no warning phase**. It will retaliate on the very first hit, and its retaliation cooldown is very short (1.5 seconds).

**Retaliation Preference:**
- Energy Beam (ENERGY_BEAM): **35%**
- High Altitude (HIGH_ALTITUDE): **25%**
- Melee (MELEE): **20%**
- Vortex Teleport (TELEPORT_VORTEX): **15%**
- Trenzalore Teleport (TELEPORT_TRENZALORE): **5%**

---

### 3. Defensive (DEFENSIVE) — 10%

A defense-oriented 103 that prefers dodging threats rather than engaging head-on.

**Behavior:**
- **Evasion First**: Will actively flee from hostile mobs (distance 10 blocks, speed 1.0~1.2)
- **Does not attack players**: Only takes revenge when attacked by a player
- **Conservative**: Slow wandering speed (0.5); small activity range

**Reaction Chain When Attacked:**
| Hit Count | Reaction |
|-----------|----------|
| 1st | Hurt reaction + requests ceasefire |
| 2nd | **Warning** |
| 3rd+ | **Executes retaliation** |

**Retaliation Preference:**
- Energy Beam (ENERGY_BEAM): **30%**
- Trenzalore Teleport (TELEPORT_TRENZALORE): **30%**
- Melee (MELEE): **20%**
- High Altitude (HIGH_ALTITUDE): **15%**
- Vortex Teleport (TELEPORT_VORTEX): **5%**

&gt; 🛡️ Defensive 103 most prefers teleporting enemies to the **Trenzalore Dimension**, using the environment to trap opponents.

---

### 4. Timid (TIMID) — 10%

An extremely cowardly 103 whose first reaction to any threat is to run away.

**Behavior:**
- **Runs from everyone**: Flees when players approach within 12 blocks; also flees from hostile mobs within 10 blocks
- **Slowest Wandering**: Movement speed only 0.4; barely moves at all
- **No aggression**: Completely non-aggressive

**Reaction Chain When Attacked:**
| Hit Count | Reaction |
|-----------|----------|
| 1st | Hurt reaction + requests ceasefire |
| 2nd | **Warning** |
| 3rd+ | **Executes retaliation** |

**Retaliation Preference:**
- Vortex Teleport (TELEPORT_VORTEX): **35%**
- High Altitude (HIGH_ALTITUDE): **30%**
- Energy Beam (ENERGY_BEAM): **20%**
- Trenzalore Teleport (TELEPORT_TRENZALORE): **10%**
- Melee (MELEE): **5%**

&gt; 😰 Timid 103 rarely uses melee. When it does retaliate, it almost always chooses some form of **teleportation attack** — its only goal is to get you as far away from it as possible.

---

### 5. Brave (BRAVE) — 10%

A justice-driven 103 that actively protects players from hostile mobs.

**Behavior:**
- **Protector**: Actively attacks hostile mobs (HostileEntity), but will not attack players unprovoked
- **Revenge**: Will retaliate when attacked by a player, but prioritizes targeting monsters
- **Active**: Fastest wandering speed (0.8); very active
- **Melee**: Attack speed 1.1

**Reaction Chain When Attacked:**
| Hit Count | Reaction |
|-----------|----------|
| 1st | Hurt reaction + requests ceasefire |
| 2nd | **Warning** |
| 3rd+ | **Executes retaliation** |

**Retaliation Preference:**
- Melee (MELEE): **30%**
- Energy Beam (ENERGY_BEAM): **30%**
- High Altitude (HIGH_ALTITUDE): **25%**
- Trenzalore Teleport (TELEPORT_TRENZALORE): **10%**
- Vortex Teleport (TELEPORT_VORTEX): **5%**

&gt; 🦁 Brave 103's Energy Beam deals higher damage (6 hearts), making it one of the few personalities capable of dealing significant damage.

---

## Universal Mechanics

Regardless of personality, all 103 share the following mechanics:

### Damage Reduction
- All incoming damage is **reduced by 50%**

### Natural Regeneration
- Begins regenerating **5 seconds** after taking damage
- Recovers **1 heart (2 HP)** every **2 seconds**

### Memory System
- 103 remembers the attacker's UUID
- Memory lasts for **30 seconds** (600 ticks)
- During this period, consecutive attacks from the same attacker accumulate an **Aggression Count**

### Retaliation Cooldown
- After each retaliation, there is a **1.5 second** cooldown (30 ticks)
- Will not retaliate again during cooldown

### Dialogue System
- Each personality has independent dialogue keys (hurt / ceasefire / warn / interact)
- Trader has additional welcome messages and trading hints

---

## Retaliation Methods

When a 103 decides to retaliate, it randomly selects one of the following five methods according to its personality's weight table:

| Retaliation Method | Effect |
|--------------------|--------|
| **Melee (MELEE)** | Direct melee damage to the attacker |
| **Energy Beam (ENERGY_BEAM)** | Deals magic damage; inflicts **Blindness** (3s) on players. Aggressive/Brave deal 6 hearts; others deal 3 hearts |
| **High Altitude (HIGH_ALTITUDE)** | Teleports the player to Y+60~100 in the sky; inflicts **Slow Falling** (5s) and **Nausea** (8s) |
| **Trenzalore Teleport (TELEPORT_TRENZALORE)** | Forcibly teleports the player to the **doctor_m:trenzalore** dimension |
| **Vortex Teleport (TELEPORT_VORTEX)** | Teleports the player to the **ait:time_vortex** dimension; inflicts **Wither** (5s), **Slowness** (10s), **Weakness** (10s), and **Blindness** (3s) |

&gt; When retaliation is executed, portal particles appear around the 103, accompanied by an Enderman teleport sound.

---

## Trading System

Only **Trader (TRADER)** has a trading system.

- **Daily Refresh**: The trade list automatically refreshes every in-game day
- **Trade Pool**: Loaded from the `103tardis_trade.json` datapack
- **Interaction Methods**:
    - Right-click: View welcome message and trade list
    - Sneak + Right-click: Submit held item to trade
- **Advancement Reward**: First successful trade grants the advancement **"Cross Time Trade"**

---

## Skins & Appearance

Each 103 randomly selects a skin from the skin list upon spawning:

- Skin file path: `assets/doctor_m/textures/entity/tardis/skins.txt`
- Format: `textureName|DisplayName|modelType`
- Supports both **Steve (default)** and **Alex (slim)** model types
- Default name is **"Type-103"**; random skins will override the display name

---

## Attribute Stats

| Attribute | Value |
|-----------|-------|
| Max Health | 20 HP (10 hearts) |
| Movement Speed | 0.25 |
| Attack Damage | 2 HP |
| Follow Range | 24 blocks |

---

&gt; 📌 **Last Updated**: Compiled from `Entity103Tardis.java` source code. If mechanics change, refer to the latest version of the code.