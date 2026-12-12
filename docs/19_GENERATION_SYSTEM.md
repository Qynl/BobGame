# HOLLOWDEEP — Generation System

| Field | Value |
|---|---|
| Version | 1.0 |
| Date | 12 December 2026 |
| Scope | How a contract is built: graph, room cards, variants, dressing, entities, flood, seeds |
| Input | `18_ROOM_BIBLE.md` (14 cards), `04_LEVEL_DESIGN.md` (metrics) |
| Output | A deterministic, validated contract for Unity and Roblox |
| Status | Design complete. No code yet. |

> **One sentence:** the seed builds a graph, the graph picks room cards, the cards pick variants, and the Director decides what is awake.

---

## 1. Goals and non-goals

**Goals.**

1. Two runs of the same contract feel like different places.
2. Every seed is valid. No unreachable objective, no dead end without a reward, no safe room next to the exit.
3. A player can learn the rules once and use them in every layout.
4. The seed is shareable, replayable and debuggable.
5. Roblox and Unity can produce the same abstract layout from the same seed, even with different geometry.

**Non-goals.**

1. No infinite or open world. A contract is a closed graph of 10 main-path rooms plus 2 branches.
2. No procedural creature anatomy, no procedural scares without an authored beat.
3. No runtime layout changes after the lift doors close.
4. No "everything random" difficulty. Difficulty is a visible contract mutator.

---

## 2. Vocabulary

| Word | Meaning |
|---|---|
| **Contract** | One run: a seed, a stratum, an objective chain, a mutator set. |
| **Seed** | A short string that fixes every random choice in the run. |
| **Graph** | The abstract room map: nodes, edges, doors, depth. |
| **Card** | A room from the room bible (R01–R14). |
| **Slot** | A position on the main path with a pool of legal cards. |
| **Variant** | A legal version of a card (A, B, C). |
| **Module** | A connector or secret piece that is not a full card (corridor bend, ladder, hidden panel). |
| **Branch** | A side room off the main path: one loot, one secret. |
| **Dressing** | Props, lights, sound, water and story objects placed inside a card. |
| **Director** | The system that schedules passes, hunts, support entities and rest. |

---

## 3. The four layers

Each layer has its own derived seed. A layer never reads the raw seed directly.

```text
seed string
   |
   +-- contract seed  -> stratum, mutators, objective chain
         |
         +-- graph seed    -> nodes, edges, depth, branch points
               |
               +-- card seed  -> card draw, variant draw
                     |
                     +-- dressing seed -> props, lights, hides, story
                           |
                           +-- director seed -> entity schedule
```

**Rule:** a layer may constrain a lower layer, never the reverse. The graph cannot move the safe room because the dressing wanted a window.

**Determinism:** the same seed string and the same content version produce the same graph, cards, variants, dressing and schedule. A content version bump may change layouts; the seed string includes the version tag so old seeds can be replayed on the old build.

---

## 4. Data model

### 4.1 Room card

```json
{
  "id": "R03",
  "name": "Flooded Hall",
  "role": "landmark",
  "tags": ["hub", "water", "landmark", "vertical", "branchable"],
  "size": [10, 14, 7],
  "slots": ["S2", "BRANCH_LOOT"],
  "water": {"start": 0.9, "stage70": 1.1, "stage90": 1.3},
  "flood_factor": 1.0,
  "hiding": 3,
  "exits": [2, 4],
  "objective_types": [],
  "entity_budget": {"lank": 1, "drowned": 1, "bellkeeper": 0},
  "variant_weights": {"A": 0.6, "B": 0.3, "C": 0.1},
  "landmark": true,
  "art": "assets/rooms/pump-hall.jpg"
}
```

### 4.2 Slot

```json
{
  "id": "S3",
  "name": "Objective A",
  "index": 3,
  "pool": ["R04", "R05"],
  "weights": {"R04": 0.55, "R05": 0.45},
  "required": true,
  "constraints": ["not_same_as:S7", "objective_here:true"]
}
```

### 4.3 Contract

```json
{
  "seed": "HD-1-RESTORE-4K7Q2",
  "version": "1.4",
  "stratum": 1,
  "contract_type": "restore",
  "mutators": [],
  "objectives": ["power", "pump", "salvage"],
  "main_path": ["R01", "R02", "R03", "R04", "R09", "R10", "R11", "R05", "R06", "R13"],
  "branches": [
    {"from": "S2", "room": "R07", "kind": "loot"},
    {"from": "S6", "room": "R15", "kind": "secret"}
  ],
  "variants": {"R02": "A", "R03": "B", "R06": "A", "R10": "A"},
  "valid": true,
  "layout_hash": "7f3a91c2"
}
```

### 4.4 Where the data lives

These are the planned paths for the M1 build. They do not exist in this planning package yet.

- `data/room_cards.json` — 14 cards plus modules.
- `data/contracts.json` — contract types, objective chains, mutators.
- `data/slot_tables.json` — slot pools and weights per stratum.
- `data/director.json` — thresholds, budgets, cooldowns.
- `data/validate.json` — hard rules and soft scores.

The files are content, not code. A designer can tune a run without a rebuild.

---

## 5. Contract grammar

A contract is **10 main-path rooms plus 2 branches**. The main path always opens with the Entry Lock and closes with the Lift Exit.

| Slot | Index | Name | Pool | Fixed? |
|---|---|---|---|---|
| S0 | 0 | Entry | R01 Entry Lock | Yes |
| S1 | 1 | Threshold | R02 Service Corridor | Yes |
| S2 | 2 | Landmark | R03 Flooded Hall | Yes |
| S3 | 3 | Objective A | R04 Pump Room, R05 Breaker Room | No |
| S4 | 4 | Pressure | R09 Sump Crossing, R12 Vent Crawl | No |
| S5 | 5 | Safe | R10 Junction | Yes |
| S6 | 6 | Hazard | R08 Choir Shaft, R11 Bell Alcove, R07 Resin Gallery | No |
| S7 | 7 | Objective B | R05, R06, R07 | No |
| S8 | 8 | Objective C | R04, R06, R07 | No |
| S9 | 9 | Exit | R13 Lift Exit | Yes |

**Branches.** One loot branch and one secret branch, attached to two different nodes from S2, S4 or S6. A branch is one module plus a connector: **B1 Loot Cache** (4×4 m: crates, oil, one diver tag, no hide) and **B2 Resin Nook** (6×6 m: resin, one Field Note, one Bloom; hidden panel). The loot branch is visible from the main path. The secret branch is not. Branch modules are not room cards and have no art in this package.

**Deck rule.** Each card is drawn without replacement from the pool. No card appears twice in one contract, including branches. Connectors that repeat in a layout are modules, not cards.

**No-repeat rule.** A named card appears at most once in one contract. Branch modules B1 and B2 are fixed and are not drawn from the card pool.

**Distance rule.** No branch may attach to S0, S1 or S9. A branch must add 30–90 seconds, never 4 minutes.

---

## 6. Objectives

### 6.1 Types

| Type | Interaction | Noise | Time | Reward | Legal rooms |
|---|---|---|---|---|---|
| **Power** | Flip 3 breakers in order | 25 m each | 60–90 s | 30 Dross | R05 |
| **Pump** | Turn 3 valves | 18 m each | 75–100 s | 30 Dross, −12 flood | R04 |
| **Salvage** | Carry a tag or crate to the lift | 10 m while carrying | 90–150 s | 20 per item | R06, R07, R03 (Deep only) |
| **Survey** | Photograph 3–4 anomalies | 20 m flash each | 60–90 s | 25 Dross, Research | R07, R08, R03 (Deep only) |
| **Rescue** | Cut a lost tether | 12 m | 40 s | 35 Dross, lore | R06 |

R03 hosts the fourth objective on a Deep contract only. It is not in the S3, S7 or S8 pools.

### 6.2 Chain rules

1. A contract has **three objectives**. A Deep contract adds a fourth at S2 (the landmark). The tutorial contract has two and one free pass.
2. The tutorial contract is always **Power + Pump**, and stops there: it teaches the loud room and the water clock.
3. No two objectives share a room. `18_ROOM_BIBLE.md` gives each card one objective role.
4. The chain order follows the main path: S3, then S7, then S8. The player may do them in any order if the route loops, but the chain text follows the path.
5. Objective A (S3) is within 55 m of the tether anchor along the cable path. Objectives B and C are beyond the cable, so the team must unclip and live on oil and recharge coils. The secret is always beyond the cable too. This makes the tether a real limit, not a decoration.
6. An objective cannot spawn behind a door that needs another objective to open. (No key chains in a 15-minute run.)
7. Every objective is visible from its room entrance, or marked by sound.
8. Every objective makes noise. There is no silent objective.

### 6.3 Contract types

| Type | Objectives | Twist | Payout |
|---|---|---|---|
| **Restore** | Power, Pump, Salvage | Standard. Teaches the loop. | ×1.0 |
| **Salvage** | Salvage ×2, Survey | More loot, more weight, slower route | ×1.15 |
| **Survey** | Survey, Salvage, Power | White flashes, Bloom risk | ×1.2 |
| **Rescue** | Rescue, Pump, Power | A lost crew; one extra body in the water | ×1.3 |
| **Deep** | Four objectives: the chain plus one at the landmark | Longer path, one safe room, flood +15% | ×1.5 |

The contract type is chosen before the seed is shown. The player sees the type on the dive board card.

---

## 7. Graph generation

### 7.1 Grid

- 10×10 cells. One cell = one room footprint band, not a fixed size.
- Entry on a random edge cell.
- Exit on the farthest edge cell by Manhattan distance, with a minimum of 8 cells.
- Depth increases by 1 per cell of distance from the entry, so the graph is a descent, not a spiral.

### 7.2 Main path

```text
place entry at a random edge cell
place exit at the farthest edge cell
path = [entry]
while length(path) < 10:
    candidates = neighbours of path.last that are empty and not adjacent to path
    prefer candidates that increase distance from entry
    if no candidate: backtrack one node and try again
    add candidate
connect path in order
```

**Path rules.**

1. Every step moves away from the entry or keeps the distance equal (a landing, never a climb).
2. No three cells in a straight line longer than 2 cells. The graph must turn.
3. No cell touches the path at more than two points unless it is an intentional loop.
4. The path may not touch the exit before the last node.

### 7.3 Branches

1. Pick 2 different nodes from S2, S4, S6 (never S0, S1, S5, S9).
2. Branch 1 is the **B1 Loot Cache** module at depth +0.5 on a free neighbour cell. It holds crates, oil and one diver tag.
3. Branch 2 is the **B2 Resin Nook** module at depth +1, behind a hidden connector. It holds resin, one Field Note and one Bloom.
4. The secret branch must not be visible from the main path. Its door is a wall panel, a grate, or a chalk mark.
5. The loot branch may reconnect to the main path at S7–S8. This creates a shortcut, not a second exit.
6. Branch modules are rooms for validation. They count in the 2-branch total and in the room count for the run.

### 7.4 Loops

- At most one loop per contract.
- A loop is made by connecting the loot branch back to a later main-path node, or by connecting two main-path nodes that are 2 cells apart.
- A loop must add a route choice, not a shorter path to the exit. If the loop cuts more than 20% of the main path, reject it.

### 7.5 Depth and verticality

| Depth band | Rooms | Vertical rule |
|---|---|---|
| 0–2 | Entry, corridor, hall | 0–1 ladder, no drop |
| 3–5 | Objectives, safe | 1 catwalk or 1 ladder |
| 6–8 | Hazard, final objective | 1 drop (max 2.4 m), 1 climb |
| 9 | Exit | Lift shaft, no fall |

A drop is a one-way route. A climb is a two-way route. Every drop has a way back that is longer.

### 7.6 Doors

| Door | Open time | Noise | Use |
|---|---|---|---|
| **Fire door** | 0.5 s | 8 m | Default |
| **Blast door** | 3 s, wheel | 12 m | Entry, exit, objective rooms |
| **Watertight door** | 6 s, crank | 15 m | Flood boundary |
| **Vent hatch** | 1 s, crawl | 5 m | Shortcut, Lank route |
| **Collapsed door** | One-way squeeze | 10 m | Loop, no return |
| **Hidden panel** | 2 s | 4 m | Secret branch |

**Door rules.**

1. Every door leads somewhere. A door that leads nowhere is a bug.
2. A door is never placed in the player's spawn view.
3. The Lank opens doors. It does not break them. A closed door buys 2 seconds, not safety.
4. Two doors in a row with nothing between them are forbidden. Remove one.
5. No door within 3 m of a hiding spot, or the hide is a trap with no escape.

---

## 8. Card draw

### 8.1 Algorithm

```text
for slot in [S1..S8]:
    pool = cards legal for slot, stratum and contract type
    remove cards already used on the main path
    remove cards that break a hard constraint
    bag = []
    for card in pool:
        w = base weight * contract modifier * variety modifier
        add card to bag round(w * 100) times
    shuffle(bag, rng)
    card = pop(bag)
    assign card to slot
validate main path
```

### 8.2 Variety modifier

The draw is not uniform. The bag is the weighted draw: a card with weight 0.55 enters the bag 55 times, a card with weight 1.0 enters 100 times. The bag is shuffled and one ticket is drawn. Over 4–5 runs the bag exposes the whole Floodworks set.

### 8.3 Weights (Floodworks)

| Card | Slot | Weight | Note |
|---|---|---|---|
| R02 Service Corridor | S1 | 1.0 | Fixed |
| R03 Flooded Hall | S2 | 1.0 | Landmark, fixed |
| R09 Sump Crossing | S4 | 0.5 | Set piece |
| R04 Pump Room | S3, S8 | 0.55 | Objective |
| R05 Breaker Room | S3, S7 | 0.45 | Objective |
| R12 Vent Crawl | S4 | 0.5 | Connector |
| R10 Junction | S5 | 1.0 | Fixed |
| R08 Choir Shaft | S6 | 0.25 | Rare |
| R11 Bell Alcove | S6 | 0.45 | Hazard |
| R07 Resin Gallery | S6, S7, S8 | 0.3 | Beautiful |
| R06 Drowned Bunks | S7, S8 | 0.7 | Loot |

### 8.4 Hard constraints

1. No two objectives in one room.
2. No two cards with the `landmark` tag in one contract.
3. The safe room is always S5, never adjacent to the exit.
4. The secret branch is never attached to the safe room.
5. No two variants of type C (dark, flooded, dead) in a row.
6. The first run of a new player uses all variant A cards.
7. At least one card in the main path must have a `water` tag and at least one must have a `vertical` tag.
8. At least one card must have two hiding spots within 10 m of the main route.

---

## 9. Variants

Each card has three variants (see `18_ROOM_BIBLE.md` §5). The variant is drawn after the card, weighted 60/30/10, then checked against the run rules.

**Variant effects.**

| Effect | A | B | C |
|---|---|---|---|
| Water | start | +0.3 m | +0.6 m |
| Light | one practical | one dead | all dead |
| Route | default | one route blocked | one route removed |
| Hiding | default | −1 spot | −2 spots, +distance |
| Presence | default | alternate presence | no presence, worse |

**Rule:** a variant may remove a route or a hiding spot, but never both. If it removes both, reject it and redraw.

---

## 10. Dressing

### 10.1 Slots

Every card has dressing slots, filled in this order:

1. Objectives and interaction points.
2. Hiding spots.
3. Light sources.
4. Route props (catwalk, ladder, bridge, door).
5. Threat props (vent, ceiling gap, water ring, fibre).
6. Story object (one).
7. Life props (three).
8. Sound source.
9. Water depth marker and flow.
10. Decals (chalk, rust, fibre, handprints).

### 10.2 Budget

| Slot type | Min | Max |
|---|---|---|
| Light sources | 1 | 2 |
| Sound sources | 1 | 2 |
| Hiding spots | 2 (combat) | 4 |
| Objects of interest | 3 | 6 |
| Threat props | 1 | 3 |
| Story object | 1 | 1 |
| Decals | 4 | 12 |

### 10.3 Placement rules

- Props never block a walk path.
- A hiding spot never faces a light source directly; the player must be able to see out without being rim-lit.
- The story object is lit by a practical, not by the player's lamp, or it is hidden until the player chooses to look.
- Threat props are placed on the route the player will take, not in a corner.
- Chalk marks are placed by previous divers at decision points: arrows, crosses, tally, a mouth with a line through it.
- Fibre decals appear on doorframes and ladders 1–2 rooms after the Lank has passed. They are a trail, not a hint.

### 10.4 The dressing seed

The dressing seed picks from per-card prop tables. It does not invent objects. A card with no dressing table cannot be drawn. Art is a look target, not a requirement: the greybox uses primitives and the dressing table.

### 10.5 Water

| Flood stage | Global value | Local depth | Effect |
|---|---|---|---|
| Dry | 0–39 | 0.0–0.3 m | Normal |
| Ankle | 40–69 | 0.3–0.6 m | Steps 50% louder |
| Waist | 70–89 | 0.6–1.1 m | −25% speed, no crouch-sprint |
| Neck | 90–99 | 1.1–1.5 m | Low rooms close, extraction warning |
| Drowned | 100 | — | Run fails |

The local depth is `clamp(card.start + global * card.flood_factor, 0, card.ceiling - 1.2)`. Low rooms fill first, which is why the player should do the pump objective.

---

## 11. The Director

### 11.1 Intensity

The Director tracks one number per team, 0–100.

```text
every 1 second:
O = objectives completed in this second   (0 or 1)
L = loot picked up in this second          (0 or 1)
S = support entity events in this second   (0 or 1)
H = seconds hidden in the last 10 / 10     (0.0-1.0)
D = 1 if every living player is doused and still, else 0
R = 1 if the team is in the safe room, else 0

I = clamp(I + 0.09 + 7*O + 3*L + 5*S - 25*H - 15*D - 10*R, 0, 100)
```

Units: the base term is 0.09 per second. The event terms apply once, in the second the event happens. Evaluate once per second, not per frame.

`doused` is 1 when every living player has the lamp off and is not moving. `hiding_fraction` is the fraction of the last 10 seconds spent in a hiding spot.

### 11.2 Bands

| Intensity | Band | What happens |
|---|---|---|
| 0–24 | Calm | Lank is distant. Ambient only. |
| 25–44 | Tell | Distant pass, a creak, one lamp flickers. No grab. |
| 45–64 | Pass | Close pass, visible for 1–2 s. It does not attack. |
| 65–84 | Hunt | One hunt. Max 2 per 5 minutes. |
| 85–100 | Close | Scripted approach, final hold, or forced retreat. |

### 11.3 Hard rules

1. Grace period: 45 seconds at run start, or 12 m from the entry.
2. Minimum spawn distance: 25 m, never in the view cone.
3. Minimum time between hunts: 60 seconds.
4. Maximum hunts per 5 minutes: 2.
5. If a player is grabbed twice in 2 minutes, ease off for 90 seconds.
6. Safe room: no spawn, no grab, no support entity.
7. Final hold: one scripted approach, never a random hunt.
8. If the team is dead except one player, that player gets one free pass before the final hunt.
9. If players are idle 90 seconds, send a distant pass, not a kill.
10. The Director never spawns the Lank in the room the players are looking at from the doorway.

### 11.4 Threat budget by index

| Main path index | Lank access | Support entity | Notes |
|---|---|---|---|
| 0 Entry | No | No | Safe |
| 1 Threshold | Pass only | No | First proof |
| 2 Landmark | Pass or investigate | 1 | Landmark read |
| 3 Objective A | Hunt allowed | 0–1 | First real hunt |
| 4 Pressure | Hunt allowed | 1 | Short room |
| 5 Safe | No | No | Breath |
| 6 Hazard | Hunt + 1 | 1 | Worst room |
| 7 Objective B | Hunt allowed | 0–1 | Second objective |
| 8 Objective C | Hunt + 1 | 0–1 | Peak |
| 9 Exit | Scripted | No | Final hold |

### 11.5 Support entity schedule

| Entity | Room rule | Cooldown |
|---|---|---|
| Drowned | Water room, not the safe room | 1 per 3 rooms |
| Bellkeeper | Junction-adjacent, not before index 3 | 40 s ring |
| Choir | Choir Shaft only, or secret room | 1 per run |
| Silt Fry | Shallow water, never with Bellkeeper | 15 s scatter |
| Bloom | Resin room only | 10 min regrow |

**Stack rule:** no more than two support entities active in one room. A room with a Drowned does not also get a Bellkeeper.

---

## 12. Flood and time

### 12.1 Rise

- Base rise: 0.09 per second.
- 100 flood in about 18.5 minutes.
- At 80 (about 14.8 minutes) the run is in its last third.
- Pump objective: each valve removes 4 flood, 12 total.
- Optional loot: +5 flood (the deeper route costs time, not water).

### 12.2 Room closing

At stage 90, rooms whose `floor` is at the lowest depth close. A closing room does three things:

1. Water covers the walking route.
2. The exit becomes a swim or a ladder.
3. The Director sends one last pass, not a hunt.

This is a route problem, not a kill. The player should feel the map shrinking, not the game cheating.

### 12.3 Run length target

| Time | Flood | Beat |
|---|---|---|
| 0:00 | 0 | Entry |
| 2:00 | 11 | First objective |
| 5:00 | 27 | First hunt |
| 8:00 | 43 | Safe room |
| 11:00 | 59 | Second objective |
| 14:00 | 76 | Peak |
| 16:00 | 86 | Extraction |
| 18:00 | 97 | Drowned if still inside |

Tuning target: 12–18 minutes, 60% of runs finish between 13 and 17 minutes.

---

## 13. Seeds and contracts

### 13.1 Seed format

```text
HD-<stratum>-<contract>-<base32:5>
Example: HD-1-RESTORE-4K7Q2
```

- Stratum: 1–6.
- Contract: RESTORE, SALVAGE, SURVEY, RESCUE, DEEP.
- Base32: Crockford alphabet, no I, L, O, U.

### 13.2 Derivation

```text
h0 = fnv1a64(seed_string + "|" + content_version)
graph_seed     = splitmix64(h0 + 1)
card_seed      = splitmix64(h0 + 2)
variant_seed   = splitmix64(h0 + 3)
dressing_seed  = splitmix64(h0 + 4)
director_seed  = splitmix64(h0 + 5)
```

Each layer uses its own RNG stream. Adding a prop cannot change the graph.

### 13.3 Daily contracts

- One daily seed per stratum, generated at 00:00 UTC from the date and a server salt.
- All players get the same layout for 24 hours.
- The dive board shows the seed string and a 4-character check code.
- Daily contracts pay +25% Dross and one Research.

### 13.4 Sharing and replay

- The seed string is printed on the lift console and on the payout screen.
- A player can enter a seed at the dive board (unlocked at Renown 3).
- The layout hash (`layout_hash`) is a short hash of the abstract graph and card list. It is used to report bugs: "seed, hash, room, time".
- A replay runs the same seed and the same content version. If the version changed, the game warns and offers the old build.

### 13.5 Anti-scum

- Rejoining a run gives the same seed and the same state, but the player keeps the death tax.
- Closing the game during a grab counts as a death after 10 seconds.
- Seed fishing is allowed. It is a single-player/co-op choice, not a competitive advantage.

---

## 14. Worked examples

### 14.1 Seed A — "The long way home"

```text
seed HD-1-RESTORE-4K7Q2
[Entry]--[Corridor]--[Flooded Hall]--[Pump Room]--[Sump Crossing]
                          |                             |
                   [Loot Cache]                  [Junction]--[Bell Alcove]--[Breaker Room]
                                                               |                   |
                                                        [Resin Nook]        [Drowned Bunks]
                                                          (secret)                 |
                                                                              [Lift Exit]
```

- Main path: Entry, Corridor, Hall, Pump, Crossing, Junction, Bell, Breaker, Bunks, Lift.
- Objectives: Pump (S3), Power (S7), Salvage (S8).
- Safe room at S5, exactly mid-run.
- Loot Cache off the Hall (S2); Resin Nook off the Bell Alcove (S6).
- The Bell Alcove sits between the safe room and the breaker room, so the ring pulls the Lank across the team's only rest point.
- Lesson: the safe room is a place, not a shield.

### 14.2 Seed B — "The short middle"

```text
seed HD-1-SALVAGE-9M2XT
[Entry]--[Corridor]--[Flooded Hall]--[Breaker Room]--[Vent Crawl]--[Junction]--[Resin Gallery]--[Drowned Bunks]--[Pump Room]--[Lift]
                                                          |               |
                                                   [Loot Cache]    [Resin Nook]
```

- Main path: Entry, Corridor, Hall, Breaker, Vent Crawl, Junction, Resin Gallery, Bunks, Pump, Lift.
- Objectives: Power (S3), Salvage (S7), Pump (S8).
- Loot Cache off the Vent Crawl (S4); Resin Nook off the Resin Gallery (S6).
- The Vent Crawl sits late, when the Lank is most active. It is the fastest route and the worst one.
- Lesson: the same cards, a different argument.

### 14.3 Seed C — "No rest"

```text
seed HD-1-DEEP-7Q4VK  (mutator: Night Contract)
[Entry]--[Corridor]--[Flooded Hall]--[Breaker Room]--[Vent Crawl]--[Junction]--[Choir Shaft]--[Resin Gallery]--[Pump Room]--[Lift]
                          |                                          |
                   [Loot Cache]                              [Resin Nook]
```

- Main path: Entry, Corridor, Hall, Breaker, Vent Crawl, Junction, Choir Shaft, Resin Gallery, Pump, Lift.
- Objectives: Survey (S2, the Deep fourth), Power (S3), Salvage (S7), Pump (S8).
- Loot Cache off the Hall (S2); Resin Nook off the Choir Shaft (S6).
- The safe room is at S5. Four rooms after it have no rest, and the Deep flood term is 15% faster.
- Lesson: the flood and the Director both accelerate after the safe room.

---

## 15. Validation

### 15.1 Hard rules

A seed is rejected if any of these fail. Regenerate with `graph_seed + 1000`, up to 50 attempts, then fall back to a golden seed.

1. The main path has exactly 10 rooms, plus 2 branches.
2. Entry is S0 and exit is S9.
3. Every objective is reachable from the entry without crossing a closed door.
4. Every objective is on the main path.
5. No two objectives share a room.
6. There is exactly one safe room, at S5.
7. There is exactly one secret branch, with a visible clue on the main path.
8. There is exactly one loot branch.
9. Every branch has a reward and a return route.
10. No dead end without loot, lore or a shortcut.
11. Every combat room has 2 hiding spots, or 1 plus a 3-second escape route.
12. No room has one exit and no hiding spot.
13. The tether (55 m) reaches objective A (S3) along the cable path, and not objective B or the secret.
14. No spawn point is in the player's view cone.
15. The exit is visible or audible from S8.
16. The main path can be crossed in under 11 minutes with no sprint.
17. No straight sightline over 12 m without an occluder.
18. The layout hash is unique for the seed.
19. Exactly one landmark card (R03) is placed, at S2.
20. The two branches are different modules on two different nodes.

### 15.2 Soft scores

| Score | Target | Meaning |
|---|---|---|
| Route variety | 0.6–1.0 | How many distinct room types |
| Tension curve | 0.7–0.9 | How well hunts are spaced |
| Landmark visibility | ≥ 2 rooms | How far the landmark reads |
| Hide density | ≥ 2.0 per combat room | Fairness |
| Water pressure | 0.4–0.7 | How much the flood matters |
| Optional draw | ≥ 1 branch near the middle | Greed |

A seed with a soft score outside the band is still playable, but it is flagged in telemetry.

### 15.3 Failure taxonomy

| Code | Failure | Fix |
|---|---|---|
| G01 | Path shorter than 10 | Grow again |
| G02 | Objective unreachable | Rebuild doors |
| G03 | Safe room next to exit | Move S5 |
| G04 | Dead end without reward | Add loot or remove |
| G05 | Straight sightline >12 m | Insert bend or prop |
| G06 | One exit, no hide | Add hide or vent |
| G07 | Secret visible from entry | Move panel |
| G08 | Two objectives in one room | Redraw S7/S8 |
| G09 | Tether too short for objective A | Move objective or add recharge |
| G10 | Entity stack | Remove support entity |
| G11 | Flood outruns the route | Slow rise or add pump |
| G12 | Hash collision | Reseed |

### 15.4 Simulation test

Before a build ships, run **10,000 seeds** headless:

- 100% hard-valid.
- Mean main path: 10.0 rooms.
- Mean branch count: 2.0.
- Mean hide density: ≥ 2.0.
- Max sightline: ≤ 12 m in all seeds.
- Tether reach: 100% for objective A.
- Layout hash: 10,000 unique.
- Regeneration rate: < 5%.
- Mean generation time: < 30 ms per seed on the target device.

Store the 100 worst seeds as a regression suite.

---

## 16. Engine notes

### 16.1 Unity

- Generate on the host at contract start, before the lift descends.
- Use a ScriptableObject per card and slot table.
- Build the graph as data first, then instantiate room prefabs by card ID.
- Each room prefab has anchors: door, hide, light, objective, vent, story, sound.
- Stream rooms by door distance, not by camera. Keep the safe room loaded.
- Seed and layout hash go into the telemetry event `run_start`.

### 16.2 Roblox

- Server owns the seed and the graph. Clients receive the card list and door states, not the RNG.
- Build rooms as Models with a `RoomId` attribute. One Model per card.
- 1 m = 3.5 studs. Round room sizes to whole studs.
- Use `CollectionService` tags for hides, vents, doors and objectives.
- Keep the instance count under 25k parts for a 10-room contract. Stream parts by room.
- The lift descent is the loading screen. Do not show a spinner.

### 16.3 Parity

Both engines must produce the same **abstract** layout: same cards, same slots, same doors, same branches, same objective rooms. Geometry, props and materials may differ.

Parity test: run 100 seeds in both engines and compare `layout_hash`. A mismatch is a release blocker.

---

## 17. Tuning plan

| Week | Task | Success |
|---|---|---|
| 1 | Seed generator and validator | 10,000 valid seeds, < 5% regen |
| 2 | Card draw and variants | Floodworks set seen in 4 runs |
| 3 | Graph to greybox | 10 rooms walkable |
| 4 | Director v1 | 1 pass and 1 hunt in the first 5 minutes |
| 5 | Flood and pump | 80 flood at 15 minutes |
| 6 | Playtest 5 teams | 60% finish, 0 "unfair" reports |
| 7 | Tune weights | 3 distinct routes per session |
| 8 | Lock content version | Golden seeds signed off |

**Kill criteria:** if 10,000 seeds cannot be generated with < 5% regeneration, the slot table is too tight. Widen the pools before adding rooms.

---

## 18. Failure modes in production

1. **Too many rooms, too few cards.** The draw repeats. Fix: add cards, not weights.
2. **The safe room becomes the goal.** Players wait. Fix: raise water inside the island, or shorten the recharge.
3. **The secret is unreachable in 20% of seeds.** Fix: validate the panel from the entry, not from the room.
4. **The Lank spawns in view.** Fix: validate the cone at spawn time, not at graph time.
5. **The flood kills before the objective.** Fix: cap the rise per room index.
6. **The tether makes the route trivial.** Fix: the cable path, not the straight line, is the limit.
7. **The Director is invisible.** Fix: every hunt has a tell and a retreat.
8. **Variant C is unfair.** Fix: never remove both route and hide.
9. **The graph looks random.** Fix: landmarks, depth bands, and one loop.
10. **The seed is not shareable.** Fix: hash the abstract layout, print it on the lift console.

---

## 19. Open questions

1. Should the Junction be at S4 or S5? Current rule: S5. Test whether players read the mid-run rest as relief or as a lull.
2. Should the secret branch be attached only to the landmark? It is easier to find and less interesting. Test both.
3. How much should the flood change the route? Current: closes low rooms at 90. Test whether players notice.
4. Should seeds be visible before the lift? Current: yes, on the dive board, after Renown 3.
5. Is a 10-room path too long for Roblox session length? Test 8-room "short contract" as a mutator.
6. Does the loot branch shortcut break the tether tension? Track how often teams split.
7. Should the Director have a per-player intensity? Current: one per team. Test with 4 players.
8. Can the same card appear in two strata with a different variant? Current: yes, with a stratum tag. Keep the card identity.
