# Marian Jin

&gt; **⚠️ Not a TARDIS:** Despite any legacy naming, Marian is **not** a Type-103 TARDIS. She is her own entity—a wandering merchant with a temper.

Marian is a wandering merchant who spawns in **Snowy Biomes**, with a **significantly higher spawn rate** in the **Trenzalore Dimension**. She is slow-moving, heavily armored, and deceptively fragile-looking.  
**Do not hit her.** She will remember. For a very long time.

---

## Table of Contents

- [Spawning](#spawning)
- [Core Trait: She Never Forgets](#core-trait-she-never-forgets)
- [Attributes](#attributes)
- [Behavior & AI](#behavior--ai)
- [Retaliation](#retaliation)
- [Trading](#trading)
- [Dialogue](#dialogue)
- [Advancement](#advancement)
- [Trivia](#trivia)

---

## Spawning

| Location | Spawn Weight |
|----------|-------------|
| **Snowy Biomes** | Standard |
| **Trenzalore Dimension** | **Much higher** |

If you want to find her, search the frozen wastes—especially on Trenzalore.

---

## Core Trait: She Never Forgets

Marian's defining feature is her **grudge system**. She is not like other mobs that forgive and forget after a few seconds.

### The Grudge Timeline

| Phase | Duration | What Happens |
|-------|----------|--------------|
| **Memory Window** | **2 in-game days** (48,000 ticks) | She remembers your UUID. Any further attacks during this window count as *continued aggression*, not a new incident. |
| **Anger State** | **6 minutes** (7,200 ticks) | Triggered on the first hit. During this time she is **completely enraged**: she will lock onto you, refuse to trade, and escalate her warnings. |
| **Cooldown** | 1 second (20 ticks) | Minimum time between retaliations. |

### The Three-Strike Rule

Marian does not immediately obliterate you. She gives you chances to stop. But only three.

| Strike | Her Reaction |
|--------|--------------|
| **1st Hit** | Enters **Anger State**. Sends a **Stage 1** dialogue line. If you are a player, she has a 30% chance to mutter a hurt reaction. |
| **2nd Hit** | Sends a **Stage 2** warning. This is your last chance to walk away. |
| **3rd Hit** | Sends a **Stage 3** line—and **unleashes full retaliation**. There is no fourth warning. |

### What "Angry" Means

While Marian is angry:
- ❌ **She will not trade with you.** No matter how much you right-click, you will only get angry dialogue.
- ⚔️ **She targets you.** Her AI state switches to `COMBAT`.
- 🧠 **She remembers.** Even if you run away and come back 10 minutes later, if the 2-day memory window is still active, she will pick up where she left off.

### Calming Down

Marian only calms down after **6 consecutive minutes without taking damage from you**. When she does:
- Clears anger flag
- Resets aggression count
- Drops her target
- Returns to `IDLE`
- **May** consider trading again (if the memory window has expired)

&gt; 💀 **Bottom line:** If you hit Marian once, you have made an enemy for the next two in-game days. Do not expect customer service.

---

## Attributes

Do not let her merchant role fool you. Marian is built like a tank and hits like one too.

| Attribute | Value |
|-----------|-------|
| Max Health | 20 HP (10 hearts) |
| Movement Speed | 0.1 *(Extremely slow—she does not chase, she endures)* |
| Attack Damage | 4 HP |
| Follow Range | 32 blocks |
| Knockback Resistance | 0.8 *(You will not push her around)* |
| Armor | 8.0 *(She wears something heavy under that coat)* |

---

## Behavior & AI

### Goal Priorities
1. **Swim** — if she ends up in water
2. **Flee** — from hostile mobs (10 blocks, slow retreat)
3. **Look At** — watches nearby players (12 blocks)
4. **Wander** — aimless roaming at a leisurely pace
5. **Revenge** — against players who attacked her

### AI States
| State | Description |
|-------|-------------|
| `IDLE` | Default. Roaming, observing, waiting for customers. |
| `TRADING` | Engaged in commerce. |
| `COMBAT` | Angered. Has a target and is counting your mistakes. |
| `RETALIATING` | Currently executing a counter-attack. |

---

## Retaliation

If you reach Strike 3, Marian does not simply hit back. She executes a **three-part combo** designed to make you regret every life choice that led you to this moment.

### Part 1: Paradox Damage
- **Formula:** `20% of your max health + 8.0` magic damage
- Ignores armor. Hurts everyone equally.

### Part 2: Debuff Overload
A cascading stack of status effects:
- **Wither** (6s, Lv1)
- **Slowness** (15s, Lv2)
- **Weakness** (15s, Lv1)
- **Blindness** (5s)
- **Nausea** (10s)
- **Mining Fatigue** (20s, Lv2)
- **Hunger** (10s, Lv1)

&gt; Non-player mobs only receive Wither and Slowness. Marian reserves the full cocktail for players.

### Part 3: Random Teleport Punishment

| Attack | Effect |
|--------|--------|
| **Vortex Banishment** | Teleports you to the `ait:time_vortex` dimension at Y=350. Additional Wither, Slowness, Weakness, and Blindness. |
| **High Altitude Drop** | Teleports you **80–130 blocks straight up**. Inflicts Nausea. **No Slow Falling.** You fall. |
| **Paradox Pull** | Yanks you directly in front of her face. Inflicts **Slowness III** (5s) and Nausea (6s). |

**Visuals:** Reverse portal particles and a Wither ambient sound.

---

## Trading

Marian is a merchant. When she is not trying to kill you, she sells goods.

### How to Trade
| Input | Result |
|-------|--------|
| **Right-click** | Peaceful greeting → trade list displayed → hint to sneak-trade |
| **Sneak + Right-click** | Attempts to trade using your held item |

### Trade Mechanics
- Pool loaded from **`marian_trade.json`**
- Refreshes **once per in-game day**
- Matches held item type and quantity
- If multiple offers match, she prioritizes the one requiring the **most items** (best value for her)
- **No trading while angry.** Period.

---

## Dialogue

Marian has randomized dialogue pools for every mood:

| Context | Translation Keys | Lines |
|---------|-----------------|-------|
| Peaceful greeting | `entity.doctor_m.marian_jin.dialog.peaceful.*` | 5 |
| Angry rejection | `entity.doctor_m.marian_jin.dialog.angry.*` | 5 |
| Stage 1 (First hit) | `entity.doctor_m.marian_jin.dialog.stage1.*` | 5 |
| Stage 2 (Warning) | `entity.doctor_m.marian_jin.dialog.stage2.*` | 5 |
| Stage 3 (Final warning) | `entity.doctor_m.marian_jin.dialog.stage3.*` | 5 |
| Hurt reaction | `entity.doctor_m.marian_jin.dialog.hurt.*` | 5 |

Hardcoded flavor lines:
- `entity.doctor_m.marian_jin.trade.hint.casual`
- `entity.doctor_m.marian_jin.retaliation.paradox_damage`
- `entity.doctor_m.marian_jin.retaliation.debuff`
- `entity.doctor_m.marian_jin.retaliation.paradox_pull`
- `entity.doctor_m.marian_jin.retaliation.high_altitude`
- `entity.doctor_m.marian_jin.retaliation.vortex`

---

## Advancement

| Advancement | ID | Unlock Condition |
|-------------|----|------------------|
| **Little Wandering Merchant** | `doctor_m:marian_trade` | Successfully complete a trade with Marian |

---

## Trivia

- **Not a TARDIS.** She is her own entity. The old class name is a historical artifact.
- **Extremely slow** (speed 0.1) but **immovable** (0.8 knockback resistance). She stands her ground.
- **No safety net.** Unlike the Type-103 TARDIS, Marian's high-altitude attack does **not** grant Slow Falling.
- **Two-day memory.** Even if she calms down after 6 minutes, she still remembers you for 2 full in-game days. Hit her again during that window, and the aggression count resumes where it left off.
- **Internal name constant:** `NAME_MARIAN` is hardcoded to `"玛丽安"`.

---

&gt; 📌 **Last Updated:** Based on `Marian_Jin.kt` source code.