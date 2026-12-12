# HOLLOWDEEP — Level Design

| Field | Value |
|---|---|
| Version | 1.0 |
| Scope | Sump House hub and The Floodworks vertical slice |
| Engine targets | Unity 6 prototype, Roblox launch |
| Room count | 10 main-path rooms plus 2 branches (8 + 2 in Short Contract) |

---

## 1. Level design goals

1. **Every room is a decision.** Light, noise, route, loot, hiding, or tether. A room with no decision is a corridor and must be short.
2. **The route home is always legible.** The tether, the water flow, and the lift light give direction without a minimap.
3. **Darkness is shaped.** Players can see silhouettes and exits in near-darkness. Pure black is reserved for hiding and the Lank.
4. **No dead ends without a reward.** Every branch ends in loot, lore, a shortcut, or a safe tether point.
5. **Two ways through most rooms.** A loud, lit route and a quiet, dark route. Both must be viable.
6. **The monster needs doors, corners, and verticals.** No long empty halls where players can see it coming for 20 seconds. No rooms with one exit and no cover.

---

## 2. Metrics

| Element | Size | Notes |
|---|---|---|
| Main corridor width | 2.4–3.2 m | Two players can pass |
| Side corridor width | 1.6–2.0 m | One player, tense |
| Room ceiling (normal) | 3.2 m | Industrial |
| Room ceiling (hall) | 6–8 m | Pumps, verticality |
| Door width | 1.2 m | The Lank folds to fit |
| Door height | 2.2 m | Human scale |
| Water depth (ankle) | 0.12 m | Splash noise |
| Water depth (waist) | 0.9 m | Slow, loud |
| Catwalk height | 2.4 m | Safe from water, loud metal |
| Ladder spacing | 0.3 m | Climbable in both engines |
| Hiding spot spacing | 8–12 m | At least 2 per combat room |
| Lamp recharge coil | 1 per 3 rooms | Amber coil on the wall |
| Oil can | 1 per 2 rooms | Visible but not glowing |
| Landmark | 1 per run | A unique silhouette players remember |

**Roblox conversion:** 1 m = 3.57 studs is awkward. Build in **studs**: 1 m ≈ 3.5 studs. Use 3.5× all metrics. Corridor 8–11 studs, door 4.2 studs wide, ceiling 11 studs, tall hall 21–28 studs.

---

## 3. Room grammar

Each run is a graph, not a straight line.

```mermaid
flowchart LR
    A[Entry Lock] --> B[Service Corridor]
    B --> C[Flooded Hall]
    C --> D[Objective Room 1]
    C --> E[Side Branch]
    E --> F[Secret / Loot]
    D --> G[Junction]
    G --> H[Objective Room 2]
    G --> I[Safe Room / Recharge]
    H --> J[Objective Room 3]
    J --> K[Lift Exit]
    F -.shortcut.-> K
```

### 3.1 Rules

1. **Main path:** 8 rooms from entry to exit. Two additional branch rooms.
2. **Branches:** one loot branch, one secret branch. The secret is found by a visual clue (a draft, a chalk mark, a missing wall panel).
3. **Loop:** the secret branch may reconnect to the main path near the exit. This rewards exploration with time.
4. **Objectives:** placed in the three objective rooms. Never two objectives in the same room.
5. **Safe room:** one room has no monster spawn, a lamp recharge coil, and an oil can. It is a breath, not a fortress.
6. **Landmark:** one room has a unique feature visible from two rooms away: the two dead pumps over a black well, a resin seep, a wall of speaking tubes.
7. **Dead ends:** at most one, and it must contain loot or lore.
8. **No room repeats in a run.** Each room type can appear once, except corridors.

### 3.2 Generation algorithm (both engines)

1. Create a 2D grid of 10×10 cells.
2. Place the entry at a random edge cell.
3. Place the exit at the farthest edge cell by Manhattan distance.
4. Build a main path with 8 rooms using a random walk that always moves away from the entry.
5. Add 2 branch rooms from main-path cells, at least 2 cells apart.
6. Mark one branch as loot, one as secret.
7. Assign room types by table, with constraints (no two pump rooms, breaker room before lift, etc.).
8. Place doors at cell edges. Remove doors that lead nowhere.
9. Place objectives, hiding spots, oil, flares, tether points, and vents.
10. Validate: path exists, all objectives reachable, at least 2 hiding spots per combat room, one safe room, one secret.
11. If validation fails, regenerate with a new seed. Log failures for tuning.

**Seeded runs:** the server (Roblox) or game manager (Unity) owns the seed. The same seed produces the same layout. This enables debugging, daily contracts, and replay.

The full generator is `19_GENERATION_SYSTEM.md`: slot grammar, card weights, branch rules, doors, dressing, Director, flood coupling, validation and worked seeds. The room cards it draws from are in `18_ROOM_BIBLE.md`.

---

## 4. Room kit

### 4.1 Room types

| Type | Size (m) | Purpose | Features | Hazards | Hiding |
|---|---|---|---|---|---|
| **Entry Lock** | 6×8 | Spawn, tether anchor | Lift cage, oil, chalk wall, safe | None | None |
| **Service Corridor** | 3×12 | Connector, tension | Pipes, flickering lamp, one door | Silt | 1 locker |
| **Flooded Hall** | 10×14 | Branch hub, landmark | Pillars, catwalk, deep water | Water noise, Drowned | 3 spots |
| **Pump Room** | 12×12 | Pump objective | Two levels, valve wheel, gauge | Water, loud valve | 2 spots |
| **Breaker Room** | 8×8 | Power objective | Breaker panel, sparks, cables | Electric arc, loud | 2 spots |
| **Drowned Bunks** | 9×10 | Loot, lore | Bunk beds, lockers, mugs | Tight route, creaky floor | 4 lockers |
| **Resin Gallery** | 10×14 | Survey, loot | Amber growths, vertical ledges | Spores, light burst | 2 spots |
| **Choir Shaft** | 8×16 | Story, hazard | Vertical shaft, speaking tubes, rope | Voice mimic, scream | 1 alcove |
| **Sump Crossing** | 12×8 | Set piece | Narrow bridge over black water | Fall, Drowned | None, keep short |
| **Junction** | 8×8 | Safe room | Dry island, tether coil, oil, chalk map | None | None |
| **Bell Alcove** | 6×8 | Optional hazard | Bell shrine, clapper rope, crate | Ring (40 m noise) | 1 crate |
| **Lift Exit** | 8×8 | Extraction | Cage, console, red lamp | Final hold | 1 locker |
| **The Wick** | 12×20 | Finale | Filament shaft, lamp below, valve | None (the choice) | 1 ledge |

Each room has a full dossier in `18_ROOM_BIBLE.md`: entry read, layout, timed beats, the presence in frame, the rule, three variants, failure and art.

### 4.2 Floodworks slice layout (example seed)

```text
          [Secret: Resin Nook]
                 |
[Entry Lock]--[Service Corridor]--[Flooded Hall]--[Pump Room]
                                      |                 |
                                      |           [Breaker Room]
                                      |                 |
                                 [Drowned Bunks]--[Junction]
                                                       |
                                                 [Sump Crossing]
                                                       |
                                                  [Lift Exit]
```

- **Objectives:** Pump Room (valve), Breaker Room (2 breakers), Drowned Bunks (1 diver tag).
- **Optional:** Resin Nook (survey anomaly) behind a loose panel in the Flooded Hall.
- **Safe room:** Junction. Lamp recharge coil and oil.
- **Landmark:** the two dead pumps over a black well in the Hall, visible from the corridor and the pump room.
- **Tether anchor:** Entry Lock. 55m is enough to reach the Pump Room but not the secret.

### 4.3 Room dressing checklist

Each room needs:

- [ ] A clear silhouette at the entrance (what is this room for?)
- [ ] One warm practical light and one broken light
- [ ] A water level that communicates the flood stage
- [ ] Two exits or one exit plus a hiding spot
- [ ] One piece of environmental story (mug, boot, form, chalk)
- [ ] One presence in frame: a hand, a shape, a mark, or the Lank
- [ ] One sound source (drip, pump, radio, pipe)
- [ ] One reason to turn off the lamp (a red-safe clue or a dark route)
- [ ] One reason to turn on the lamp (a valve, a clue, a loot glint)
- [ ] No unlit pure-black surfaces within 2m of a walk path (players must see edges)
- [ ] A visible tether route or a cable coil

---

## 5. The Sump House (hub)

### 5.1 Layout

```text
      NORTH (storm shutters, rain)
  +------------------------------------------+
  |  CODEX WALL      DIVE BOARD    MARN      |
  |  [notes]         [3 cards]     [cage]    |
  |                                          |
  |  LOCKERS   [ map table ]      RADIO BAR  |
  |                                          |
  |               [ CAGE LIFT ]              |
  |                red lamp                  |
  +------------------------------------------+
      SOUTH (stairs down to flooded floor)
```

### 5.2 Stations

| Station | Position | Interaction | Purpose |
|---|---|---|---|
| Spawn | South stairs | Walk in | Arrival; view of the whole hub |
| Dive board | North wall | Interact with a card | Contract select |
| Marn's cage | North-east | Interact with shelf items | Shop, loadout |
| Lockers | West wall | Interact | Cosmetics, loadout, mirror |
| Codex wall | North-west | Interact with notes | Lore, Field Notes |
| Map table | Centre | Look / interact | Shows discovered rooms, seed, flood forecast |
| Radio bar | East | Sit / interact | Social, music, Marn stories |
| Cage lift | Centre-south | Stand inside + interact | Start run, queue |
| Chalk wall | South | Look | Last 10 runs, deaths, names |

### 5.3 Hub rules

- No full-screen menus. Contract select, shop, and loadout use in-world panels and prompts.
- The lift is the only way to start. All players must stand inside. A 5-second countdown starts when the last player enters.
- The hub is safe. The Lank cannot enter. No weapons, no damage, no flood.
- The hub changes with progression: new notes appear, shelves fill, the radio gets new songs, the chalk wall updates.
- The hub is small enough to cross in 15 seconds. Players should never be bored waiting.

### 5.4 Hub metrics

| Element | Size |
|---|---|
| Room | 18×14 m |
| Ceiling | 5 m |
| Lower floor water | 0.4 m |
| Lift cage | 3×3×3 m |
| Shop cage | 3×2×2.5 m |
| Dive board | 3×2 m |
| Max players | 4 (Roblox), 1 (Unity) |

---

## 6. Pacing

### 6.1 First 5 minutes

| Time | Beat | What the player feels |
|---|---|---|
| 0:00 | Lift descent, red light, water | Arrival, no threat |
| 0:30 | Entry Lock, tether clip, oil can | Safety, curiosity |
| 1:30 | First corridor, distant creak | First tell, no danger |
| 2:30 | First objective, noise | Agency, consequence |
| 3:30 | First listen pose, lamp flicker | Fear, learning |
| 4:30 | First pass (no attack) | Relief, respect |
| 5:00 | First hunt or second objective | Mastery test |

### 6.2 Full run rhythm

```text
Calm -> Tell -> Work -> Listen -> Pass/Hunt -> Relief -> Deeper -> Hunt -> Extraction
```

- Never two hunts without a 60-second breather.
- Every objective makes noise and raises intensity.
- The safe room resets intensity by 30.
- The final hold is always a scripted approach, not a random hunt.

### 6.3 Death fairness

A player should be able to answer these questions after a death:

1. What did I do that made noise or light?
2. Where could I have hidden?
3. What was the tell I missed?

If the answer to all three is "nothing", the Director failed. Log it and fix the spawn.

---

## 7. Lighting per room

| Room | Key light | Fill | Special |
|---|---|---|---|
| Entry Lock | Red cage lamp (steady) | Cold shaft from above | Safe, warm red |
| Service Corridor | One flickering sodium tube | None | Long shadows |
| Flooded Hall | Two hanging industrial lamps | Water bounce | Pump silhouette |
| Pump Room | Amber work lamp on the valve | Gauge glow | Sparks when valve turns |
| Breaker Room | Emergency green | Arc flash | High contrast, loud |
| Drowned Bunks | One bare bulb | Moonlight through a grate | Personal effects lit |
| Resin Gallery | Resin amber (self-lit) | Warm water bounce | Beautiful, wrong |
| Choir Shaft | No key light | Amber glow in the speaking tubes | Vertical, disorienting |
| Sump Crossing | One red lamp at the far end | None | Pure black water |
| Lift Exit | Red cage lamp | Console green | Final hold |

**General rules:**
- One warm light per room. The player should be able to find it.
- Dark areas still have a 0.02 ambient so silhouettes read.
- Fog density rises with flood level.
- Lights flicker when the Lank is within 14m, but not all at once. A wave from the nearest light outward.
- No strobing above 3 Hz. Photosensitivity option reduces flicker.

---

## 8. Hiding and tether placement

- **Hiding spots:** lockers, under bunks, in silt, behind pump housings, in wall alcoves.
- Place hiding spots with sightlines to the room's main threat. The player should see the Lank pass.
- Do not place a hiding spot within 2m of an objective. The player must choose.
- Lamp recharge coils: amber coils on walls, waist height, with a soft pulse. They refill the lamp, not the cable. They are safe but make a 6m hum.
- Tether route: the cable should be visible along the floor, in doorframes, and around corners. It is a map and a liability.
- Cut points: the cable can be cut by the Lank at a grab. A repair kit fixes it in 4 seconds.

---

## 9. Level validation checklist

Before a layout ships:

- [ ] Main path connects entry to exit.
- [ ] All objectives reachable.
- [ ] Two hiding spots per combat room.
- [ ] One safe room with recharge and oil.
- [ ] One secret with a visual clue.
- [ ] One landmark visible from two rooms.
- [ ] No unlit edge within 2m of a walk path.
- [ ] No dead end without loot.
- [ ] Tether can reach the second objective but not the secret.
- [ ] Flood reaches waist by minute 12 on default.
- [ ] The Lank has at least two vent entry points per combat room.
- [ ] A player can cross the room in under 8 seconds.
- [ ] No spawn point in the player's initial view.
- [ ] The lift is visible or audible from the final junction.

---

## 10. Level production order

| Step | Deliverable | Engine |
|---|---|---|
| 1 | Greybox hub and 10 rooms with metrics | Unity |
| 2 | Same layout in Roblox studs | Roblox |
| 3 | Lamp/tether/noise test | Both |
| 4 | Lank path and vent test | Both |
| 5 | Objective placement pass | Both |
| 6 | Art pass: props, decals, lights | Both |
| 7 | Audio pass: reverb zones, drips, hum | Both |
| 8 | Playtest 5 users, fix top 5 issues | Both |
| 9 | Performance pass | Both |
| 10 | Final lighting and colour grade | Both |

The Unity greybox is the source of truth for metrics. The Roblox layout is rebuilt in studs, not imported, so it can use Roblox materials and performance rules.
