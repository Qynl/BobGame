# THE LANK — Monster Bible

| Field | Value |
|---|---|
| Version | 1.2 |
| Classification | Meridian Survey: Entity C-07 "The Lank" |
| Height | 5.2 m standing; 2.2 m folded |
| Mass | 38 kg dry; 210 kg wet |
| First contact | Sump shaft 4, 1974 |
| Threat | Lethal grab; cannot be killed |

> "It went down with a lamp. It came back with the dark in it."
> — Field Note 07, Marn Alder

---

## 1. The one-sentence rule

**The Lank is blind. It hears movement and follows light. Turn off the white lamp, stay quiet, and it will pass.**

Every mechanic, animation, and sound must support that sentence.

---

## 2. Visual design

### 2.1 Reference

The creature is locked to the concept sheet supplied by the project owner:

- Tall, funnel-shaped head, wider at the top.
- Two large, hollow eye sockets. No eyes. No glow.
- A vertical mouth from below the sockets to the chin, filled with long needle teeth.
- Body made of wet black filament, torn roots, and cable-like strands. Not solid flesh.
- Arms too long, hands with five thin fingers.
- Legs thin, splayed at the feet, like a burnt tree walking.
- Human scale marker: 1.8 m. The creature is almost three times that.

**Lock files:**

- `assets/monster/lank-silhouette.jpg` — in-game silhouette for the 30 m read test.
- `assets/monster/lank-eye.jpg` — socket macro. A hole in wet fibre. No eye, no glow.
- `assets/monster/lank-mouth.jpg` — vertical needle mouth macro.
- `assets/monster/lank-design-board.jpg` — dark one-page sheet built from the silhouette, socket and mouth.
- `assets/monster/lank-scale.jpg` — 5.2 m against a 1.8 m diver, with a metre ruler.

The lock is the silhouette, the socket and mouth macros, and the written rules below. The uploaded sketch still does not reach the workspace as a file. Put the original scan in `assets/monster/original-upload/` when you have it. Do not invent anatomy.

**Look:** the studies are stylised 3D game art, not photographs and not a final model. The body is near-black with a thin cold rim light. The sockets stay pure black holes. The teeth catch one glint. The creature is always the darkest thing in the frame.

**Hard visual lock:**

- Head is a tall inverted trapezoid, wide at the top and narrow at the chin. No hat brim.
- Two vertical oval sockets, pure black. No rim glow. No eyeballs.
- No nose. No lips. No skull bone.
- Mouth is a vertical slit from below the sockets to the chin, with dozens of thin needle teeth.
- Body is woven wet filament, not muscle. No ribcage, no abs, no pelvis.
- Arms 2.4 m, hands with five long claws. Legs 3 m, root-like splayed ends. No shoes.
- Matte black with wet specular highlights. Fine fibres drift in still air.
- The studies are built from the owner's sketch, not a new design. The written rules below win over every image.

### 2.2 Shape language

- **Silhouette:** a hanging black tear. Wide head, narrow chest, long limbs.
- **Read at distance:** two empty sockets and a vertical mouth. No other details are needed.
- **Read at close range:** individual filaments move in still air. Small pieces break off and hang.
- **No armour, no clothes, no weapons.** It is naked, but not human.
- **No eyeshine.** The sockets must read as holes, not glowing eyes. This is a hard rule.

### 2.3 Surface and colour

| Part | Colour | Material | Notes |
|---|---|---|---|
| Filament body | #050505 to #101010 | Wet, rough | Specular highlights only from lamps |
| Sockets | #000000 | Unlit | Light does not enter |
| Teeth | #D8D3C3 | Bone, matte | Slightly uneven, wet |
| Mouth interior | #1A0808 | Wet | Dark red-black, not gore |
| Resin traces | #D9A441 | Glossy | Only on old wounds, rare |

No blood. When it is hit by a flare, it sheds black wet fibres and retreats. This keeps the game inside Roblox moderation and makes the creature stranger.

### 2.4 Scale and proportions

| Part | Size |
|---|---|
| Total height | 5.2 m |
| Head height | 0.9 m |
| Head width | 0.8 m at the top |
| Shoulder width | 0.55 m |
| Arm length | 2.4 m |
| Hand length | 0.5 m |
| Leg length | 3.0 m |
| Limb thickness | 0.06–0.12 m |
| Foot spread | 0.9 m |
| Filament length | 0.05–1.0 m |

The head is too large for the neck. The arms are too long for the body. The feet are too wide for the legs. This creates the uncanny read: it should not be able to stand, but it does.

---

## 3. Anatomy and movement

### 3.1 Body

- The body is a colony of filaments around a hollow core. There is no skeleton.
- It moves by tightening and relaxing strands, like a rope under load.
- It can fold its head down into its chest to fit through a 1.2m door.
- It can hang from a ceiling by its arms and lower its head to eye level.
- It leaves wet black fibres on doorframes and ladders. These are trace evidence for players.

### 3.2 Walk cycle

- Slow, too-tall walk: 1.2 m/s. The head leads, the body follows.
- Each step is a wet creak and a soft click of filaments.
- The arms hang and drag. The fingers curl and uncurl.
- It never runs like a human. The hunt is a **lope**: 7 m/s, body low, arms pushing off walls, head steady.

### 3.3 Listen pose

The most important animation in the game.

1. Head snaps 20° to the side.
2. Body stops. Filaments rise like hair in water.
3. A low sub-bass tone and a wet, listening click.
4. Holds for 3 seconds.
5. Head turns toward the loudest recent sound.
6. Moves to that point.

If the player is moving during the listen, they made a mistake. If they freeze and hold breath, they are safe unless the sound was within 2m.

### 3.4 Grab

1. It stops 2m away.
2. Head tilts. A sharp inhale.
3. 0.8-second wind-up: arms open.
4. Grab: the player is lifted. Camera shakes. The world tilts.
5. 6-second struggle. The player can use a flare. A teammate can hit it.
6. If not freed, it folds into the nearest vent with the player. The screen goes black. Death.

No instant grab from behind without a wind-up. No grab in the lift, the hub, or the first 45 seconds of a run.

### 3.5 Movement constraints

- Cannot enter the lift cage.
- Cannot enter the Sump House.
- Cannot cross running water above knee height (it will not follow into the Underlake; it waits at the shore).
- Can use vents and ceiling routes to reposition off-screen.
- Will not spawn within 25m of a player or in their view cone.

---

## 4. Senses and rules

| Sense | Range | Trigger | Counter |
|---|---|---|---|
| Hearing: crouch | 2m | Continuous | None needed |
| Hearing: walk | 8m | Continuous | Crouch, stop |
| Hearing: wade | 12m | Continuous | Move slowly, use catwalk |
| Hearing: sprint | 22m | Continuous | Stop sprinting |
| Hearing: breath | 3m | Continuous when not holding | Hold breath |
| Hearing: door | 10m | One event | Open slowly? No, just accept |
| Hearing: breaker | 25m | One event | Time it after a listen |
| Hearing: flare | 40m | One event | Use only to escape |
| Light: white | 28m | While on and line of sight | Turn off, use red |
| Light: red | 6m | While on | Keep distance |
| Tether hum | Whole level | Every 45s while clipped | Unclip |
| Touch | 2m | Grab | Flare, distance |

**It cannot see.** It does not react to players who stand still in the open with the lamp off. It can walk past a player 1m away if they are silent.

**It is not omniscient.** It investigates the last known noise or light position. It searches for 10 seconds, then returns to patrol.

**It remembers.** It remembers the last three hiding spots it checked and the last two rooms where it heard a player. This prevents locker camping.

---

## 5. AI state machine

```mermaid
stateDiagram-v2
    [*] --> Dormant
    Dormant --> Patrol: run starts / director wakes
    Patrol --> Listen: every 8-12s
    Listen --> Patrol: no stimulus
    Listen --> Investigate: heard noise / felt light
    Patrol --> Investigate: stimulus within range
    Investigate --> Listen: arrive, search
    Listen --> Hunt: player within 8m or light within 12m
    Hunt --> Grab: within 2m
    Hunt --> Search: lost target
    Search --> Listen: 10s
    Grab --> Retreat: flare / interrupted
    Grab --> Kill: 6s
    Retreat --> Patrol: 8s
    Kill --> Patrol: 25s cooldown
```

### 5.1 States

| State | Behaviour | Tell |
|---|---|---|
| **Dormant** | Off-map. No presence. | Silence; lamps steady |
| **Patrol** | Walks a route through 3–5 rooms. Slow. | Distant creak, dripping fibres |
| **Listen** | Stops, tilts head, samples noise. | Sub-bass, filaments rise |
| **Investigate** | Moves to last stimulus. Searches. | Footsteps get closer; lamp flicker |
| **Hunt** | Fast lope to the player. | Inhale, wet crack, fast creaks |
| **Search** | Circles last position, checks 2 hiding spots. | Sniffing click, locker rattle |
| **Grab** | 6s struggle. | Camera tilt, breath in the ear |
| **Retreat** | Leaves after flare. | Black fibres, fading creak |
| **Kill** | Player is taken. Cooldown 25s. | Screen black, distant lift sound |

### 5.2 Director rules

The **Director** is a separate system that decides when the Lank is allowed to be near.

| Rule | Value |
|---|---|
| Grace period at run start | 45 seconds |
| Minimum spawn distance | 25m |
| First close pass | After first objective |
| Minimum time between hunts | 60 seconds |
| Maximum hunts per 5 minutes | 2 |
| Final hold | 1 scripted approach |
| Safe zones | Lift cage, Sump House, first room entry |
| Rubber banding | If players are idle 90s, a distant pass, not a kill |

The Director tracks **intensity** (0–100). Objectives, loot, and time raise it. Dousing lights and hiding lower it. At set thresholds, the Director triggers a pass, a hunt, or a retreat. This creates a rhythm instead of random aggression.

### 5.3 Fairness rules

1. No spawn in the player's view cone.
2. No grab without a 0.8s wind-up and an audio tell.
3. No grab in the first 45 seconds of a run.
4. No grab while a player is in the lift or hub.
5. Every hunt has at least one escape route: a locker, a dark corner, a red lamp, or a vent the player can reach in 3 seconds.
6. If a player is grabbed twice in 2 minutes, the Director eases off for 90 seconds.
7. If a player is alone and the team is dead, the Director gives one free pass before the final hunt.

---

## 6. Audio design

The Lank has four sound layers. They should be mixed so players can identify the state with their eyes closed.

| Layer | Sound | When |
|---|---|---|
| **Body** | Wet rope creak, leather stretch | Always when moving |
| **Breath** | Slow inhale through wet cloth, no exhale | Listen, investigate |
| **Voice** | A low, human hum; sometimes a word that is almost your name | Rare, distant |
| **Impact** | Sharp inhale, wet crack, then silence | Grab wind-up |

**Signature sound:** a cello string played with too much rosin, slowed down, layered with water dripping on metal. It should sound like a rope about to break.

**Silence rule:** when the Lank is within 6m, all ambient sound drops by 12 dB except the player's breath and heartbeat. This is the "close" tell. It is more frightening than a sting.

**Music:** none during a hunt. A single sub-bass pulse at 40 BPM, rising with proximity. The hub has diegetic radio music only.

---

## 7. Animation list

| Animation | Length | Notes |
|---|---|---|
| Idle | 8s loop | Filaments drift; head slowly scans |
| Walk | 2.4s loop | Too-tall, dragging arms |
| Listen | 3s | Head snap, freeze, sub-bass |
| Investigate | 4s loop | Low crouch, hands near floor |
| Hunt lope | 1.2s loop | Body low, arms push walls |
| Search | 2s loop | Head sweeps, checks lockers |
| Grab wind-up | 0.8s | Arms open, inhale |
| Grab hold | 6s | Player lifted; camera tilt |
| Retreat | 2s | Folds backward into vent |
| Vent fold | 1.5s | Head tucks, filaments compress |
| Ceiling crawl | 2s loop | Optional; used for scares |
| Death | 1s | Cut to black, no gore |

**Animation principles:**
- The head is the acting centre. It always moves first.
- Limbs lag behind the head by 0.2s.
- Filaments have secondary motion, even when the body is still.
- No sudden 90° snaps. Use 3-frame fast turns, not instant.
- The creature never runs on two legs in a human way. It pulls itself.

---

## 8. Production plan

### 8.1 Unity (prototype)

- Build from primitives: capsules, cylinders, and a custom mesh for the head.
- Animate procedurally in `LankAnimator.cs`: head bob, limb sway, filament quiver.
- Use a `SkinnedMeshRenderer` only in the art pass. The prototype uses rigid parts.
- Shader: Standard, black, smoothness 0.75, metallic 0.1.
- Eyes: unlit black spheres with a 0.02m rim light? No. Use black material and a subtle inverted normal. Keep them voids.
- Audio: procedural clips generated at runtime for creak and breath, replaced by recorded assets later.

### 8.2 Roblox (launch)

- 18–24 parts, welded with Motor6D for limbs.
- Custom rig, not R15. Server-owned CFrame movement.
- Use `SmoothPlastic` for the body, `Slate` for the head, `Neon` only for the faint resin traces.
- Animation via CFrame tweens on the server; replicate at 20 Hz.
- Keep the model under 2k triangles if meshes are added later.
- LOD: a 6-part silhouette version beyond 60 studs.

### 8.3 Art pass checklist

- [ ] Head sculpt with hollow sockets and needle teeth
- [ ] Filament cards and hair strips
- [ ] Wetness pass with local light response
- [ ] Four idle variations
- [ ] Listen, hunt, grab, retreat animations
- [ ] Fibre decals on doorframes
- [ ] Death screen illustration
- [ ] Codex portrait
- [ ] Roblox LOD model
- [ ] Scale check against the 1.8m human marker

---

## 9. Do and do not

**Do:**
- Keep the silhouette simple and readable.
- Use silence and wet sounds more than roars.
- Let the player see it pass and not notice them.
- Show the rules in the first three deaths.
- Make the eyes holes, not lights.
- Let it be pitiful for one second after a kill. A low, almost human hum.

**Do not:**
- Give it glowing eyes.
- Add gore or dismemberment.
- Let it sprint at the player with no wind-up.
- Let it spawn behind a player with no tell.
- Make it speak full sentences. One almost-word is enough.
- Make it a generic "SCP" with a document dump. The lore is in the walls, not a wiki.

---

## 10. Field Notes (unlock text)

These are the in-game codex pages. Each death unlocks one. They teach the rules through the voice of dead divers.

**Note 01 — "It has no eyes"**
> Vane's file says the sockets are empty. I thought that was a metaphor. It walked past me in the pump hall. I had the lamp off. It stopped a metre from my face. It was listening to the water, not me. Do not run. Do not breathe. It is not looking for you. It is looking for what you do.

**Note 02 — "White brings it"**
> We kept the white lamp on because the corridor was black. It came from the ceiling. The light did not scare it. It was a signal. Red is safe. Red is close. White is a dinner bell.

**Note 03 — "The cable sings"**
> The tether charges the lamp, but it hums. Every forty-five seconds, it knows the room. I cut mine. I had to. I found the valve with a match. I do not regret it. I regret the sound the cable made when I cut it.

**Note 04 — "It remembers the lockers"**
> It checked the same locker three times. It never opened the one behind it. It remembers where we hide. Change spots. Use the silt. Use the bunks. Do not go back.

**Note 05 — "The flare is a door"**
> A flare does not hurt it. It gives it something else to look at. Eight seconds. That is enough to run, or to pull a friend out of its hands. Save one. Always save one.

**Note 06 — "Six seconds"**
> It lifts you slowly. You have six seconds. I counted. On the sixth, the dark folds around you. If you have a flare, use it. If you do not, scream. At least your friends will know where you are.

**Note 07 — "Elias"**
> The first diver was Elias Vane. He went down to close the sump valve in 1974. The lift came back empty. Forty metres of black cable on the drum. The cable was not cable. It was hair. I think he is still trying to close the valve. I think he is following our lamps because he wants to come home.

**Note 08 — "The Choir"**
> The voices in the wall are not your friends. They use your friends' words. They only know what they have heard. If you answer, they scream, and the Lank comes. Cut the root. Do not speak.

---

## 11. Locked production decisions

1. **Ceiling grab:** yes, but only in the finale. A second animation, not a new state.
2. **Health bar:** no. The six-second grab struggle is the only health.
3. **Flare:** an 8-second retreat. It does not mark the creature permanently.
4. **Looking while hidden:** yes. The locker slats are important. The player must see it pass.
5. **Voice chat:** optional proximity voice, off until the player enables it. Text pings and tether tugs always work. Under-13 accounts follow platform rules.
6. **Kill presentation:** cut to black. No gore, no body, no scream loop.
