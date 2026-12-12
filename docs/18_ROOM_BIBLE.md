# HOLLOWDEEP — Room Bible

| Field | Value |
|---|---|
| Version | 1.0 |
| Date | 12 December 2026 |
| Scope | 14 room cards for the Floodworks and the deeper strata |
| Companions | `04_LEVEL_DESIGN.md` (metrics, pacing), `19_GENERATION_SYSTEM.md` (draw and join rules), `20_SCARE_LEDGER.md` (scare beats) |
| Art | `assets/rooms/` |

> **Rule of the room:** every room must answer two questions. "What do I do here?" in two seconds. "What is in here with me?" in five.

---

## 1. Why a room bible

A room is not a box with a prop. It is a small argument between the player and the dark. This document gives every room card the same fields, so a level designer, an artist and an engineer can build the same room and get the same scare.

The room bible is also the content source for generation. Each card carries tags, slots and weights. `19_GENERATION_SYSTEM.md` draws cards from this book; it does not invent rooms.

**The 14 cards:**

| # | Card | Role | Main presence |
|---|---|---|---|
| R01 | Entry Lock | Entry, safe | A handprint, too high |
| R02 | Service Corridor | Connector, first pass | The Lank crosses a side opening |
| R03 | Flooded Hall | Landmark, hub | The Drum, turning on its hook |
| R04 | Pump Room | Objective | Hands inside the pump glass |
| R05 | Breaker Room | Objective | A black hand over the cabinets |
| R06 | Drowned Bunks | Loot, lore | A thin figure with its back turned |
| R07 | Resin Gallery | Survey, resource | A Bloom opening in the wall |
| R08 | Choir Shaft | Story, hazard | A pale arm hanging out of a tube |
| R09 | Sump Crossing | Set piece | Hands through the bridge mesh |
| R10 | Junction | Safe room | A chalk tally that grew |
| R11 | Bell Alcove | Hazard, optional | The Bellkeeper, mid-patrol |
| R12 | Vent Crawl | Connector, threat | The Lank folded in the tunnel |
| R13 | Lift Exit | Extraction | A shadow on the shaft wall |
| R14 | The Wick | Finale | The coiled mass below the lamp |

---

## 2. How to read a card

Every card has the same fields.

| Field | Meaning |
|---|---|
| **Role** | What the room does in the run graph: entry, connector, objective, loot, safe, set piece, finale. |
| **Size** | Metres, then studs (×3.5) for the Roblox build. |
| **Water** | Depth at the start of the run, and at flood stage 70 and 90. |
| **Light** | The one practical, the broken light, the dark. |
| **Sound** | The room's own sound source. The player must know the room with eyes closed. |
| **Hiding** | Number and kind. Every combat room has at least two. |
| **Objective** | What can be done here, and the noise it makes. |
| **Beats** | A timed script for the first visit. Repeat visits use the variant rules. |
| **In frame** | The one thing the player sees that should not be there. This is the room's scare. |
| **Rule** | The exact counter. It must be learnable in one death. |
| **Variants** | Three legal versions for generation. |
| **Failure** | How the room kills a careless player, and how the death is explained. |
| **Art** | The look target. |

**Sightline budget:** no straight line of sight longer than 12 m without a corner, a pipe, a hanging lamp or fog. The far end of a long view must always hold a shape.

---

## 3. The cards

### 3.1 R01 — Entry Lock

| Field | Value |
|---|---|
| Role | Entry. Safe. Tether anchor. |
| Size | 6×8 m, ceiling 4.2 m (21×28 studs) |
| Water | 0.12 m, black and still |
| Light | One red caged lamp by the blast door; a cold grey shaft from the lift above |
| Sound | Dripping, the lift cable ticking as it cools, water lapping the door lip |
| Hiding | None. It is safe. |
| Objective | Clip the tether. Take one oil can. Read the chalk. |
| Entity budget | 0 |

**Entry read.** A round steel door with a spoked wheel, a red lamp, a wet floor, and a cable coil on the wall. Home for the next fifteen minutes.

**Layout.**

```text
        [ lift shaft, cold light ]
   +--------------------------------+
   |  chalk wall     tether coil    |
   |                                |
   |   oil crate          [ DOOR ]  |
   |        puddle                  |
   +--------------------------------+
```

**Beats.**

| Time | Beat |
|---|---|
| 0:00 | The cage stops. The door opens on black water. No music. |
| 0:10 | The lamp finds the chalk wall: ten names, three crossed out. |
| 0:25 | Clip the tether. The lamp gauge fills. A soft hum starts. |
| 0:45 | The player turns to the door. The room is behind them now. |

**In frame.** On the inside of the blast door, at 3 m height, a wet handprint. The door is 2.2 m tall. Nothing human reached that high. It is fresh enough to run. Do not explain it. It is gone on the next visit, and the chalk tally has one more mark.

**Rule.** No threat. The room teaches the tether, the lamp gauge and the chalk. The handprint teaches that the safe room is only safe because the Lank has not decided otherwise. The plate shows the room before the print appears.

**Variants.**

- **A (default):** chalk wall, oil crate, one boot floating face-down in the corner.
- **B (after a death):** the dead player's name is already on the chalk wall in a different hand.
- **C (deep contract):** the lift door will not close behind you. The shaft above is black. A fibre hangs from the gate.

**Failure.** None. If a player dies here, it is a bug, not a rule.

**Art.** `assets/rooms/entry-lock.jpg`

---

### 3.2 R02 — Service Corridor

| Field | Value |
|---|---|
| Role | Connector. Teaches the first pass. |
| Size | 3×12 m, ceiling 3.2 m (10.5×42 studs) |
| Water | 0.12 m at start, 0.5 m at stage 70 |
| Light | One flickering sodium tube at the midpoint; a red lamp at each end |
| Sound | A pipe ticking, a slow drip, the tube buzzing before it dies |
| Hiding | 1 locker, 4 m from the midpoint |
| Objective | None |
| Entity budget | Lank pass only. No grab in the first 45 s of a run. |

**Entry read.** A wet concrete tube with fat pipes on the left and a line of doors on the right. The far lamp is red. Something is wrong with the middle of the corridor.

**Layout.**

```text
 [door] -- lockers -- side opening -- tube -- pipes -- [door]
                         |
                    dark service bay
```

**Beats.**

| Time | Beat |
|---|---|
| 0:00 | The door shuts behind the player. The tube flickers on. |
| 0:04 | A tall shape stands in the far doorway at 9 m, head tilted, listening. It does not move. |
| 0:06 | The lamp flickers. The doorway is empty. The corridor is still. |
| 0:12 | The player reaches the side bay: a dead end with a boot and a chalk arrow. |

**In frame.** The Lank stands in the far doorway at 9 m, mid-listen. It is a tall black cut-out, funnel head, hollow sockets, arms hanging. It holds for two seconds, then the lamp flickers and the doorway is empty. It does not turn toward the player. This is the first proof that the thing is real, and the first lesson: it did not see you, because it cannot.

**Rule.** Freeze and douse the white lamp. If the player sprints or keeps white light on, the Director schedules the first pass as a hunt instead, 20 seconds later. Either way the player survives the first corridor.

**Variants.**

- **A (default):** one side bay, one locker, one pass.
- **B (flooded):** water to the knee, the side bay is a sump, the pass is replaced by a hand under the surface.
- **C (collapsed):** the corridor bends 90° at the middle; the pass happens in the bend mirror. The locker is jammed and cannot be used.

**Failure.** A sprint into the side bay traps the player between the Lank and a wall. The death is fair: the player made 22 m of noise in a 12 m corridor.

**Art.** `assets/rooms/corridor-scare.jpg`

---

### 3.3 R03 — Flooded Hall

| Field | Value |
|---|---|
| Role | Landmark. Branch hub. The room players describe to each other. |
| Size | 10×14 m, ceiling 7 m (35×49 studs) |
| Water | 0.9 m (waist), 1.3 m at stage 90 |
| Light | Two hanging industrial lamps, one dead; blue fog at the far door |
| Sound | Two dead pumps ticking as they cool, water moving in the sump, a cable creaking |
| Hiding | 3: behind a pump housing, in a pipe alcove, under the catwalk stair |
| Objective | None by default. Deep contracts add a fourth Survey or Salvage objective here. |
| Entity budget | Lank, 1 Drowned in the sump, no Bellkeeper |

**Entry read.** A cathedral of pipes over a black well. Two pump bodies the size of cars. One lamp swings. Something hangs from the crane hook in the middle of the room.

**Layout.**

```text
   +------------------------------+
   |  pump A          pump B      |
   |    \    [ DRUM ]    /        |
   |     \      |       /         |
   |      black sump (3 m deep)   |
   |   catwalk ---- stairs        |
   |  alcove            far door  |
   +------------------------------+
```

**Beats.**

| Time | Beat |
|---|---|
| 0:00 | The player enters on the catwalk, 2.4 m above the water. |
| 0:06 | The swinging lamp passes the Drum. A pale hand hangs out of the coils. |
| 0:12 | The Drum turns 10° on its hook. Water drips from the fingers in a slow count. |
| 0:30 | The player chooses: waist-deep water (quiet, slow, Drowned) or catwalk (loud, safe, exposed). |
| 0:50 | The far door is visible across the hall, 14 m away, behind fog. |

**In frame.** **The Drum.** A cocoon of wet black cable, the height of a person, hanging from the crane hook over the sump. A pale hand hangs out of the coils. It is the lift drum from 1974, and the cable is not cable. It turns a few degrees when the pumps knock, as if it is listening. It is not an entity and it never attacks. It is the room's whole argument: the mine keeps what it takes.

**Rule.** The Drum makes a 20 m noise if a player touches it or fires a flare under it. It can be used as bait: push it, run, and the Lank investigates the swinging cable. The hand is the tell, the creak is the counter.

**Variants.**

- **A (default):** Drum high, water waist deep, catwalk intact.
- **B (lowered):** the Drum hangs 0.5 m above the water, blocking the direct line across the sump. The player must go around, or push it and accept the noise.
- **C (dry):** the sump is drained to the ankle; the Drum rests on the floor in a coil; the Drowned is gone but the room is silent in a way that is worse.

**Failure.** A player wades the direct line, is grabbed at the midpoint, and is dragged into the sump. The distant catwalk was the answer and it was visible the whole time.

**Art.** `assets/rooms/pump-hall.jpg`

---

### 3.4 R04 — Pump Room

| Field | Value |
|---|---|
| Role | Objective room. Three valves. |
| Size | 12×12 m, ceiling 6 m (42×42 studs) |
| Water | 0.3 m at start, 1.0 m at stage 90 |
| Light | Amber work lamp on the valve platform; gauge glow; arc flash from a bad cable |
| Sound | A pump running with nothing in it, a gauge ticking, water slapping the housing |
| Hiding | 2: under the stair, in the pipe trench |
| Objective | Turn 3 valve wheels in order. 18 m noise each. |
| Entity budget | Lank, optional Fry in the trench |

**Entry read.** Two levels. A valve platform at 2.4 m, a black pump housing below, and an inspection glass with something behind it.

**Layout.**

```text
  upper:  [ valve 3 ]--[ valve 2 ]--[ valve 1 ]
              |            |
  lower:   pump housing   trench   [ door ]
              |
        inspection glass
```

**Beats.**

| Time | Beat |
|---|---|
| 0:00 | The player enters at the lower level. The gauge reads zero. |
| 0:10 | The white lamp finds the inspection glass. Pale hands press against it from inside. |
| 0:14 | The hands slide down and away. The pump knocks once. |
| 0:25 | The first valve turns. The room answers with a 18 m groan and a rush of water. |
| 1:10 | The third valve sticks. A wrench is needed, or 6 seconds of force. |

**In frame.** Two pale human hands pressed flat against the inside of the pump's inspection glass, fingers spread. They are lit by the amber lamp, not by the player. When the player moves closer, they slide down out of sight. No face, no body, no explanation. The pump housing is sealed and 60 years old.

**Rule.** The hands vanish when the lamp is doused. They are a warning, not an entity: the pump is loud, and the Lank is already coming. The player can finish the third valve in 6 seconds or leave it and come back. Both are valid.

**Variants.**

- **A (default):** three valves, wrench needed on the third.
- **B (flooded):** the lower level is waist deep; the inspection glass is under water; the hands are still visible through it.
- **C (dead):** the pump is dry and silent, the valves turn easily, and the room is a trap: no noise, no tell, and the Lank is waiting at the door when the player leaves.

**Failure.** A player forces the third valve with a sprint and a flare, makes 40 m of noise, and is grabbed on the catwalk with nowhere to hide. The room had two hiding spots; the player chose speed.

**Art.** `assets/rooms/pump-room.jpg`

---

### 3.5 R05 — Breaker Room

| Field | Value |
|---|---|
| Role | Objective room. Power. |
| Size | 8×8 m, ceiling 3.6 m (28×28 studs) |
| Water | 0.2 m, greasy film on top |
| Light | Green emergency lamp above the panel; arc flash when a breaker is wrong |
| Sound | A 50 Hz hum that stops when the room is dark, a relay clacking, water dripping off a cable |
| Hiding | 2 lockers, one on each side of the panel |
| Objective | Flip 3 breakers in the order written on the panel. 25 m noise each. |
| Entity budget | Lank only. No support entity. |

**Entry read.** A wall of old breaker cabinets, a red lever, a green lamp, and a ceiling that is darker than it should be.

**Layout.**

```text
  +----------------------------+
  |   breakers   breakers      |
  |   [1] [2] [3]   cables     |
  |        |                   |
  |   locker      locker       |
  |        water               |
  |            [ door ]        |
  +----------------------------+
```

**Beats.**

| Time | Beat |
|---|---|
| 0:00 | The player enters. The green lamp hums. The panel is legible. |
| 0:08 | Breaker 1 flips. A 25 m clang. The lamp flickers. |
| 0:12 | The player looks up. A black hand is curled over the top of the cabinet, fingers hanging. |
| 0:16 | The hand withdraws, slow, one finger at a time, into the ceiling dark. |
| 0:40 | Breaker 2. The room goes dark for 2 seconds. |
| 1:00 | Breaker 3. The cabinet arcs. Something above shifts its weight. |

**In frame.** The Lank's arm comes down from the black ceiling and its hand curls over the top edge of the breaker cabinet. Five long fingers hang down toward the red levers. It is 2 m above the player's head and it is not attacking. It is waiting for the next noise. When the player douses the lamp, the hand withdraws.

**Rule.** The hand never grabs from above in this room. It is a warning. If the player keeps the white lamp on and flips the second breaker without a pause, the Lank drops into the room and the exit is a locker. The counter is: flip, douse, freeze, listen, flip.

**Variants.**

- **A (default):** 3 breakers, 2 lockers, hand above cabinet 2.
- **B (flooded):** water to the knee, the lockers are half full of water and cannot be used; the only hide is the cable trench.
- **C (dark):** the green lamp is dead. The player works by lamp light only. The hand is invisible until it moves.

**Failure.** A player flips all three breakers in 20 seconds, makes 75 m of noise, and dies at the door. The death screen shows the noise rings. The lesson is the pause.

**Art.** `assets/rooms/breaker-room.jpg`

---

### 3.6 R06 — Drowned Bunks

| Field | Value |
|---|---|
| Role | Loot and lore room. Salvage objective possible. |
| Size | 9×10 m, ceiling 3.2 m (31×35 studs) |
| Water | 0.7 m, warm, full of fine black fibre |
| Light | One bare amber bulb over the aisle; grey light through a floor grate |
| Sound | A bunk spring creaking, water lapping inside a locker, a mug rolling on the floor |
| Hiding | 4 lockers |
| Objective | Recover a diver tag from bunk 9. 10 m noise. Carrying it blocks sprint. |
| Entity budget | 1 Drowned, Lank, no Fry |

**Entry read.** A long dormitory. Steel bunks in two rows, thin mattresses, children's drawings on the wall, boots standing in the water. At the far end, someone is standing with their back turned.

**Layout.**

```text
  +--------------------------------+
  | bunk 1  ....  bunk 9   lockers |
  |  [drawings]      [figure]      |
  | aisle, water 0.7 m             |
  | bunk 2  ....  bunk 10  lockers |
  |              boots    [ door ] |
  +--------------------------------+
```

**Beats.**

| Time | Beat |
|---|---|
| 0:00 | The player enters. The bulb is warm. The room looks almost kind. |
| 0:08 | The figure at the far bunk does not move. Its head is bowed against the top rail. |
| 0:15 | A pale hand is visible under the water by the foreground boots. |
| 0:25 | The player opens the first locker: a mug with a name, a child's drawing, an oil can. |
| 0:40 | The player must wade to bunk 9. The figure is between them and the tag. |
| 0:50 | At 1.5 m, the figure turns. No face, only wet hair. It reaches. |

**In frame.** A thin drowned person stands at the far bunk, back to the camera, head bowed against the rail, waist deep. Long wet hair, one hand on the steel, one hanging. A second pale hand rests under the water near the foreground boots. The room is warm and domestic, which makes both hands worse.

**Rule.** The Drowned is a normal Drowned. It does not move while watched. It grabs at 1.5 m. Stay on the dry bunk frames, use the top bunks as a bridge, or flare it. The tag is at bunk 9, behind it. The room forces the choice: loot or distance.

**Variants.**

- **A (default):** one standing Drowned, one hand under the water, 4 lockers.
- **B (empty):** no Drowned. The bunk is still warm. The tag is under the pillow. Worse.
- **C (flooded):** water to the chest, bunks half submerged, the Drowned is under the surface and only the hair shows.

**Failure.** A player wades straight down the aisle for the tag and is grabbed at bunk 7. The top bunks were the quiet route, and the hand under the water was the tell.

**Art.** `assets/rooms/drowned-bunks.jpg`

---

### 3.7 R07 — Resin Gallery

| Field | Value |
|---|---|
| Role | Survey objective. Resource. Beautiful room. |
| Size | 10×14 m, ceiling 4.5 m (35×49 studs) |
| Water | 0.4 m, warm, amber reflections |
| Light | Resin self-light (amber), one dead sodium lamp, spores in the beam |
| Sound | A soft wet pulse, resin cracking, water moving without a source |
| Hiding | 2: behind a column, in a resin alcove |
| Objective | Photograph 3 anomalies. Each flash is a white light event (20 m). |
| Entity budget | 1–2 Blooms, 1 Fry swarm, no Lank patrol (it waits at the edges) |

**Entry read.** A gallery of concrete columns with amber resin running down them like candle wax. It glows. It is the most beautiful room in the game, and the player should not want to stay.

**Layout.**

```text
  +----------------------------------+
  | column   [BLOOM]   column        |
  |   resin pool    resin pool       |
  | column    anomaly    column      |
  |        [BLOOM]                   |
  |   alcove              [ door ]   |
  +----------------------------------+
```

**Beats.**

| Time | Beat |
|---|---|
| 0:00 | The player enters. Amber light. No practical lamp needed. |
| 0:08 | A Bloom in the left wall pulses. Its chest pod swells and relaxes. |
| 0:15 | The survey camera raises. The first flash turns the gallery white. Every Bloom opens 10°. |
| 0:16 | The flash is a 20 m light event. The Lank now knows the room. |
| 0:35 | Fry rise out of the warm water in the beam. |
| 0:55 | The third anomaly is inside a Bloom's reach. Red light, 3-second harvest. |

**In frame.** A Bloom half inside the wall at the end of the gallery: a human-shaped amber growth, torso and one arm free, no face, chest pod glowing. It drips into the pool. It is beautiful, and it is a person-shaped thing that is not a person.

**Rule.** White light bursts it. Red light harvests it. The camera flash is white light and cannot be made safe. The player must choose: survey fast and call the Lank, or harvest slow and safe. The room is the core loop in one space.

**Variants.**

- **A (default):** 2 Blooms, 3 anomalies, warm water.
- **B (dry):** resin is hard and dull, the Blooms are closed, the room is safe and poor.
- **C (blooming):** 4 Blooms, all open, spore haze, Fry in every pool. High value, high noise.

**Failure.** A player flashes four times in 30 seconds, bursts two Blooms, and is grabbed while photographing the third. The light meter in the corner showed 80 m. The player chose the shot.

**Art.** `assets/rooms/resin-gallery.jpg`

---

### 3.8 R08 — Choir Shaft

| Field | Value |
|---|---|
| Role | Story room. Vertical hazard. Optional secret. |
| Size | 8×16 m, shaft 16 m tall (28×56 studs) |
| Water | 1.2 m at the bottom, rising to 1.8 at stage 90 |
| Light | No key light. One amber lamp on the ladder at 8 m; tubes glow faintly |
| Sound | Whispers in the tubes, a rope creak, water at the bottom, one voice that is almost yours |
| Hiding | 1 alcove behind the ladder at 6 m |
| Objective | Cut the root (4 s, 20 m noise) or ignore |
| Entity budget | The Choir, Lank at the top, no Drowned |

**Entry read.** A wet shaft with a rusted ladder and a wall of brass speaking tubes. The tubes are dark. One of them is warm.

**Layout.**

```text
  top ----[ door ]----
     |  ladder
  6m |  [ alcove ]  tubes tubes tubes
     |  [ pale arm ]
  0m |  water, root
     bottom door
```

**Beats.**

| Time | Beat |
|---|---|
| 0:00 | The player enters at the bottom. The tubes whisper, just below hearing. |
| 0:10 | A voice says the player's name in their teammate's cadence. |
| 0:15 | A pale arm hangs out of a tube at 6 m, limp, too long. |
| 0:25 | The player climbs. The arm withdraws as they pass. |
| 0:45 | At the top, the voice screams. 40 m. The Lank is coming. |
| 0:50 | The player can cut the root at the bottom for 4 seconds and silence it forever. |

**In frame.** A pale, thin human arm hangs out of a brass speaking tube at 6 m, fingers relaxed, 1.5 m of arm for a 20 cm tube. It withdraws when the player climbs past. It is the only pale thing in the shaft.

**Rule.** Do not answer. Do not interact with a tube. Cut the root at the bottom, or climb in silence. The arm is a warning, not a grab.

**Variants.**

- **A (default):** one arm, whispers, root intact.
- **B (cut):** the root is already cut, the tubes are silent, and the shaft is worse for it.
- **C (flooded):** the bottom is 2 m deep, the root is underwater, and the climb starts from the ladder's third rung.

**Failure.** A player says "hello?" in voice chat within 3 m of a tube. The Choir screams, the Lank comes, and the alcove is 4 m away. The rule was on the wall: a chalk mouth with a line through it.

**Art.** `assets/rooms/choir-shaft.jpg`

---

### 3.9 R09 — Sump Crossing

| Field | Value |
|---|---|
| Role | Set piece. Short, loud, no hiding. |
| Size | 12×8 m, ceiling 8 m (42×28 studs) |
| Water | 3 m, black, still |
| Light | One red caged lamp at the far end; the bridge is lit only by the player |
| Sound | A deep water knock, chain creak, a drip with a long delay |
| Hiding | None. The room must be crossed in under 10 seconds. |
| Objective | Cross. Optional: recover a glove from the bridge for 10 Dross. |
| Entity budget | 1–2 Drowned, no Lank patrol |

**Entry read.** A steel mesh bridge, one metre wide, over black water. A red lamp on the far side. The bridge is missing a slat.

**Layout.**

```text
  [door] -- mesh bridge 0.9 m -- [ red lamp ] -- [door]
              |     |     |
            3 m black water below
```

**Beats.**

| Time | Beat |
|---|---|
| 0:00 | The player steps onto the mesh. It rings. |
| 0:04 | A pale hand turns over in the water below, far down. |
| 0:08 | A hand comes up through the missing slat and closes on the player's ankle. |
| 0:10 | The player stamps, wrenches, or flares. The hand lets go. |
| 0:14 | The far door. The red lamp. Behind them, the water is moving. |

**In frame.** A pale hand turns over under the bridge, 3 m down, lit by the red lamp and the player's beam. Then a pale arm comes up over the mesh edge at the missing slat. The room has no hiding spot, so the only answer is speed and a flare.

**Rule.** The Drowned cannot reach a player who keeps moving across the mesh; it grabs at the missing slat. The room is a reaction test, not a search. It never appears twice in a run.

**Variants.**

- **A (default):** one missing slat, one Drowned, red lamp.
- **B (double):** two missing slats, two Drowned, the lamp is out and the far door is black.
- **C (low water):** the water is 1 m down; the bodies are on the floor; it is a walk past the dead. No grab, but the Lank patrols the far door.

**Failure.** A player stops in the middle to look down. The body is under them, the hand is on the ankle, and the flare is in the bag. The rule: do not stop on the bridge.

**Art.** `assets/rooms/sump-crossing.jpg`

---

### 3.10 R10 — Junction

| Field | Value |
|---|---|
| Role | Safe room. Lamp recharge coil. The breath in the run. |
| Size | 8×8 m, ceiling 3.4 m (28×28 studs) |
| Water | 0.1 m around a dry concrete island |
| Light | One warm caged lamp over the bench; a red lamp on each of the four doors |
| Sound | A kettle-like pipe tick, the tether coil humming at 6 m, no drips inside the island |
| Hiding | None needed. One cupboard for a scripted beat. |
| Objective | Recharge the lamp at the coil. Take oil. Read the map. |
| Entity budget | 0. The Director cannot spawn here. |

**Entry read.** Four doors, one bench, one lamp, one dry island. The first warm room since the lift. The player will want to stay. That is the trap of the safe room: the flood does not stop.

**Layout.**

```text
        [door N]
   +----------------+
   | coil    bench  |
   |                |
   | map     chalk  |
   +----------------+
        [door S]      [door E] [door W]
```

**Beats.**

| Time | Beat |
|---|---|
| 0:00 | The player enters. The lamp is steady. The coil hums. |
| 0:08 | Recharge. The gauge climbs. The tether hum returns. |
| 0:20 | The chalk map shows the rooms found so far. One room is already drawn that they have not entered. |
| 0:40 | A tally mark on the wall. The player counts: one more than last time. |
| 0:50 | The far door opens on black water. The breath ends. |

**In frame.** The chalk tally by the door has one more mark than the player saw on their last visit, and the chalk is wet. No one else is in the room. This is the only "presence" in the safe room, and it never escalates.

**Rule.** No spawn, no grab, no noise. The safe room is real. The tally is set dressing with a memory, not a threat. Never cheat a player here.

**Variants.**

- **A (default):** coil, bench, chalk map, tally.
- **B (used):** an empty oil can and a wet boot print from a previous crew. The tally has five new marks.
- **C (cold):** the lamp is out, the coil is dead, and the room is only safe because the Director says so. The player must choose to wait for a recharge or push on.

**Failure.** None by design. A death in the Junction is a bug and must be logged as such.

**Art.** `assets/rooms/junction-safe.jpg`

---

### 3.11 R11 — Bell Alcove

| Field | Value |
|---|---|
| Role | Hazard room. Optional objective. A timer in a side chamber. |
| Size | 6×8 m, ceiling 4 m (21×28 studs) |
| Water | 0.3 m |
| Light | One amber lamp from the corridor; the alcove itself is dark |
| Sound | A deep bronze hum, rope creak, a slow step, water displacement |
| Hiding | 1: behind a crate of bells |
| Objective | Cut the clapper rope (2.5 s, 15 m noise). Carry the clapper for 40 Dross. |
| Entity budget | 1 Bellkeeper. No other entity. |

**Entry read.** A side alcove lined with bells, big and small, all silent. In the middle, a dive suit with a bell for a head. It is facing the wall.

**Layout.**

```text
  corridor -- [door] -- bells -- [ BELLKEEPER ] -- bells
                          |
                       crate (hide)
```

**Beats.**

| Time | Beat |
|---|---|
| 0:00 | The player enters. The suit does not move. The bell is green with verdigris. |
| 0:06 | A 2-second inhale, like a bell about to be struck. |
| 0:08 | The ring. 40 m. The player's audio muffles for 3 seconds. |
| 0:12 | The Lank now knows the room. The Bellkeeper resumes its slow walk. |
| 0:20 | The clapper rope hangs within reach if the player follows behind it. |
| 0:30 | Cut the rope: 2.5 seconds, 15 m noise. Then silence, forever. |

**In frame.** The Bellkeeper stands in the alcove, 3 m tall, a ruined brass dive suit with a green ship's bell where the head should be, clapper rope hanging. Around it, thirty smaller bells on the wall. One amber lamp rims the bell. It walks a fixed route and does not look at the player.

**Rule.** Cut the clapper or stay out. The ring is not an attack, but it is a 40 m dinner bell. The Bellkeeper cannot ring while the Lank is hunting. It always inhales for 2 seconds first. The counter is to move during the inhale, or cut the rope from behind.

**Variants.**

- **A (default):** one Bellkeeper, clapper intact, crate hide.
- **B (silent):** the clapper is already cut; the room is a quiet shortcut with a 40 Dross reward on the floor.
- **C (two bells):** a second, smaller bell hangs by the door and rings on entry. The player starts the room already marked.

**Failure.** A player stands in the doorway to watch, the bell rings at 4 m, the Lank arrives in 25 seconds, and the crate is behind the Bellkeeper. The inhale was the tell.

**Art.** `assets/rooms/bell-alcove.jpg`

---

### 3.12 R12 — Vent Crawl

| Field | Value |
|---|---|
| Role | Connector. Shortcut. The Lank's door. |
| Size | 1.4×8 m, ceiling 1.1 m (5×28 studs) |
| Water | 0.15 m, cold, with a floor grate |
| Light | The player's lamp only. A faint grey at the far end. |
| Sound | Water sliding, cable ticking, a low scrape that is not water |
| Hiding | None. You cannot hide in a crawl. |
| Objective | None. Shortcut to the next room. |
| Entity budget | The Lank can use this route at any time. |

**Entry read.** A low concrete service tunnel. The player must crouch. The far end is black. The tunnel is too small for a person to fight in, which is the point.

**Layout.**

```text
 [hatch] == crawl 8 m == [grate] == [room]
            cables, pipe, water
```

**Beats.**

| Time | Beat |
|---|---|
| 0:00 | The player crouches in. The hatch closes behind them. |
| 0:03 | The lamp finds the far end. Something is folded there. |
| 0:05 | The Lank's head fills the tunnel, 6 m away, sockets black, mouth closed. |
| 0:06 | It does not move. It is listening to the water. |
| 0:10 | The player must back out, slowly, or douse and freeze. |
| 0:20 | The scrape resumes, moving away. |

**In frame.** The Lank folded into the far end of the crawl, head pushed forward, shoulders against the walls, too big for the tunnel. Two hollow sockets catch the lamp. It is not hunting. It is resting in the one place the player needs.

**Rule.** The crawl is a gamble. It is 8 m shorter than the main route and it is the Lank's bedroom. If the player enters with white light and crouch-walks, the Lank lets them pass 50% of the time (it is listening elsewhere). If they sprint-crawl, it grabs. Backing out is always allowed.

**Variants.**

- **A (default):** the Lank at the far end, facing the player.
- **B (empty):** the Lank is gone, but the floor is covered in fresh black fibre and the water is warm.
- **C (flooded):** 0.6 m of water, the grate is under water, and the Lank is not visible at all.

**Failure.** A player crawls fast to save time, makes 22 m of noise in a concrete tube, and is grabbed by the ankle. There was no hiding spot and the room told them so.

**Art.** `assets/rooms/vent-crawl.jpg`

---

### 3.13 R13 — Lift Exit

| Field | Value |
|---|---|
| Role | Extraction. The final hold. |
| Size | 8×8 m, ceiling 5 m (28×28 studs) |
| Water | 0.3 m, rising visibly during the hold |
| Light | Red cage lamp above the lift; green console light; one dying amber lamp at the back |
| Sound | The lift motor, a relay countdown, water running down the shaft, the cage chain |
| Hiding | 1 locker, 3 m from the cage |
| Objective | Call the lift (6 s). Hold for 30 s. |
| Entity budget | 1 scripted Lank approach. No other entity. |

**Entry read.** The cage is there. The red lamp is on. The console blinks. Home is 3 m away and the room is too quiet.

**Layout.**

```text
  +--------------------------+
  |  dying lamp     locker   |
  |        [ CAGE ]          |
  |        console           |
  |   water        [ door ]  |
  +--------------------------+
```

**Beats.**

| Time | Beat |
|---|---|
| 0:00 | The player enters. The cage light is red and steady. |
| 0:10 | The console: 6-second call. The motor starts. |
| 0:16 | The 30-second hold begins. The red lamp pulses with the relay. |
| 0:22 | A shadow crosses the shaft wall behind the cage, 3 m tall, too thin. |
| 0:30 | The Lank comes out of the vent, slow, and stops at the edge of the red light. |
| 0:46 | The cage opens. The player must be inside. The shadow does not follow. |

**In frame.** A tall thin shadow moves on the wet shaft wall behind the cage before the Lank appears. The shadow has a funnel head and two holes. The player sees it before the creature, which gives them 8 seconds to douse, crouch and hold breath.

**Rule.** The Lank cannot enter the cage. It approaches to the red light and stops. If the player is holding a white lamp, it grabs at the cage door; if the lamp is off and the player is inside, it waits, then retreats. The hold is scripted, not random. The cage is the only safe place.

**Variants.**

- **A (default):** one approach from the left vent, cage open at 0:45.
- **B (double):** two approaches, one from the vent and one from the ceiling; the second is a feint.
- **C (silent):** no approach. The hold is 30 seconds of nothing, which is worse. On the last second, a hand touches the cage and withdraws.

**Failure.** A player calls the lift, then leaves the cage to help a grabbed teammate and is taken at 0:28. The rule is on the cage: the lift does not wait twice.

**Art.** `assets/rooms/lift-exit.jpg`

---

### 3.14 R14 — The Wick (finale)

| Field | Value |
|---|---|
| Role | Finale. No tether. No extraction until the choice. |
| Size | 12×20 m, shaft 20 m (42×70 studs) |
| Water | Warm, 1 m on the ledge, 20 m at the bottom |
| Light | One small lamp on a wire, 12 m down; the resin glows faintly |
| Sound | A low hum, water falling a long way, a voice that is almost a word |
| Hiding | 1 ledge alcove. It is not enough. |
| Objective | Choose: seal, burn, or stay. |
| Entity budget | The Lank, at the bottom, not hunting |

**Entry read.** A concrete ledge over a vertical shaft of black woven filament. A lamp hangs far below. There is no tether. There is no way back up that is faster than the water.

**Layout.**

```text
  [door] -- ledge -- cut tether on the floor
              |
        20 m shaft of filament
              |
        lamp -- coiled mass -- hand
```

**Beats.**

| Time | Beat |
|---|---|
| 0:00 | The player steps onto the ledge. The tether goes slack: it is cut. |
| 0:10 | The lamp below swings. The coils at the bottom move. |
| 0:20 | Two black sockets turn up toward the light. No glow. |
| 0:30 | The valve, the resin and the water are all within reach. |
| 0:40 | The choice. No prompt. The player must act. |

**In frame.** A vast nest of wet black filament coiled at the bottom of the shaft, with two pure black sockets and one long hand reaching up toward the lamp. The hand is not reaching for the player. It is reaching for the light.

**Rule.** No combat. The three endings are diegetic actions: turn the valve, set the resin alight, or step into the water. Each has a cost. The Lank never grabs here. It waits.

**Variants.** One per ending, plus a secret variant if the player carries all eight Field Notes.

**Failure.** There is no failure state. The choice is the ending. If the player waits 3 minutes, the water rises and chooses for them.

**Art.** `assets/rooms/wick-shaft.jpg`

---

## 4. In-frame doctrine

The design note applies to the art and to the game: **a room is only scary if something is in the frame.** Empty rooms are corridors with better walls. These rules make presence readable in a dark, stylised frame.

1. **One presence per room.** One shape, one hand, one arm, one shadow. A second presence dilutes the first.
2. **Put it in the far third or the near edge.** The centre is for the objective. The eye should find the threat at the edge of the light.
3. **Silhouette first, detail second.** The player must read "tall", "thin", "wrong" in 0.3 seconds at 20 m. Detail is a reward for looking closer.
4. **The light does not belong to the player.** Let the practical lamp rim the shape. If the player's lamp reveals it, the player made a choice.
5. **Reflections lie longer.** A reflection in water should be longer or taller than the thing that casts it.
6. **Nothing in frame explains itself.** No labels, no prompts, no UI over the scare.
7. **The shape does not move first.** The player moves, then the shape answers. Stillness is scarier than a lunge.
8. **One wrong scale.** A handprint at 3 m. An arm in a 20 cm tube. A body in a pump glass. The scare is a measurement error.
9. **Keep the safe room safe.** Presence in the safe room is evidence, never a threat.
10. **No jumpscare face.** The camera never turns into a scream. The player finds the shape, or the shape is already there.

**Composition test:** squint at the frame. If the room still reads and the presence disappears, the presence is too small. If the presence is the only thing that reads, the room is too dark.

---

## 5. Variant matrix

Generation may choose one variant per card. Variants change water, light and route, not the card's role.

| Card | Variant A | Variant B | Variant C |
|---|---|---|---|
| Entry Lock | default | after a death | deep contract |
| Service Corridor | pass | flooded | collapsed bend |
| Flooded Hall | Drum high | Drum low | dry sump |
| Pump Room | 3 valves | flooded | dead pump |
| Breaker Room | hand above | flooded lockers | dark room |
| Drowned Bunks | one Drowned | empty, warm bunk | chest deep |
| Resin Gallery | 2 Blooms | dry | blooming |
| Choir Shaft | arm | root cut | flooded root |
| Sump Crossing | one slat | two slats | low water |
| Junction | default | used | cold |
| Bell Alcove | one bell | silent | two bells |
| Vent Crawl | occupied | empty, fresh fibre | flooded |
| Lift Exit | one approach | double approach | silent |
| The Wick | seal | burn | stay |

**Variant rules:**

1. At most three variant-B or variant-C cards in one run.
2. Never two "dark" variants in a row: the player needs a lit room to recover.
3. A variant that removes hiding must add distance, or the room is unfair.
4. The first run of a new player always uses variant A on every card.
5. Variants are chosen before the run starts and are fixed for the seed.

---

## 6. Dressing kit

Each card draws from a shared kit. The kit is not decoration; it is information.

| Kit | Items | Tells the player |
|---|---|---|
| Water | depth marker, flow arrow, drain grate, floating fibre | How loud they will be |
| Light | caged lamp, sodium tube, emergency box, broken fitting | Where the safe pool is |
| Route | catwalk, ladder, chain, missing slat, chalk arrow | Where to go, and what is loud |
| Work | valve wheel, breaker panel, gauge, fuse, wrench mark | What to do |
| Life | mug, boot, child's drawing, coat, cigarette tin | Who was here |
| Death | name tag, chalk tally, boot pair, fibre stain | What happened |
| Threat | vent grille, ceiling gap, water ring, fibre on a doorframe | Where it comes from |

**Budget per room:** 4 route props, 3 work props, 3 life props, 2 death props, 2 threat props, 1 light source, 1 sound source. No more. A cluttered room hides the shape.

**The one story object rule:** every room has exactly one object a player will photograph or describe. The Drum, the handprint, the inspection glass, the arm in the tube, the tally. If a room has two, remove one.

---

## 7. Room validation

Run this list on every generated room before the seed ships.

- [ ] The room's purpose is readable from the doorway.
- [ ] One presence is visible within 5 seconds, or the room is a safe room.
- [ ] Two exits, or one exit and two hiding spots.
- [ ] Hiding spots are 8–12 m apart and have a sightline to the threat.
- [ ] No hiding spot within 2 m of an objective.
- [ ] No pure-black unlit edge within 2 m of a walk path.
- [ ] The room can be crossed in under 8 seconds on the main route.
- [ ] One light the player can find, one light that is broken.
- [ ] One sound source, audible with the eyes closed.
- [ ] One reason to use white light, one reason to use red.
- [ ] Water depth is marked and changes with the flood stage.
- [ ] The Lank has two entry points: a door and a vent or ceiling.
- [ ] No spawn point in the player's view cone.
- [ ] The exit is visible or audible from the room's centre.
- [ ] The one story object is lit, or lit by the player's choice.

---

## 8. Art index

| Card | File |
|---|---|
| Entry Lock | `assets/rooms/entry-lock.jpg` |
| Service Corridor | `assets/rooms/corridor-scare.jpg` |
| Flooded Hall | `assets/rooms/pump-hall.jpg` |
| Pump Room | `assets/rooms/pump-room.jpg` |
| Breaker Room | `assets/rooms/breaker-room.jpg` |
| Drowned Bunks | `assets/rooms/drowned-bunks.jpg` |
| Resin Gallery | `assets/rooms/resin-gallery.jpg` |
| Choir Shaft | `assets/rooms/choir-shaft.jpg` |
| Sump Crossing | `assets/rooms/sump-crossing.jpg` |
| Junction | `assets/rooms/junction-safe.jpg` |
| Bell Alcove | `assets/rooms/bell-alcove.jpg` |
| Vent Crawl | `assets/rooms/vent-crawl.jpg` |
| Lift Exit | `assets/rooms/lift-exit.jpg` |
| The Wick | `assets/rooms/wick-shaft.jpg` |
| Underlake | `assets/rooms/underlake.jpg` |

**Missing art:** secret resin nook, branch cache, Bunkline corridor, pump room upper catwalk, and a second angle for each card. These are M2 tasks in `15_BACKLOG.md`.

---

## 9. Open questions

1. Does the Drum move on its own, or only when touched? Current rule: only when touched or when the pumps knock. Keep it passive; the game has enough movement.
2. Can the player cut the Drum down? Current rule: no. A dropped Drum would need physics, a new sound set and a new route rule. Park it for v1.1.
3. Does the Bellkeeper's clapper count as a carried objective? Current rule: yes, 40 Dross, no slot cost. Test whether players drop it to run.
4. Is the Junction too safe? Current rule: yes, on purpose. Test whether players wait there for the flood to pass. If they do, raise the water inside the island by 0.05 m per minute.
5. Does the pale arm in the Choir Shaft read as a body part or as a prop? Test with 5 players. If it reads as comedy, replace it with a pale hand.
