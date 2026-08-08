# Defensive Equipment

DOCTOR M provides two pieces of defensive gear that work in tandem:

| Item | Slot | Type | Role |
|------|------|------|------|
| **Shield Core** | Trinket (accessory) | Passive | Absorbs incoming damage using energy |
| **Force Field Shield** | Main/Off hand | Active | Projects a spherical force field that repels entities and destroys projectiles |

&gt; **Important:** These items share a unified damage-handling pipeline. When you take damage, the game checks them in a strict priority order.

---

## Obtaining

*Type 103 TARDIS Trades*

*Recipe Synthesis*

---

## Table of Contents

- [Damage Priority Pipeline](#damage-priority-pipeline)
- [Shield Core](#shield-core)
- [Force Field Shield](#force-field-shield)
- [Configuration](#configuration)
- [Combat Tips](#combat-tips)

---

## Damage Priority Pipeline

When a player is damaged, the handler resolves protection in the following order:

Is the player invulnerable (creative / god mode)?
└─ Yes → Apply vanilla damage logic

Is the player blocking with a vanilla Shield?
└─ Yes → Let the vanilla shield handle it

Is the player actively using the Force Field Shield?
└─ Yes → Let the force field handle it (repel projectiles / entities)

Is a Shield Core equipped in a Trinket slot?
└─ Yes → Consume energy to negate the hit (0.01% bleed-through)


### What This Means
- **Vanilla shields always win.** If you are holding up an iron shield, the Shield Core stays quiet.
- **Force Field Shield takes precedence over the Shield Core.** While the force field is expanded, the Shield Core will **not** spend energy on hits—you are relying on the field's pushback instead.
- **Shield Core is the last line of defense.** It only kicks in when no other shield system is active.

### Shield Core Absorption Details
- Each point of incoming damage costs `shieldCostPerDamage` energy.
- After absorption, **0.01% of the original damage** still bleeds through (e.g., 1,000 damage → 0.1 HP loss).
- Activation FX (particles/sounds) are rate-limited to once every **4 ticks** (0.2 seconds).

---

## Shield Core

A passive Trinket that sits in your accessory slot and quietly absorbs punches for you.

### Energy System
| Property | Default | Notes |
|----------|---------|-------|
| **Max Energy** | Configurable | Stored per-item in NBT (`Energy`) |
| **Recharge** | Per-tick | Recharges whether equipped in Trinkets **or** sitting in your inventory |
| **Cost** | Per damage point | Scales linearly with incoming damage |

### Visuals
- **Item bar:** Cyan `§b` (`0x00FFFF`) showing remaining energy.
- **Tooltip:** Displays `Energy: current / max`. Hold Shift for details.

### Behavior
- Automatically recharges in your inventory or Trinket slot.
- Does **not** protect you while you are using the Force Field Shield or blocking with a vanilla shield.

---

## Force Field Shield

An active handheld device that generates a spherical barrier while held.

### How to Use
| Input | Action |
|-------|--------|
| **Hold Right-Click** | Expands the force field |
| **Release Right-Click** | Fires a repulsion burst (if not in cooldown) |

### Active Field Effects (While Holding)
- **Radius:** 3.5 blocks (true sphere)
- **Projectiles:** Instantly destroyed on contact (burn sound)
- **Entities:** Pushed away continuously (`forceFieldPushStrength`)
- **Energy drain:** `forceFieldDrainPerTick` per tick
- **Energy exhaustion:** If energy drops below drain cost, the field enters **cooling** mode

### Release Burst (On Letting Go)
Triggered only if the field was active and not cooling:
- **Radius:** `forceFieldReleaseRadius`
- **Effect:** Non-player entities are launched away horizontally + vertically
- **Sound:** Iron Golem attack thud
- **Cooldown:** `forceFieldCooldownTicks` before the shield can be raised again

### Energy & State Machine
| State | Item Bar Color | Meaning |
|-------|---------------|---------|
| **Active** | **Red** `§c` | Field is expanded; draining energy |
| **Cooldown** | **Orange** `§6` | Post-release cooldown; cannot expand |
| **Cooling** | **Gray** `§8` | Overheated / out of energy; recharging only |

### Recharge Rules
- Recharges **only when not in use** and **not on cooldown**.
- Recharge happens every **4 ticks** in your inventory.
- If recharge fills the battery to max while in **Cooling** state, it automatically clears the cooling lock.

---

## Configuration

All values below are pulled from `ConfigManager` and can be adjusted via your mod config file.

### Shield Core
| Key | Description |
|-----|-------------|
| `shieldMaxEnergy` | Maximum energy storage |
| `shieldRechargePerTick` | Passive recharge per tick |
| `shieldCostPerDamage` | Energy consumed per point of damage absorbed |

### Force Field Shield
| Key | Description |
|-----|-------------|
| `forceFieldMaxEnergy` | Maximum energy storage |
| `forceFieldDrainPerTick` | Energy cost per tick while field is active |
| `forceFieldRechargePerTick` | Passive recharge per tick (every 4 ticks) |
| `forceFieldCooldownTicks` | Cooldown after release burst |
| `forceFieldPushStrength` | Continuous push force on entities inside the field |
| `forceFieldReleaseRadius` | Radius of the release burst |
| `forceFieldReleaseStrength` | Horizontal knockback of the burst |
| `forceFieldReleaseUpward` | Vertical knockback of the burst |

---

## Combat Tips

- **Layer your defenses.** Start by raising the Force Field Shield to delete projectiles and keep mobs at range. If something slips through and you drop the field, the Shield Core will catch the hit.
- **Watch your energy.** The Force Field Shield drains energy rapidly. If you run dry, you enter a forced cooling state with no protection until it recharges.
- **Don't double-shield.** Holding a vanilla shield and a Force Field Shield at the same time is redundant—the vanilla shield takes priority and your energy sits unused.
- **Recharge downtime.** Both items recharge in your inventory. Swap the Force Field Shield out if the fight pauses so it can top off.
- **Shield Core is silent.** You may not notice it working until you check your energy bar after a big fight.

---

> 📌 **Last Updated:** Based on `ShieldCoreItem.java`, `ForceFieldShieldItem.java`, and `ShieldDamageHandler.java`.