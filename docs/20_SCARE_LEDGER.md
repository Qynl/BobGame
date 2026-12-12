# HOLLOWDEEP — Scare Ledger

| Field | Value |
|---|---|
| Version | 1.0 |
| Date | 12 December 2026 |
| Scope | 40 authored scare beats, staged inside the 14 room cards |
| Rule | Every room shows one thing that should not be there |
| Companions | `18_ROOM_BIBLE.md`, `19_GENERATION_SYSTEM.md`, `02_MONSTER_THE_LANK.md` |
| Art | `assets/rooms/` shows the staging target |

> **The rule of the frame:** the player should find the scare, not be hit by it. A shape at the edge of the light is worth more than a face at the lens.

---

## 1. Doctrine

1. **Presence, not jumpscare.** No face fills the screen. No camera turns into a scream. The player sees the thing before it sees them.
2. **One per room.** One shape, one hand, one mark. A second presence splits the attention and kills the first.
3. **Staged, not spawned.** A beat has a position, a light, a distance, a sound and a duration. It is authored, then placed by the Director.
4. **The rules come first.** Every beat teaches or tests a rule: light, noise, tether, hiding, water, breath.
5. **The room keeps its promise.** If the room shows a handprint at 3 m, the room must later show what made it, or the player will remember the room for the whole run.
6. **Never lie to the player.** A shadow is a shadow. The Lank is never a harmless prop, and a prop is never a fake Lank.
7. **The safe room stays safe.** Presence there is evidence, never a threat.
8. **No gore.** Black fibre, warm water, pale skin, absence.
9. **The scare is not the death.** The death is a rule the player broke. The scare is the moment they understood the rule.
10. **Every beat has a counter.** If the player cannot act, it is a cutscene, and cutscenes do not belong in a run.

---

## 2. Scare grammar

| Type | Code | What the player sees | What it does | Example |
|---|---|---|---|---|
| **Presence** | P | The thing itself, still | Proves it is real | The Lank at the end of the corridor |
| **Trace** | T | What it left | Proves it was here | A wet handprint at 3 m |
| **Almost** | A | A near miss | Proves it is close | A hand withdraws into the ceiling |
| **Body** | B | A human remnant | Proves what happens | A pale arm in a tube |
| **Environment** | E | The room changes | Proves the mine is alive | The Drum turns on its hook |
| **Rule** | R | The player's own mistake, shown | Teaches a system | The noise rings on the death screen |
| **Social** | S | A thing that knows the player | Proves it listens | The Choir says a name |

**Beat shape.** Every beat has five beats of its own:

1. **Notice:** a change in sound or light (0.5–2 s).
2. **Find:** the player's eye goes to the shape.
3. **Read:** the shape resolves into a thing (0.3–1 s).
4. **Act:** the player has a counter.
5. **After:** the shape leaves, or the room does. The beat must end.

A beat that does not end is a chase.

---

## 3. Budget and escalation

| Main path index | Beats allowed | Max intensity | Type mix |
|---|---|---|---|
| 0 Entry | 1 of S01–S03 | 10 | T |
| 1 Threshold | 1 presence | 25 | P |
| 2 Landmark | 1 environment + 1 trace | 40 | E, T |
| 3 Objective A | 1 almost | 60 | A, T |
| 4 Pressure | 1 body or environment | 70 | B, E |
| 5 Safe | 1 trace | 20 | T |
| 6 Hazard | 1 presence + 1 rule | 85 | P, R |
| 7 Objective B | 1 almost | 75 | A |
| 8 Objective C | 1 body or social | 90 | B, S |
| 9 Exit | 1 presence, scripted | 100 | P |

The table caps **presence** beats. Traces and environmental changes are free, but no room may stage more than three authored beats in total. S01–S03 are alternate entry traces; the Director plays exactly one per run.

**Run rules.**

1. No scare type repeats twice in a row.
2. No beat may reuse the same shape in the same room in one run.
3. The first run of a new player uses the tutorial set in §6.
4. The Lank never appears in the first 45 seconds of a run.
5. The Lank never appears in the same room as the player twice within 90 seconds.
6. A team that has died twice gets one run with no presence beats, only traces. Let them breathe.
7. The final hold is scripted. No random hunt in the last 40 seconds.

---

## 4. The 40 beats

| # | Room | Type | What is in frame | What it means | Counter |
|---|---|---|---|---|---|
| S01 | Entry Lock | T | A wet handprint on the inside of the door, at 3 m | Something tall used this door | None. Remember it. |
| S02 | Entry Lock | T | The chalk tally has one more mark than last visit | The safe room has a memory | None |
| S03 | Entry Lock | T | A boot floating face-down in the corner | Someone did not leave | None |
| S04 | Service Corridor | P | The Lank stands in the far doorway at 9 m, listening | It is real, and it cannot see you | Freeze, lamp off |
| S05 | Service Corridor | T | Fresh black fibre on a doorframe, at head height | It came through here | Douse, listen |
| S06 | Service Corridor | E | The tube dies, and the far red lamp is suddenly closer | The corridor is longer than it looks | Walk, do not run |
| S07 | Flooded Hall | E | The Drum turns 10° on its hook, and the hand drips | The mine keeps what it takes | Do not touch. Watch. |
| S08 | Flooded Hall | T | A long black reflection in the sump, with no body above it | It is under the catwalk | Stay on the catwalk |
| S09 | Flooded Hall | A | A pale hand slides off the far pump housing into the water | Something was holding the pump | Red light, keep distance |
| S10 | Pump Room | B | Two pale hands pressed to the inside of the inspection glass | There is a body in the sealed housing | Douse the lamp. Finish the valve. |
| S11 | Pump Room | E | The gauge fills with black fibre as the valve turns | The water is in the machine | Stop, back away, wrench |
| S12 | Pump Room | A | A hand comes over the upper catwalk rail, then withdraws | It is above the second valve | Douse, freeze, count 3 |
| S13 | Breaker Room | A | A black hand curls over the cabinet top, fingers hanging | It is 2 m above you, waiting | Douse. Pause. Flip. |
| S14 | Breaker Room | E | The room goes dark for 2 seconds after breaker 2 | It is in the room, and it moved | Do not move. Listen. |
| S15 | Breaker Room | T | Black fibre in the locker you used last run | It remembers your spot | Change spots |
| S16 | Breaker Room | R | The arc flash lights a shape in the ceiling for 0.2 s | The flash is a light event | Red lamp for the third |
| S17 | Drowned Bunks | P | A thin figure stands at the far bunk, back turned | The dead are still living here | Stop. Do not wade closer. |
| S18 | Drowned Bunks | B | A pale hand under the water by the foreground boots | It is already within reach | Step onto the bunk frame |
| S19 | Drowned Bunks | T | A mug with your teammate's name on it, still warm | The Choir is not the only thing that learns | Say nothing |
| S20 | Drowned Bunks | E | The top bunk sags as if someone sat down | The room is occupied | Red light, leave |
| S21 | Resin Gallery | E | A Bloom's chest pod swells and relaxes | It is breathing | Red light only |
| S22 | Resin Gallery | P | A human shape inside the amber, one arm free | The resin grows on people | Do not photograph it |
| S23 | Resin Gallery | E | The flash turns every Bloom 10° toward you | The light woke them | Douse. Move. |
| S24 | Resin Gallery | R | Fry rise in the lamp beam | White light feeds them | Red mode, stand still |
| S25 | Choir Shaft | S | A tube says your name in a teammate's voice | It has been listening | Do not answer |
| S26 | Choir Shaft | E | All the tubes inhale at once | The wall is one animal | Freeze on the ladder |
| S27 | Choir Shaft | B | A pale arm hangs out of a 20 cm tube, 6 m up | Something is inside the wall | Climb past. Do not touch. |
| S28 | Choir Shaft | A | The arm withdraws as you pass, leaving a wet mark | It let you go | Cut the root or leave |
| S29 | Sump Crossing | B | A pale hand turns over under the bridge, palm up | The water is deep and full | Do not stop |
| S30 | Sump Crossing | A | A pale arm comes up over the mesh edge | The bridge is not a safe route | Keep moving, flare |
| S31 | Sump Crossing | E | The red lamp at the far end goes out, then on | Something passed it | Count 3, cross |
| S32 | Junction | T | One more chalk mark, and the chalk is wet | Someone was here | None. Do not stay. |
| S33 | Junction | T | The map already shows a room you have not entered | The map is being drawn for you | Compare the chalk |
| S34 | Bell Alcove | P | The Bellkeeper stands with its back to you, bell green | It is between shifts | Cut the rope from behind |
| S35 | Bell Alcove | R | The 2-second inhale before the ring | The bell warns before it speaks | Move during the inhale |
| S36 | Bell Alcove | E | Thirty small bells swing, but only one rings | Something else is in the alcove | Listen, then cut |
| S37 | Vent Crawl | P | The Lank folded in the far end, sockets black | It sleeps in your shortcut | Back out, or douse and freeze |
| S38 | Vent Crawl | T | Warm water, fresh fibre, and no Lank | It just left | Do not follow the fibre |
| S39 | Lift Exit | P | A tall thin shadow crosses the shaft wall | It is early, and it is patient | Douse, crouch, hold breath |
| S40 | The Wick | P | Two black sockets look up at the lamp from the coils | It was never hunting you. It wants the light. | Choose |

---

## 5. Ten set pieces

### 5.1 S01 — The Handprint

**Room:** Entry Lock. **When:** 0:10, as the player turns from the chalk wall.

**Staging.** On the inside face of the blast door, right of the wheel, 3.0 m up. A wet handprint with five fingers, slightly too long. The red lamp grazes it. The player's lamp finds it only if they turn back.

**Sound.** A single drip, timed to the moment the print enters the light.

**Why it works.** The door is 2.2 m. The print is above the door line. The player measures it without being told.

**Counter.** None. It is a promise, not a threat.

**Do not:** add a face, a shadow, or a second print. Do not explain it in a note.

---

### 5.2 S04 — The First Pass

**Room:** Service Corridor. **When:** 4 seconds after the first door.

**Staging.** The far doorway at 9 m, 1.4 m wide. The Lank is already standing in it, head tilted, mid-listen: funnel head, hollow sockets, arms hanging, body low. It is fully black, rim-lit only by the sodium tube. It holds for two seconds. It does not turn. The player is 40% of the frame from the right.

**Sound.** A wet creak, then the tube buzz, then nothing.

**Why it works.** It is the first proof. It does not chase. It establishes that the creature is blind and that the player is not the centre of its world.

**Counter.** Freeze, douse the lamp. If the player sprints, the beat becomes a hunt 20 seconds later.

**Do not:** make it stop, look, or hiss. It has no interest in the player yet.

---

### 5.3 S07 — The Drum

**Room:** Flooded Hall. **When:** on entry, then again at 0:30.

**Staging.** The crane hook hangs over the sump at the room's centre, 3 m above the water. The Drum is the size of a person, wrapped in wet black cable. A pale hand hangs out at hip height. The swinging sodium lamp passes it every 2.4 seconds. On the second pass, the Drum has turned 10°. Water drips from the fingers in a slow count.

**Sound.** A cable creak, a drip, and the pumps ticking as they cool.

**Why it works.** It is a body, but it is also a piece of the mine's machinery. The player cannot decide whether to mourn it or fear it.

**Counter.** Do not touch it. If touched, it makes a 20 m noise and the Lank comes. It can be pushed as bait.

**Do not:** make it move on its own beyond the turn. Do not give it a face.

---

### 5.4 S10 — Hands in the Glass

**Room:** Pump Room. **When:** 0:10, before the first valve.

**Staging.** The pump housing's inspection glass is 40 cm across, at chest height. Two pale hands press flat against the inside, fingers spread. They are lit from within the housing by the amber work lamp, not by the player. When the player comes within 2 m, the hands slide down out of sight.

**Sound.** A soft wet slide on glass, then the pump knocks once.

**Why it works.** The housing is sealed. There is no door. The hands are a measurement error, not a monster.

**Counter.** Douse the lamp. They vanish. The pump is loud and the Lank is coming.

**Do not:** show a face, show a body, or break the glass. The glass never breaks.

---

### 5.5 S13 — The Hand Over the Cabinet

**Room:** Breaker Room. **When:** after breaker 1, 4 seconds later.

**Staging.** The breaker cabinets are 2.2 m tall. From the black ceiling above, a long black arm comes down. Five fingers curl over the top edge and hang toward the red levers. The green emergency lamp rims the knuckles. The head is not visible. The hand withdraws one finger at a time when the lamp goes off.

**Sound.** A slow wet creak, a relay clack, then silence.

**Why it works.** It is above the player, and it is waiting for the next noise. The player understands the rule without a tutorial.

**Counter.** Flip, douse, freeze, listen, flip. If the player flips all three without a pause, the Lank drops in.

**Do not:** grab from above. The grab is always at ground level. The hand is a warning.

---

### 5.6 S17 — The Back Turned

**Room:** Drowned Bunks. **When:** on entry, 8 seconds in.

**Staging.** At the far end of the aisle, a thin figure stands in waist-deep water, back to the camera, head bowed against the top bunk rail. Long wet hair. One hand on the steel, one hanging. A second pale hand rests under the water near the foreground boots. The bare amber bulb rims the figure's shoulder.

**Sound.** A bunk spring, water lapping inside a locker, a mug rolling.

**Why it works.** The room is domestic. The figure is dressed like a worker. It looks like someone who is tired, not someone who is dead.

**Counter.** Stay on the bunk frames. It grabs at 1.5 m. Watch the hand under the water.

**Do not:** turn the figure around. The face is never shown. The hair is enough.

---

### 5.7 S21 — The Bloom Opens

**Room:** Resin Gallery. **When:** after the first camera flash.

**Staging.** The Bloom is half inside a concrete column at the end of the gallery. Amber resin, human-shaped, torso and one arm free, no face, a swollen chest pod. The flash turns it 10° toward the player. The pod swells. Resin drips from the raised arm.

**Sound.** A soft pop, a wet exhale, then the spore hiss.

**Why it works.** It is beautiful, and it reacts to the player's own light. The player caused it.

**Counter.** Red light. Distance. Harvest with a 3-second hold.

**Do not:** make it chase. It is rooted. It bursts, and that is all.

---

### 5.8 S27 — The Arm in the Tube

**Room:** Choir Shaft. **When:** at 6 m on the ladder, first climb.

**Staging.** The speaking tubes cover the left wall. One tube, 20 cm across, has a pale arm hanging out of it: 1.5 m of arm, fingers relaxed, shoulder not visible. The tube is warm and lit from inside. The arm withdraws as the player climbs past, leaving a wet mark on the brass.

**Sound.** A whisper that almost forms a word, then the arm sliding back into the tube.

**Why it works.** The scale is wrong. A 20 cm tube cannot hold an arm. The player does the math.

**Counter.** Do not touch. Do not answer. Cut the root at the bottom or climb in silence.

**Do not:** show a face in the tube. Do not show blood. The arm is pale and clean.

---

### 5.9 S30 — The Bridge Hands

**Room:** Sump Crossing. **When:** 4 seconds onto the bridge.

**Staging.** The mesh bridge is 0.9 m wide with one missing slat at the middle. Below, 3 m of black water. A pale hand turns over, far down. Then a pale arm comes up over the mesh edge at the missing slat and closes on the player's ankle. The red lamp at the far end is the only light on it.

**Sound.** A deep water knock, a chain creak, a wet hand on mesh.

**Why it works.** The room has no hiding spot. The only answer is speed, and the player knows it.

**Counter.** Keep moving. The hand only reaches the missing slat. Stamp, wrench or flare.

**Do not:** put two hands on one player. Do not grab on the first step. Give 4 seconds.

---

### 5.10 S37 — The Folded Thing in the Crawl

**Room:** Vent Crawl. **When:** 5 seconds in, at the far end.

**Staging.** The tunnel is 1.1 m high. At the far end, the Lank is folded: head pushed forward, shoulders against the walls, knees under it. The head fills the tunnel mouth. Two hollow sockets catch the lamp. The mouth is closed. It is 6 m away and it does not move.

**Sound.** Water sliding, a cable ticking, a low scrape that is not water.

**Why it works.** The player is on their knees in a tube. There is no room to fight, no room to dodge, and no hiding spot. The only counter is to back out, which costs time.

**Counter.** Back out slowly, or douse and freeze. If the player crawl-sprints, it grabs.

**Do not:** make it lunge in the tunnel. The tunnel is a place, not a chase. It lets the player leave.

---

## 6. First-run tutorial set

The first contract uses only these beats, in this order. The player must learn the rules before the game spends them.

| Order | Beat | Rule taught |
|---|---|---|
| 1 | S01 handprint | The world is taller than you |
| 2 | S04 first pass | It is blind. Freeze and douse. |
| 3 | S07 the Drum | Light reveals. Do not touch. |
| 4 | S10 hands in the glass | The room is loud. Finish and move. |
| 5 | S13 hand over the cabinet | Noise brings it. Pause between actions. |
| 6 | S17 the back turned | Water is not a route. Use the frames. |
| 7 | S32 the tally | The safe room is a place, not a shield |
| 8 | S39 the shadow | The final hold is scripted. Hold your breath. |

**Tutorial guarantees:**

- No grab before the first objective.
- The first hunt is always preceded by S13.
- The first death always shows the noise rings and one Field Note.
- The Lank never appears in the lift or the hub.

---

## 7. Anti-patterns

1. **The face flash.** A creature fills the lens for 3 frames. It is cheap, it is not scary, and it burns the asset.
2. **The fake-out.** A shape that is only a coat. Players stop trusting the frame.
3. **The unfair spawn.** The Lank appears in the player's view cone with no tell.
4. **The silent grab.** No wind-up, no inhale, no chance.
5. **The double scare.** A hand and a Lank in the same room, in the same 3 seconds.
6. **The busy frame.** Ten props and no shape. The eye has nowhere to land.
7. **The lore dump.** A note that explains the shape before the player has seen it.
8. **The safe-room threat.** A grab in the only place the player was told is safe.
9. **The repeat.** The same beat twice in one run.
10. **The cutscene scare.** The player cannot act. This is a film, not a game.

---

## 8. Implementation checklist

- [ ] Beat has a room card and a main-path index.
- [ ] Beat has a position, distance and height.
- [ ] Beat has one light source and one sound source.
- [ ] Beat has a duration and a clear end.
- [ ] Beat has a counter the player can perform in under 3 seconds.
- [ ] Beat teaches or tests a rule.
- [ ] Beat does not repeat in the same run.
- [ ] Beat is reachable in every variant of the card.
- [ ] Beat has a telemetry event: `scare_seen`, `scare_countered`, `scare_missed`.
- [ ] Beat is tested with 5 players, with the sound off, then with the lights on.
- [ ] Beat passes the moderation check: no gore, no real person, no child, no self-harm.
- [ ] Beat has a still frame in `assets/rooms/` or a storyboard in the backlog.

**Telemetry questions:**

1. Did the player see it? (time in frame, camera direction)
2. Did they counter it? (input within 3 s)
3. Did they die? (and to what)
4. Did they talk about it? (clip marker, death replay)
5. Would they describe it to a friend? (post-run prompt: "what was in the pump room?")

If fewer than 40% of players can name the room's presence after one run, the beat is too quiet or too cluttered. Fix the frame, not the monster.
