# Marian.Jin (玛丽安·谨)

&gt; **⚠️ Classification Note:** Marian is **not** a Type-103 TARDIS. She is **not** a Time Lord. She is a **humanoid lifeform** of unknown origin. The Time Lords, in their arrogance, roughly classify her as a **"Type 103W TARDIS"**—a label she tolerates but never asked for.

Marian is a wandering merchant who spawns in **Snowy Biomes**, with a **significantly higher spawn rate** in the **Trenzalore Dimension**. She is slow-moving, physically fragile, and carries the temperament of a spoiled child who happens to command **causality itself**.

&gt; 💀 **She is fragile. She is vindictive. And she will tell her dad.**

---

## Table of Contents

- [Spawning](#spawning)
- [Lore & Origin](#lore--origin)
- [Core Trait: Causality & Grudges](#core-trait-causality--grudges)
- [Personality](#personality)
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

---

## Lore & Origin

Marian has **no known origin**. She was raised by an adoptive mother and has no memory of where she came from. What she does have is a **Type 50 TARDIS** that serves as her personal transport, a chip on her shoulder, and a mastery over **causality manipulation** that makes most Time Lords nervous.

The Time Lords, unable to file her under anything they understand, slapped the designation **"Type 103W"** on her records. She finds this deeply annoying.

Her closest friend is **Mary Jin** (玛丽·谨).

---

## Core Trait: Causality & Grudges

Marian's defining feature is not her merchandise—it is her **causality control** and her **ironclad memory** for slights. She is physically fragile, but reality itself bends when she is angry.

### The Grudge Timeline

| Phase | Duration | What Happens |
|-------|----------|--------------|
| **Memory Window** | **2 in-game days** (48,000 ticks) | She remembers your UUID. Any further attacks during this window count as *continued aggression*. |
| **Anger State** | **6 minutes** (7,200 ticks) | Triggered on the first hit. During this time she is **completely enraged**: she locks onto you, refuses to trade, and escalates her warnings. |
| **Cooldown** | 1 second (20 ticks) | Minimum time between retaliations. |

### The Three-Strike Rule

Marian gives you exactly three chances to stop being an idiot.

| Strike | Her Reaction |
|--------|--------------|
| **1st Hit** | Enters **Anger State**. Sends a **Stage 1** line—whiny, wounded, and warning you. |
| **2nd Hit** | Sends a **Stage 2** line—she is actually mad now, and the threats become surreal. |
| **3rd Hit** | Sends a **Stage 3** line—and **unleashes causal retaliation**. No fourth chances. |

### What "Angry" Means

While Marian is angry:
- ❌ **She will not trade with you.** No matter how much you right-click, you only get angry dialogue.
- ⚔️ **She targets you.** Her AI state switches to `COMBAT`.
- 🧠 **She remembers.** Even if you run away and come back 10 minutes later, if the 2-day memory window is still active, she picks up where she left off.

### Calming Down

Marian only calms down after **6 consecutive minutes without taking damage from you**. When she does:
- Clears anger flag
- Resets aggression count
- Drops her target
- Returns to `IDLE`
- **May** consider trading again (if the memory window has expired)

&gt; 💀 **Bottom line:** She has no armor. She cannot take a punch. But she can unravel your timeline, and she will hold a grudge for two full days.

---

## Personality

Marian's dialogue reveals a layered personality:

| Mood | Traits |
|------|--------|
| **Peaceful** | Tsundere merchant. Haughty, impatient, but secretly willing to give you a "99% discount" if she is in a good mood. |
| **Stage 1 (Hurt)** | Childish and wounded. She whines, she pouts, she threatens to tell her father. She acts like a kid who scraped her knee. |
| **Stage 2 (Angry)** | Escalating tantrum. She threatens to turn you into a frog, delete you from history, or summon her dad. The threats are absurd, but her tone is serious. |
| **Stage 3 (Enraged)** | Unhinged. She screams, she cries, she locks you in a corner of time itself. The childish veneer drops—she is genuinely dangerous. |
| **Hurt Reactions** | Quiet, teary vindictiveness. She promises to remember you. She promises to make you a "time ghost." |
| **Retaliation Flavor** | Her attacks are framed as **causality violations**—reality collapsing, paradoxes yanking you around, time vortexes teaching you "respect." |

&gt; She is, in short, a **brat with godlike powers**—and a very short fuse.

---

## Attributes

Marian is slow and fragile. Her body is not her weapon—causality is.

| Attribute | Value |
|-----------|-------|
| Max Health | 20 HP (10 hearts) |
| Movement Speed | 0.1 *(Extremely slow)* |
| Attack Damage | 4 HP |
| Follow Range | 32 blocks |

&gt; She cannot take a hit. She does not need to. She will simply rewrite the conditions of your existence until you apologize.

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
| `RETALIATING` | Currently executing a causal counter-attack. |

---

## Retaliation

If you reach Strike 3, Marian does not punch you. She **edits you out of the local timeline**.

### Part 1: Paradox Damage
- **Formula:** `20% of your max health + 8.0` magic damage
- Ignores armor. This is not a physical blow—it is a **causality strike**, a localized unraveling of your personal timeline.

### Part 2: Debuff Overload
A cascading stack of status effects as your biology forgets how to function:
- **Wither** (6s, Lv1)
- **Slowness** (15s, Lv2)
- **Weakness** (15s, Lv1)
- **Blindness** (5s)
- **Nausea** (10s)
- **Mining Fatigue** (20s, Lv2)
- **Hunger** (10s, Lv1)

&gt; Non-player mobs only receive Wither and Slowness. Marian reserves the full existential collapse for players.

### Part 3: Random Causal Punishment

| Attack | Effect |
|--------|--------|
| **Vortex Banishment** | Teleports you to the `ait:time_vortex` dimension at Y=350. Additional Wither, Slowness, Weakness, and Blindness. *"Time vortex will teach you what respect means."* |
| **High Altitude Drop** | Teleports you **80–130 blocks straight up**. Inflicts Nausea. **No Slow Falling.** *"Go play in the sky!"* |
| **Paradox Pull** | Yanks you directly in front of her face. Inflicts **Slowness III** (5s) and Nausea (6s). *"Don't even think about running!"* |

**Visuals:** Reverse portal particles and a Wither ambient sound.

---

## Trading

Marian is a merchant. When she is not rewriting your biology, she sells goods.

### How to Trade
| Input | Result |
|-------|--------|
| **Right-click** | Tsundere greeting → trade list displayed → hint to sneak-trade |
| **Sneak + Right-click** | Executes the trade directly |

### Trade Mechanics
- Pool loaded from **`marian_trade.json`**
- Refreshes **once per in-game day**
- Matches held item type and quantity
- If multiple offers match, she picks the one requiring the **most items** (best value for her)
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
|-------------|----|---------------|
| **Little Wandering Merchant** | `doctor_m:marian_trade` | Successfully complete a trade with Marian |

---

## Trivia

- **Not a TARDIS, not a Time Lord.** She is a humanoid lifeform. The Time Lords call her "Type 103W" because they do not know what else to call her.
- **No known origin.** She was raised by an adoptive mother and has no memory of her birthplace.
- **Type 50 TARDIS.** She owns one. It is her personal ride, her shop on wheels, and her home.
- **Author's daughter.** Yes, really. She is the creator's OC daughter, and yes, that is why she has causality powers and a short fuse. The "dad" she threatens to tell is the developer.
- **Friend of Mary Jin.** Her closest companion is 玛丽·谨 (Mary Jin).
- **Extremely slow** (speed 0.1) and physically fragile. Her power lies entirely in her paradox manipulation and her memory.
- **No safety net.** Unlike the Type-103 TARDIS, Marian's high-altitude attack does **not** grant Slow Falling.
- **Two-day memory.** Even if she calms down after 6 minutes, she still remembers you for 2 full in-game days. Hit her again during that window, and the aggression count resumes where it left off.
- **Internal name constant:** `NAME_MARIAN` is set to `"玛丽安"`.

---

&gt; 📌 **Last Updated:** Based on `Marian_Jin.kt` source code and lore documents.