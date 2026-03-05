# Verus Anticheat — Check Reference

> **Packet-based anticheat for Minecraft 1.7 – 1.20.1**
> Checks are divided into **Free**, **Custom** (fork/extended), and **Premium** tiers.

---

## 📦 FREE CHECKS

---

### 🚫 BadPackets
Detects malformed, impossible, or out-of-order packets sent by the client.

| Check | Description |
|-------|-------------|
| `BadPacketsA` | Detects invalid sprint state sent alongside attack or movement packets |
| `BadPacketsB` | Detects clients spoofing the `onGround` flag to gain unintended advantages |
| `BadPacketsB1` | Sub-check of B — detects ground flag spoofing via specific packet timing |
| `BadPacketsB2` | Sub-check of B — detects ground flag inconsistency during mid-air sequences |
| `BadPacketsB3` | Sub-check of B — detects abuse of the ground flag while airborne |
| `BadPacketsC` | Detects `NaN` or `Infinite` values in position or rotation (yaw/pitch) packets |
| `BadPacketsD` | Detects invalid block interaction sequences (out-of-order dig/place packets) |
| `BadPacketsD2` | Sub-check of D — additional validation of block packet sequences |
| `BadPacketsE` | Detects invalid or impossible entity interaction (`UseEntity`) packets |
| `BadPacketsF` | Detects clients flooding the server with excessive packets (packet spam) |
| `BadPacketsG1` | Detects invalid transaction/confirmation packet handling |
| `BadPacketsG2` | Detects transaction packet timing abuse |
| `BadPacketsG3` | Detects manipulation of ping via transaction packets |
| `BadPacketsG4` | Detects transaction packet sequence inconsistencies |
| `BadPacketsG5` | Detects forged or replayed transaction confirmations |
| `BadPacketsG6` | Detects abnormal transaction packet response timing |
| `BadPacketsG7` | Detects advanced transaction-based ping manipulation |
| `BadPacketsG8` | Detects unconfirmed or dropped transaction packets |
| `BadPacketsH` | Detects invalid movement packet sequences (out-of-order or missing packets) |
| `BadPacketsI` | Detects illegal creative mode item manipulation packets |
| `BadPacketsK` | Detects invalid window or inventory click packets (illegal action types) |
| `BadPacketsL` | Detects modified player ability packets (e.g. spoofed fly speed, walk speed) |
| `BadPacketsM` | Detects malformed chat or command packets (exceeding length limits or invalid characters) |
| `BadPacketsO` | Detects impossible or duplicate entity interaction packet combinations |
| `BadPacketsP` | Detects `TabComplete` packet abuse used for packet injection or lag exploitation |
| `BadPacketsQ` | Detects invalid block dig status sequences (impossible dig state transitions) |
| `BadPacketsR` | Detects invalid hotbar slot switch packets sent during combat |
| `BadPacketsS` | Detects invalid steer vehicle or passenger packets |
| `BadPacketsU` | Detects invalid resource pack response packets |
| `BadPacketsV` | Detects illegal book edit (`EditBook`) packets with malformed content |
| `BadPacketsW` | Detects invalid or oversized sign update (`UpdateSign`) packets |
| `BadPacketsX` | Detects invalid trade or merchant interaction packets |
| `BadPacketsY` | Detects various combinations of malformed or logically impossible packets |
| `BadPacketsZ` | Detects clients exceeding the maximum allowed packet send rate |

---

### 💥 ServerCrasher
Detects packets specifically crafted to crash or destabilize the server.

| Check | Description |
|-------|-------------|
| `ServerCrasherA` | Detects oversized or malformed payloads designed to crash the server |
| `ServerCrasherB` | Detects invalid book data (pages, length) that can cause server crashes |
| `ServerCrasherC` | Detects oversized chat messages sent to crash the server |
| `ServerCrasherD` | Detects malformed entity interaction packets intended to cause NullPointerExceptions |
| `ServerCrasherE` | Detects invalid NBT data inside item/block packets that can crash the server |
| `ServerCrasherF` | Detects looping or recursive packet sequences designed to freeze the server |

---

### 🛸 Fly
Detects players moving through the air in ways that violate gravity and physics rules.

| Check | Description |
|-------|-------------|
| `FlyA` | Detects upward vertical velocity exceeding what legitimate jumping allows |
| `FlyB` | Detects clients hovering at an unexpected Y position without valid support |
| `FlyC` | Detects incorrect vertical deceleration while the player is airborne |
| `FlyD` | Detects impossible vertical motion patterns that contradict gravity |
| `FlyE` | Detects invalid Y-axis gain that violates the expected gravity falloff curve |
| `FlyF` | Detects players remaining airborne for longer than any legitimate mechanic allows |
| `FlyG` | Detects glide-style movement without the player having an elytra equipped |
| `FlyI` | Comprehensive fly detection combining multiple vertical motion vectors |
| `FlyK` | Detects "silent fly" — minimal visible movement while bypassing gravity |
| `FlyL` | Detects abnormal vertical acceleration occurring at or near ground level |
| `FlyZ` | Catch-all fly check targeting edge cases not covered by other fly checks |

---

### ⚔️ KillAura
Detects automated attack hacks that hit entities without proper player input.

| Check | Description |
|-------|-------------|
| `KillAuraA` | Detects attacking entities while the player's rotation is not facing them |
| `KillAuraB` | Detects inhuman rotation speed changes performed right before attacking |
| `KillAuraC` | Detects hitting multiple entities at the same time (multi-target / forcefield) |
| `KillAuraD` | Detects suspiciously consistent attack timing patterns indicative of automation |
| `KillAuraE` | Detects attack packets sent without a corresponding player input event |
| `KillAuraH` | Detects attacking without sending a proper hand swing animation packet |
| `KillAuraM` | Detects attacking entities while a container or inventory is open |
| `KillAuraN` | Detects attacks where the player's aim direction doesn't match the target's position |
| `KillAuraN2` | Sub-check of N — extended heading and look vector analysis |
| `KillAuraP` | Detects suspicious packet ordering before and after an attack is executed |
| `KillAuraR` | Detects attacks landing on entities outside the player's field of view |

---

### 🎒 Inventory
Detects illegal inventory manipulation during combat or other restricted states.

| Check | Description |
|-------|-------------|
| `InventoryJ` | Detects moving items in the inventory while simultaneously performing combat actions |
| `InventoryK` | Detects illegal item stack manipulation via malformed inventory click packets |

---

### 📏 Reach
Detects players hitting entities beyond the server's allowed reach distance.

| Check | Description |
|-------|-------------|
| `ReachA` | Detects attacks on entities beyond the maximum allowed reach distance |

---

### 🏗️ Scaffold
Detects automated block-placing hacks used to build bridges or towers.

| Check | Description |
|-------|-------------|
| `ScaffoldE` | Detects impossible block placement rotations used during scaffold movement |
| `ScaffoldG` | Detects blocks placed at physically impossible angles (godbridge / scaffold patterns) |

---

### 🏃 Speed
Detects players moving horizontally faster than the game allows.

| Check | Description |
|-------|-------------|
| `SpeedA` | Detects horizontal movement exceeding the maximum allowed speed |
| `SpeedB` | Detects abnormal acceleration patterns inconsistent with legitimate movement |

---

### ⏱️ Timer
Detects clients that manipulate tick rate to send more or fewer movement packets.

| Check | Description |
|-------|-------------|
| `TimerA` | Detects clients sending movement packets faster than one per tick (speed-up timer) |
| `TimerB` | Detects artificially slowed or delayed movement packets used to bypass other checks |

---

### 💨 Velocity
Detects players reducing or ignoring knockback received from attacks.

| Check | Description |
|-------|-------------|
| `VelocityC` | Detects players nullifying or significantly reducing knockback received from hits |

---

### 📡 CustomPayload
Detects abuse of plugin channel packets.

| Check | Description |
|-------|-------------|
| `CustomPayloadA` | Detects malformed or oversized plugin channel (`CustomPayload`) packets |
| `CustomPayloadB` | Detects invalid channel names or payload abuse in plugin message packets |

---

### 🔧 Manual
| Check | Description |
|-------|-------------|
| `ManualA` | Manually triggered flag — applied by staff via commands |

---
---

## 🔧 CUSTOM CHECKS (Extended / Fork)

---

### 🖱️ AutoClicker (Custom)
| Check | Description |
|-------|-------------|
| `AutoClickerK` | Detects click patterns with suspiciously consistent or machine-like intervals |

---

### 🚫 BadPackets (Custom)
| Check | Description |
|-------|-------------|
| `BadPacketsJ2` | Extended J-series check — detects additional invalid inventory interaction packets |
| `BadPacketsO2` | Extended O-series check — detects additional impossible entity use combinations |
| `BadPacketsS2` | Extended S-series check — detects additional invalid steer/vehicle packet patterns |
| `TransactionCheck` | Detects transaction packet abuse used for lag manipulation or ping spoofing |

---

### 🛸 Fly (Custom)
| Check | Description |
|-------|-------------|
| `FlyA3` | Extended A-series — detects additional vertical speed violations |
| `FlyK2` | Extended K-series — detects additional silent fly edge cases |
| `FlyO` | Detects flight via step height abuse or invalid on-ground transitions |
| `FlyO2` | Sub-check of FlyO — extended ground transition fly detection |

---

### 🎒 Inventory (Custom)
| Check | Description |
|-------|-------------|
| `InventoryA2` | Extended A-series — detects additional fast inventory manipulation patterns |
| `InventoryC2` | Extended C-series — detects rapid item movement across inventory slots |
| `InventoryF` | Detects filling or draining inventory slots faster than humanly possible |
| `InventoryL` | Detects illegal item duplication via inventory packet manipulation |

---

### ⚔️ KillAura (Custom)
| Check | Description |
|-------|-------------|
| `KillAuraH2` | Extended H-series — detects missing swing packet in more complex attack scenarios |
| `KillAuraH3` | Sub-check of H2 — refinement for edge cases with swing animation timing |
| `KillAuraO2` | Detects attacks with impossible aim angles via extended vector analysis |

---

### 🔀 Misc (Custom)
| Check | Description |
|-------|-------------|
| `MiscF` | Detects NoFall abuse — landing without taking fall damage via packet manipulation |
| `MiscH` | Detects NoSlow abuse — moving at full speed while under slowness effects (e.g. blocking, eating) |

---

### 🏗️ Scaffold (Custom)
| Check | Description |
|-------|-------------|
| `ScaffoldB` | Detects placing blocks behind and below the player at impossible speeds |
| `ScaffoldF` | Detects tower scaffold — placing blocks directly beneath while jumping at impossible rates |
| `ScaffoldH` | Detects scaffold placement without valid player rotation toward the block face |

---

### 🏃 Speed (Custom)
| Check | Description |
|-------|-------------|
| `SpeedF` | Detects speed sustained over time in ways inconsistent with potion effects or mechanics |
| `SpeedG` | Detects diagonal speed abuse exploiting combined movement axes |
| `SpeedH` | Extended speed check — detects edge cases in speed violations |
| `SpeedX` | Comprehensive speed check combining multiple horizontal movement analyses |

---

### ⏱️ Timer (Custom)
| Check | Description |
|-------|-------------|
| `TimerA2` | Extended timer check — detects more subtle tick rate manipulation patterns |

---
---

## 👑 PREMIUM CHECKS

---

### 🎯 Aim
Detects unnatural rotation patterns associated with aimbot or aim assist hacks.

| Check | Description |
|-------|-------------|
| `AimA` | Detects perfectly smooth and linear aiming inconsistent with human mouse movement |
| `AimA1` | Sub-check of AimA — extended smoothness analysis with different sensitivity thresholds |
| `AimC` | Detects aim snapping — instant angular jumps toward a target |
| `AimD` | Detects aim prediction patterns — rotations that predictively lead a moving target |
| `AimH` | Detects head-locking behavior — rotation that consistently stays locked to an entity |

---

### 🖱️ AutoClicker (Premium)
Advanced statistical detection of automated clicking.

| Check | Description |
|-------|-------------|
| `AutoClickerA` | Detects clicking at a constant CPS with minimal deviation (machine-like regularity) |
| `AutoClickerB` | Detects abnormal CPS distributions that don't match human click variability |
| `AutoClickerC` | Detects click timing patterns that repeat predictably over multiple sessions |
| `AutoClickerD` | Detects double-click abuse (butterfly/jitter clicking beyond human thresholds) |
| `AutoClickerE` | Detects drag clicking patterns inconsistent with legitimate input |
| `AutoClickerJ` | Detects click timing delta anomalies using statistical variance analysis |
| `AutoClickerO` | Detects burst click patterns with inhuman speed between individual clicks |
| `AutoClickerX` | Comprehensive autoclicker check combining timing, CPS, and entropy analysis |
| `AutoClickerX2` | Sub-check of X — extended analysis with different sampling windows |
| `AutoClickerY` | Detects macro-based clicking with near-zero deviation in click intervals |

---

### 🎒 Inventory (Premium)
| Check | Description |
|-------|-------------|
| `InventoryA` | Detects opening and closing inventory at impossible speeds to gain combat advantage |
| `InventoryB` | Detects chest-stealing patterns faster than a human can interact with a GUI |
| `InventoryC` | Detects batch item movement through inventory slots at superhuman speeds |

---

### ⚔️ KillAura (Premium)
Advanced killaura detection targeting ghost clients.

| Check | Description |
|-------|-------------|
| `KillAuraF` | Detects attacking without the player's FOV containing the target entity |
| `KillAuraK` | Detects unnatural rotation snapping before attacks using angle difference analysis |
| `KillAuraO` | Detects multi-target KillAura attacking several different entities per tick |
| `KillAuraQ` | Advanced KillAura check using packet ordering, timing, and rotation correlation |
| `KillAuraQ2` | Sub-check of Q — extended packet correlation analysis |
| `KillAuraQ3` | Sub-check of Q — detects ghost client KillAura with lower CPS |

---

### 📏 Reach (Premium)
| Check | Description |
|-------|-------------|
| `ReachB` | Detects reach violations with precision compensation for ping and server lag |
| `ReachC` | Detects server-side reach violations using entity interpolation data |

---

### 🏗️ Scaffold (Premium)
| Check | Description |
|-------|-------------|
| `ScaffoldA` | Detects scaffold bridging with invalid pitch angles (looking up while placing below) |
| `ScaffoldD` | Detects scaffold placement with no valid crosshair intersection on any block face |

---

### 🏃 Speed (Premium)
| Check | Description |
|-------|-------------|
| `SpeedE` | Detects speed violations with full awareness of server-side potion effects and attributes |

---

### 💨 Velocity (Premium)
Advanced knockback detection targeting anti-KB ghost clients.

| Check | Description |
|-------|-------------|
| `VelocityA` | Detects players reducing horizontal knockback below expected thresholds |
| `VelocityB` | Detects players reducing vertical knockback (jump-canceling hits) |
| `VelocityD` | Detects selective velocity ignoring — only nullifying knockback in specific directions |
| `VelocityE` | Detects advanced anti-KB that partially reduces velocity over multiple ticks |

---

*All check descriptions are based on behavioral analysis of the Verus anticheat system.*
