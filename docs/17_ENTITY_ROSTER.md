# HOLLOWDEEP — Entity Roster

| Field | Value |
|---|---|
| Version | 1.0 |
| Purpose | Pressure-like variety without losing the Lank as the main threat |
| Rule | Every entity asks a different question. Every entity has a clear counter. |
| Art | `assets/entities/` and `assets/monster/` |
| Art status | The Lank is locked to the owner's sketch; its lock art is the silhouette, socket and mouth. The five support images are stylised look targets, not model sheets. Full-body model sheets are P1/P2 in `15_BACKLOG.md`. The rules in this document win over the images. |

---

## 1. Why a roster

Pressure works because each monster tests a different habit: hiding, looking, light discipline, route choice. One monster can carry a short game, but a live game needs variety and clip-worthy moments.

HOLLOWDEEP has **one roaming killer**, the Lank, and **five supporting entities**. The supporting entities are tied to a place, a sound, or a resource. They do not replace the Lank. They make the Lank more dangerous by removing your options.

**Launch scope:** the Lank, the Drowned, the Bellkeeper and the Bloom (4 total). The Choir and Silt Fry are 1.0 content.

| Entity | Type | Home | Main counter | Kills directly? |
|---|---|---|---|---|
| **The Lank** | Roaming stalker | All strata | Douse white light, crouch, hold breath, flare | Yes |
| **The Drowned** | Water ambusher | Bunkline, Underlake | Stay on catwalks, wrench, flare | Drags to deep water |
| **The Bellkeeper** | Sound trap | Floodworks, Choirworks | Cut the clapper, avoid, use the ring | No, but calls the Lank |
| **The Choir** | Voice mimic | Choirworks | Ignore, cut the root | No, but calls the Lank |
| **Silt Fry** | Swarm hazard | Shallow water, Resin Gallery | Red light, stand still, flare | No, blinds and slows |
| **The Bloom** | Spore hazard | Resin Gallery | Red light, distance, harvest carefully | No, spores and noise |

**Spawn budget per run:**

| Stratum | Lank | Drowned | Bellkeeper | Choir | Fry | Bloom |
|---|---|---|---|---|---|---|
| Floodworks | 1 | 0–1 | 0–1 | 0 | 0–1 | 0 |
| Bunkline | 1 | 2–4 | 0 | 0 | 0–1 | 0 |
| Resin Gallery | 1 | 0–2 | 0 | 0 | 1–2 | 2–4 |
| Choirworks | 1 | 0–1 | 0–1 | 1 | 0–1 | 0–2 |
| Underlake | 1 | 3–5 | 0–1 | 0 | 1–2 | 0 |
| The Wick | 1 | 0 | 0 | 1 | 0 | 0 |

---

## 2. The Lank

**Role:** the main stalker, the face of the game, the only entity that follows you between rooms.

**Rules:** blind, hears movement, follows white light, follows the tether hum, grabs for six seconds, retreats from flares. Cannot enter the lift or hub. See `02_MONSTER_THE_LANK.md`.

**Art:** lock files `lank-silhouette.jpg`, `lank-eye.jpg`, `lank-mouth.jpg`, `lank-design-board.jpg`, `lank-scale.jpg`.

**Art status:** the silhouette, socket and mouth are the model lock. The studies are stylised 3D game art built from the owner's sketch, not a new design. The body is near-black with a thin rim light, the sockets are pure black holes, and the teeth catch one glint.

**Why players talk about it:** it is quiet, it is tall, and it is sad. It does not roar. It listens.

---

## 3. The Drowned

**One line:** a body in the water that is still holding on.

| Field | Value |
|---|---|
| Height | 1.8 m, bloated |
| Habitat | Waist-deep water, flooded bunks, the Underlake |
| Speed | 0.6 m/s drag; 0.2 m/s on land |
| Threat | Grabs an ankle and drags the player to deep water |
| Tell | Bubbles, a pale hand under the surface, a wet wheeze |
| Counter | Stay on catwalks; hit the wrist with a wrench; use a flare; walk to dry land |
| Reward | Diver tag, oil can, lore |
| Art | `assets/entities/drowned.jpg` |

**Art note:** the image is a look target: a pale eyeless head above black water, water running from the open mouth. The final model adds the bloated body and one raised hand. No teeth, no wounds.

**Behaviour:**

1. Lies under 0.8m+ water, invisible except for a pale hand.
2. If a player wades within 1.5m, it grabs the ankle.
3. It pulls at 0.6 m/s toward the deepest water in the room.
4. The player can break free by moving to dry land for 3 seconds, hitting it with a wrench (1.5s), or using a flare.
5. If dragged below 1.5m of water, the player drowns.
6. It cannot leave water. It cannot climb ladders. It cannot open doors.

**Fairness:**

- It never spawns within 8m of a dry route.
- It never grabs during the extraction hold.
- The first Drowned in a run is always visible as a pale hand before it can grab.
- It cannot grab a player who is crouching on a catwalk.

**Audio:** wet cloth dragging, a soft knock on a ladder, water entering a mouth.

**Design use:** it makes water scary without adding another chase. Players start to prefer the loud catwalk over the quiet water. That is a good trade.

---

## 4. The Bellkeeper

**One line:** a drowned bell that walks.

| Field | Value |
|---|---|
| Height | 3.0 m |
| Habitat | Junctions, lift approaches, Choirworks |
| Speed | 0.8 m/s patrol |
| Threat | Rings every 30–40s; the ring calls the Lank and deafens players |
| Tell | A deep bronze hum, rope creak, a slow step |
| Counter | Cut the clapper rope with a wrench (2.5s, 15m noise); avoid its route; use the ring as a distraction |
| Reward | Bronze clapper, 40 Dross, lore |
| Art | `assets/entities/bellkeeper.jpg` |

**Art note:** the image is a look target of a vintage dive suit with a brass ship's bell on the collar, in a flooded room. The final model adds a visible clapper and a bronze rim. Keep the suit and the slow walk.

**Behaviour:**

1. Walks a fixed route through 2–3 rooms.
2. Every 30–40 seconds, it rings.
3. The ring creates a 40m noise event that the Lank treats as a player noise. It also muffles player audio for 3 seconds and shakes the camera.
4. It does not attack. If a player blocks it, it stops and rings again.
5. Cutting the clapper rope silences it permanently. The cut is loud (15m) and takes 2.5 seconds.
6. The clapper can be carried to the lift for a bonus.

**Fairness:**

- It cannot ring while the Lank is already hunting.
- It cannot spawn in the first two rooms.
- Its route is marked by rope and bronze dust.
- The ring is always preceded by a 2-second inhale of the bell.

**Audio:** a bell recorded under water, slowed, with a rope creak. It should sound like a church bell heard through a wall.

**Design use:** it turns a quiet route into a timed route. Players can silence it, avoid it, or use it to pull the Lank away. Three valid choices.

---

## 5. The Choir

**One line:** the wall remembers your friend's voice.

| Field | Value |
|---|---|
| Habitat | A wall in the Choirworks; one secret room |
| Threat | Mimics voices, screams if answered, calls the Lank |
| Tell | Whispers, a familiar phrase, a soft wet click |
| Counter | Ignore it; cut the root with a wrench (4s, 20m noise); feed it a noise maker |
| Reward | Field Note, 50 Research, a resin sample |
| Art | `assets/entities/choir-wall.jpg` |

**Behaviour:**

1. A colony of voices grows inside the old speaking tubes and intercom grilles. It repeats fragments it has heard: radio lines, Marn's lines, player display names.
2. If a player interacts with a tube, or stands within 3m and talks in voice chat, it screams.
3. The scream is a 40m noise event and calls the Lank.
4. Cutting the root silences the whole wall. The root is a thick amber vein at the base.
5. A noise maker thrown at the wall feeds it a false voice and buys 20 seconds.

**Safety and moderation:**

- The tubes are toothless and bloodless. No gore.
- It never uses live voice recordings. It uses a fixed set of pre-recorded lines and insert names as text.
- It does not repeat private information. Only display names and approved lines.

**Art note:** the image is a in-game look target of old speaking tubes and intercom grilles in a damp wall. The Choir grows inside them. The build keeps them toothless and bloodless.

**Audio:** layered whispers, a child's hum, a name. No scream until triggered.

**Design use:** it makes voice chat a mechanic. Players learn to whisper or go silent near the wall. This is pure Pressure-like social horror.

---

## 6. Silt Fry

**One line:** the water is moving because it is hungry.

| Field | Value |
|---|---|
| Habitat | Shallow water, Resin Gallery, Underlake edges |
| Threat | Swarm blinds and slows; attracted to white light and splashing |
| Tell | A faint tick, a ripple with no source, a shimmer in the lamp |
| Counter | Red light, stand still, flare, move to dry land |
| Reward | None. It is a hazard, not a loot pinata. |
| Art | `assets/entities/silt-fry.jpg` |

**Art note:** the image is a macro in-game look target of the swarm in a lamp beam. The final model is a swarm of tiny pale shrimp-like creatures, each 2–4 cm.

**Behaviour:**

1. A swarm of tiny pale shrimp-like creatures, each 2–4 cm.
2. They are blind and attracted to white light and splashing.
3. In white light, they swarm the lamp and the player's face: 30% slow, blurred vision, heavy breathing for 4 seconds.
4. They do not damage health. They make noise and block sight.
5. Red light does not attract them. Standing still lets them pass.
6. A flare scatters them for 15 seconds.

**Fairness:**

- The first swarm is always visible as a ripple before it reacts.
- They cannot enter a locker.
- They cannot swarm during a grab.

**Audio:** tiny clicks, water ticks, a wet shimmer.

**Design use:** a reason to use red mode that is not the Lank. It also punishes players who keep white light on for comfort.

---

## 7. The Bloom

**One line:** a person made of amber, waiting for a reason to open.

**Art note:** the image is a in-game look target of amber resin sealing a dive boot and helmet. The Bloom is the growth, not the object.

| Field | Value |
|---|---|
| Habitat | Resin Gallery |
| Threat | Bursts in white light or on touch; spores slow and blur; noise calls the Lank |
| Tell | A slow amber pulse, a sweet smell, a swollen chest pod |
| Counter | Red light, crouch, keep distance, harvest with a red lamp |
| Reward | Resin sample, 35 Dross, Research |
| Art | `assets/entities/bloom.jpg` |

**Behaviour:**

1. A human-shaped resin growth embedded in the wall or floor.
2. In white light within 6m, or on touch, it bursts.
3. The burst creates a 20m noise, a spore cloud (6m), and a 6-second slow with blurred vision.
4. The spores attract Silt Fry.
5. A player can harvest it safely with red light and a 3-second hold. This yields a resin sample.
6. It regrows after 10 minutes. It is a resource, not a one-time prop.

**Fairness:**

- It cannot burst while a player is in a grab.
- The first Bloom is always in red light, so the player sees the safe mode.
- The spore cloud is visible and has a clear edge.

**Audio:** a soft pop, a wet exhale, a spore hiss.

**Design use:** it makes loot a light decision. White light is fast and dangerous. Red light is slow and safe. That is the core loop in one prop.

---

## 8. Combination rules

Some entity pairs are unfair. These rules are hard:

1. The Bellkeeper cannot ring while the Lank is hunting.
2. The Choir cannot scream within 20 seconds of a Lank hunt.
3. The Drowned cannot grab during the extraction hold.
4. Two Drowned cannot grab the same player.
5. A Bloom cannot burst within 3m of a locker a player is inside.
6. Silt Fry cannot spawn in the same room as a Bellkeeper.
7. No more than two support entities can be active in one room.
8. The Director must leave one clean route out of every room.

The goal is pressure, not a pile-up.

---

## 9. Entity content safety

Roblox horror can be mature, but gore and realistic human suffering are risky. The roster uses:

- Black ichor, water, resin, and fibre instead of blood.
- No teeth, no exposed organs, no dismemberment.
- No child characters, no real-world violence, no self-harm.
- No jumpscare face flashes.
- A photosensitivity-safe flicker option.

Every entity is a **place** or a **folklore thing**, not a real person. This keeps moderation predictable and the tone sad rather than cruel.

---

## 10. Production priority

| Priority | Entity | Why |
|---|---|---|
| P0 | The Lank | The game is about it |
| P0 | The Drowned | Water needs a threat |
| P1 | The Bellkeeper | Gives junctions a timer |
| P1 | The Bloom | Makes light a loot choice |
| P2 | Silt Fry | Cheap, reusable tension |
| P2 | The Choir | Best with voice chat; needs safety review |

Build P0 for the vertical slice. Add P1 for alpha. Add P2 for beta.

---

## 11. Art checklist per entity

- [ ] Full-body model sheet: front, side, back and scale (P1/P2 in `15_BACKLOG.md`)
- [ ] Front, side, back views
- [ ] Height chart against a 1.8m human
- [ ] Three behaviour poses
- [ ] Material close-up
- [ ] Sound reference sheet
- [ ] Low-poly Roblox proxy
- [ ] Animation list
- [ ] Codex portrait
- [ ] Moderation review

---

## 12. Entity codex text (draft)

**The Drowned**
> The water in the bunks is only waist deep. That is why we stopped using the catwalk. That is why Jenn is still down there. If you see a hand, do not reach for it. It is not asking for help. It is asking for weight.

**The Bellkeeper**
> It was a diver once. The bell came later. When it rings, the dark comes to listen. Cut the rope, not the bell. The bell is the only thing it remembers.

**The Choir**
> It knows my name because I said it. It knows my mother's name because I said that too. Do not answer. Do not correct it. It only wants to learn how to sound like us.

**Silt Fry**
> They are not dangerous. They just want the light. The problem is that you need the light, and they are very good at taking it.

**The Bloom**
> Amber grows on bone. It grows on us. It is warm and it smells like the kitchen at home. Do not put the white lamp on it. It thinks light is morning. It opens.
