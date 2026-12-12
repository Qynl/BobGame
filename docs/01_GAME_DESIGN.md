# HOLLOWDEEP — Game Design Document

| Field | Value |
|---|---|
| Version | 1.0 (pre-production plan) |
| Date | 11 December 2026 |
| Status | Design locked. Planning and visual package complete. No engine build yet. |
| Platforms | Roblox (free co-op, 1–4 players) and Unity 6 (PC premium, solo first) |
| Genre | First-person descent horror, co-op survival, short runs |
| Run length | 12–18 minutes |
| Team target | 3–5 people for the Roblox version |

> **Logline:** Four divers go down with one lamp each. One blind thing goes down with them. It follows the light home.

> **Scope of this package:** plans, research, milestones and concept art only. There is no playable Unity or Roblox build in this repository. The engine plans are build briefs for later.

---

## 1. One-page pitch

**HOLLOWDEEP** is a short-run co-op horror game set in a flooded mine called the Sump. You are a contract diver for Meridian Survey. You enter through the Sump House, a physical hub built into a sealed concrete bunker and pump station. You take a contract, choose gear, and ride the cage lift into the dark.

Your job is simple: restore pumps, flip breakers, recover resin, and come back up. The problem is **the Lank** — a five-metre figure made of wet black filament with two hollow eye sockets and a mouth full of needles. It cannot see. It hears every step, and it feels every lamp.

You can turn off your light and hide. But then you cannot find the valve, the exit, or your friends. You can keep the light on and work fast. But the Lank will come. The run is a negotiation between being able to see and being alive.

The game is built around three tensions:

1. **Light versus safety.** White light shows the way and calls the monster. Red light is safe but short.
2. **Noise versus speed.** Sprinting saves time and gives you away. Walking is quiet and slow.
3. **Greed versus extraction.** The best loot is always deeper, and the water is always rising.

**Why now:** Pressure proved that a walkable hub, clear monster rules, and short co-op runs work on Roblox. HOLLOWDEEP keeps that readability and adds a single persistent stalker with a light-and-sound ecology, a physical tether, and a hub that is a place, not a menu.

---

## 2. Audience and positioning

**Primary audience:** Roblox players aged 13–24 who play Pressure, Doors, Lethal Company, and Content Warning. They want tension, clear rules, funny deaths with friends, and a reason to return.

**Secondary audience:** PC horror players who want a tight solo/co-op descent game with a strong creature and a hand-built world.

**Platform split:**

| | Roblox | Unity (PC) |
|---|---|---|
| Price | Free | Premium, one purchase |
| Players | 1–4 co-op | 1 player at launch, online co-op later |
| Scope | Full loop, hub, progression, live ops | Vertical slice "The Floodworks" |
| Art | Stylised low-poly industrial | Higher-fidelity first-person |
| Monetisation | Cosmetics and optional convenience | None |
| Purpose | Reach and live service | Portfolio, premium version, console path |

The two versions share lore, monster rules, room grammar, and balance. They do not share code.

---

## 3. Design pillars

| Pillar | What it means | Test for every feature |
|---|---|---|
| **The dark is a resource** | Light is powerful, limited, and dangerous. | Does this make the player choose between seeing and hiding? |
| **Listen before you move** | Sound is the monster's map and the player's main information channel. | Can a blindfolded player understand the threat from audio alone? |
| **Every hand reaches for the same rope** | Co-op is physical: tether, breath, rescues, noise. | Does this make players talk, touch, or pull together? |
| **Descent is a choice** | Depth is reward and risk. | Does this create a "one more room" decision? |
| **Rules before scares** | Every death must be explainable in one sentence. | Can the player name why they died? |

**Anti-pillars:** No jumpscare spam, no random unfair kills, no pay-to-win, no long unskippable cutscenes, no full-screen lobby menu, no gore for shock value.

---

## 4. What we take from Pressure, and what we do differently

HOLLOWDEEP is **inspired by** Pressure. It is not a copy. We do not use Pressure's names, characters, facility, monsters, or art.

| | Pressure | HOLLOWDEEP |
|---|---|---|
| Setting | Deep-sea Hadal Blacksite | Flooded mine under a dying town |
| Structure | Long fixed expedition, ~100 rooms, many entities | Short 10-room contract, one persistent stalker |
| Monster model | Many room-specific monsters with separate rules | One stalker with senses you can manipulate; hazards support it |
| Hub | Submarine bay, walk-in submarines as queues | Sump House, walk-in cage lift as the queue |
| Light | Flashlight and limited batteries | Lamp with white/red modes; white attracts the Lank |
| Unique system | Hiding and entity-specific counters | Tether that powers the lamp and gives away your room |
| Tone | Corporate deep-sea horror with dark comedy | Folk-industrial grief horror, quiet and wet |
| Monetisation | Cosmetics, boosts, revives | Cosmetics only at launch; no paid revives |
| Death | Lose run, unlock documents | Lose loot, unlock field notes that teach one counter |

**What we keep because it works:**
- A walkable hub, not a menu.
- Readable audio tells before every threat.
- Short runs with a clear objective chain.
- Death that gives knowledge.
- Cosmetics that show status.

**What we reject:**
- A new monster rule every room. We want mastery of one creature.
- Paying for a second revive in a run.
- Rooms that are only corridors between scares.

See `10_RESEARCH_AND_REFERENCES.md` for sources.

---

## 5. Core loop

```mermaid
flowchart LR
    A[Sump House hub] --> B[Choose contract]
    B --> C[Loadout: lamp, tool, charm]
    C --> D[Walk into cage lift]
    D --> E[Descend into generated rooms]
    E --> F[Complete 3-4 objectives]
    F --> G{Water rising / oil low}
    G -->|Push deeper| H[Optional loot room]
    G -->|Extract| I[Call lift]
    H --> I
    I --> J[Survive final 30 seconds]
    J --> K[Payout: Dross + Research]
    K --> A
    K --> L[Field notes unlock on death]
```

**Loop time:** 12–18 minutes per contract. 60–120 seconds in the hub.

**Session shape:** 3–6 runs per session. First run is a tutorial contract. Each run ends with either a quiet extraction or a story about a grab.

---

## 6. Controls

| Action | Keyboard / mouse | Roblox | Notes |
|---|---|---|---|
| Move | WASD | Thumbstick / WASD | No jump. Jump breaks tension and level design. |
| Look | Mouse | Thumbstick / mouse | 60° vertical clamp |
| Sprint | Left Shift | Left Shift / L3 | 6 seconds. Loud. |
| Crouch | Left Ctrl / C | Left Ctrl / R3 | Quiet. Slow. |
| Interact | E | E / ProximityPrompt | Doors, valves, breakers, loot |
| Lamp on/off | F | F | White mode by default |
| Red mode | R | R | Safe, short range |
| Hold breath | Right mouse | Right mouse / LT | 8 seconds. Silent, drains stamina. |
| Clip/unclip tether | T | T | Recharge versus stealth |
| Flare | Q | Q | Frees you from a grab once |
| Tug tether (ping) | X | X | Sends a pulse to clipped teammates |
| Pause / settings | Esc | Esc | The only full-screen UI |

Mobile Roblox gets on-screen buttons: lamp, red, breath, interact, flare, tether.

---

## 7. Run structure

### 7.1 Room count and shape

- **10 main-path rooms** plus 2 branches. The Short Contract mutator uses 8 main-path rooms plus 2 branches.
- **Three beats:** entry (1 room), objective body (5 rooms), exit (1 room plus final hold).
- **Graph:** one main path with two side branches. One branch holds an optional loot room. One secret room per run, found by observation.
- **Guaranteed:** at least 2 hiding spots per combat room, 1 oil can per 2 rooms, 1 flare per player, 2 lamp recharge coils.
- **No dead ends without a reward.** A dead end must give loot, lore, or a shortcut.

The 14 room cards, their beats and variants are in `18_ROOM_BIBLE.md`. The seeded generator is `19_GENERATION_SYSTEM.md`. The 40 staged scares are in `20_SCARE_LEDGER.md`.

### 7.2 Contract objectives

Each contract has a primary chain of 3 objectives (4 on Deep contracts) and one optional objective.

| Objective | Interaction | Noise | Reward |
|---|---|---|---|
| **Power** | Flip 3 breakers in order. Each lights a section. | 25m per flip | 30 Dross |
| **Pump** | Turn 3 valves to lower the flood meter. | 18m per turn | 30 Dross, slows water |
| **Salvage** | Carry resin crates or diver tags to the lift. | 10m while carrying | 20 Dross each |
| **Survey** | Photograph 4 anomalies. The flash is white light. | 8m, light 20m | 25 Dross, Research |
| **Rescue** | Find a lost diver's tether and cut it. | 12m | 35 Dross, lore |

Completing the primary chain unlocks the lift. The lift can always be called, but it will not leave until the chain is done. This prevents "rush the exit" and keeps the run honest.

### 7.3 Flood meter

The flood meter starts at 0 and rises over time. It is the clock.

| Level | State | Effect |
|---|---|---|
| 0–39 | Dry | Normal movement |
| 40–69 | Ankle | Footsteps 50% louder; splashes |
| 70–89 | Waist | Movement 25% slower; cannot crouch-sprint |
| 90–99 | Neck | Extraction warning; low rooms close |
| 100 | Drowned | Run fails; players die or are pulled to the lift |

Base rise is 0.09 per second (about 15 minutes to 80). Each completed Pump objective removes 12. Optional loot rooms add 5. This makes the pump objective valuable without making it mandatory.

### 7.4 Extraction

1. Interact with the lift console for 6 seconds.
2. A 30-second hold begins. The lift light is red and safe, but the Lank knows.
3. The Lank makes one final approach from a vent. Players must douse lamps, crouch, and hold breath behind cover.
4. At 0, the cage closes. Survivors get a payout screen inside the lift, not a separate menu.

If any player is held by the Lank when the lift closes, they are left behind unless a teammate frees them. This is the emotional peak of the run.

### 7.5 Death and rescue

- A grab starts a **6-second struggle**. The Lank lifts you and walks to the nearest dark vent.
- A teammate can free you with a flare or a heavy hit from a wrench (one use).
- Solo players can use their own flare during the struggle to escape once.
- If the struggle ends, the player dies. The body stays and can be recovered for their carried loot.
- A dead player becomes a **Lantern** (spectator): they can only ping a faint light for living players. No voice requirement. This keeps dead friends engaged without giving them power.
- Death is a tax: you lose carried loot and contract bonus, not your gear.
- Each death unlocks one **Field Note** page about the cause. Three pages teach the full Lank ruleset.

---

## 8. Player systems

### 8.1 Movement and noise

| State | Speed | Noise radius | Stamina |
|---|---|---|---|
| Crouch | 1.7 m/s | 2m | Regen |
| Walk | 3.2 m/s | 8m | Regen |
| Sprint | 5.6 m/s | 22m | 6s |
| Wading | −25% | +50% | Regen slower |
| Carrying crate | 2.4 m/s | 10m | No sprint |
| Standing still | 0 | 0 (breathing 3m) | Fast regen |

Breathing is a continuous 3m noise radius unless you hold your breath. Holding breath lasts 8 seconds, then you gasp loudly (15m). This is the main tension in a locker.

### 8.2 The Sump Lamp

| Mode | Range | Oil use | Lank attraction | Use |
|---|---|---|---|---|
| Off | 0 | 0 | 0 | Hide, listen |
| White | 18m cone | 1.4/s | 28m | Find routes, read clues, burn Fry |
| Red | 8m cone | 0.35/s | 6m | Move safely, read close text |

- Oil capacity: 100. Cans give +45. Two cans per run minimum, four maximum.
- The lamp flickers when the Lank is within 14m. This is the primary proximity tell.
- White light makes Fry scatter and reveals hidden resin. It also makes you visible to the Lank from 28m.
- The lamp is also your only source of heat. In the Underlake, a dead lamp means cold damage. This is a later-stratum rule.

### 8.3 The tether

- A 55m cable from the lift cage to your harness.
- While clipped and within 30m of the anchor, the lamp recharges at 1.5 oil/s.
- While clipped, the cable hums. Every 45 seconds, the Lank learns your approximate room. This is the cost.
- Unclip with T to move freely and break the hum. The lamp stops recharging.
- The cable can be cut by the Lank if it catches it during a grab (rare). It can be repaired at a recharge point.
- Tug with X. Clipped teammates see a directional pulse. This is the no-voice communication channel.
- Visual: a thin, wet cable with small amber beads of light. It is beautiful and incriminating.

**Why this system matters:** It makes the co-op physical. Players feel the line, follow it home, and argue about clipping it. It also gives the monster a fair reason to find you.

### 8.4 Hiding

- Lockers, under bunks, in silt, behind pump housings.
- Entering a locker makes a 5m noise. The Lank hears it if close.
- While hidden, you can hold breath. It passes if it did not hear you enter.
- If it heard you, it opens the locker. The only escape is your flare.
- Hiding spots are not universal safety. The Lank remembers the last three spots it checked.

### 8.5 Tools and loadout

You carry one lamp and two tool slots.

| Tool | Effect | Limit |
|---|---|---|
| **Flare** | Frees a grabbed player; makes the Lank retreat for 8 seconds | 1 per player |
| **Wrench** | Opens jammed valves; one heavy hit can interrupt a grab | Reusable, loud |
| **Camera** | Survey objective; flash is white light | 12 shots |
| **Noise maker** | Throw to make a 30m distraction for 4 seconds | 2 per run |
| **Oil can** | Refills 45 oil | Carried, slow |
| **Repair kit** | Fixes a cut tether or a broken breaker | 1 use |

Loadout is a choice, not a grind. Gear has no levels. Upgrades are small sidegrades bought with Dross, capped so a new player is never outclassed.

### 8.6 Progression

| Track | Currency | Earned by | Spent on |
|---|---|---|---|
| **Dross** | Soft currency | Objectives, loot, survival | Cosmetics, tool skins, hub decor, small gear sidegrades |
| **Research** | Collection | Survey objectives, secret rooms, first kills | Field Notes, lore, difficulty modifiers, contract access |
| **Renown** | Level | Completed contracts | Strata unlocks, titles |

- Base payout: 100 Dross.
- Objective: +25 each.
- Optional objective: +40.
- Survival bonus: +50.
- Co-op bonus: +10% per extra survivor.
- Death: keep 25% of Dross, lose carried loot and survival bonus.
- First completion of a contract: +100 and a Field Note.

**Target:** a new cosmetic every 3–5 runs, a new stratum every 8–10 runs. No daily chores.

---

## 9. The Lank

The full creature bible is in `02_MONSTER_THE_LANK.md`. The short version:

- **Blind.** Two hollow sockets. It cannot see shapes.
- **Hears** footsteps, splashes, doors, tools, breathing. Sprinting is a dinner bell.
- **Feels light.** White lamp within 28m pulls it. Red within 6m. Off: invisible.
- **Follows the tether hum** every 45 seconds while clipped.
- **Listens** every 8–12 seconds: it stops, tilts its head, filaments rise. This is your window to move.
- **Grabs** at 2m after a 0.8-second wind-up. A grab is a 6-second struggle.
- **Retreats** from flares for 8 seconds. It is not killed. It remembers.
- **Rules are fixed.** No random instant kills, no spawns in the player's view, no attacks in the lift or hub.

**Design test:** after one death, a player should say "I sprinted" or "I kept the white light on" — not "that was random".

---

## 10. Content plan

### 10.1 Strata

| # | Stratum | New idea | Status |
|---|---|---|---|
| 1 | **The Floodworks** | Pumps, breakers, the Lank | Vertical slice |
| 2 | **The Bunkline** | Diver tags, tight lockers, buried dead | Alpha |
| 3 | **The Resin Gallery** | Spore blooms, amber light, vertical routes | Alpha |
| 4 | **The Choirworks** | Walls that mimic voices; sound traps | Beta |
| 5 | **The Underlake** | Boat crossing, cold, deep water | 1.0 |
| 6 | **The Wick** | Finale, choice ending, no tether | 1.0 |

### 10.2 Hazards (support the Lank, not replace it)

| Hazard | Rule | Counter |
|---|---|---|
| **Fry** | Tiny silt shrimp. Swarm the white lamp; blind and slow. | Red light, move slowly, flare |
| **Bloom** | Resin spores. Burst in white light and make a 20m noise. | Red light, crouch, shoot from distance |
| **Choir** | Old speaking tubes mimic a teammate's voice. Answering (interacting) screams and calls the Lank. | Ignore, mark with chalk, cut the root |
| **Bellkeeper** | A drowned miner with a bronze bell for a head. It rings, and the Lank comes. | Cut the clapper, avoid its route, use the ring as bait |
| **Drowned** | Hands in deep water grab ankles. | Keep moving, use the catwalk, cut with wrench |
| **Silt** | Deep soft patches. Sprinting makes a 35m noise and slows you. | Crouch, test with a thrown object |

### 10.3 Difficulty modifiers (unlocked after first win)

- **Night Contract:** emergency lights are dead; Lank moves 10% faster. ×1.5 Dross.
- **Silent Running:** no HUD; only diegetic gauges. ×1.25.
- **Greed:** double loot; flood rises twice as fast. ×1.5.
- **One Lamp:** the team shares one lamp. ×2.
- **No Tether:** no recharge; oil only. ×1.75.

Modifiers are opt-in and visible before the lift. No hidden scaling.

---

## 11. The Sump House (lobby)

The hub is a **physical 3D place**. There is no main menu. The only full-screen UI is pause/settings.

```text
                 [ storm shutters / sky ]
   +--------------------------------------------------+
   |  CODEX WALL     DIVE BOARD        MARN'S CAGE     |
   |  (notes)        (contracts)       (shop)          |
   |                                                   |
   |   lockers      map table            radio bar     |
   |                                                   |
   |                 [ CAGE LIFT ]                     |
   |                  red lamp, water                  |
   +--------------------------------------------------+
                 flooded floor, pump hum
```

- **Spawn deck:** players arrive from the stairs. A chalk wall records the last 10 runs.
- **Dive board:** three contract cards, each with a physical pin and a small in-world panel. Walk up and interact.
- **Marn's cage:** the quartermaster. An old steel decompression chamber converted into a shop cage. Items sit on shelves; you point at what you want. Marn comments on your deaths.
- **Locker room:** suit colour, charm, lamp skin, and loadout. A mirror shows your diver.
- **Codex wall:** pinned Field Notes. Read them in-world. New pages glow faintly.
- **Radio bar:** a social corner with a worn radio. Music is diegetic. Players can sit.
- **The lift:** a cage with a red lamp. Stand inside and interact to start. The cage physically descends through a wet shaft. This hides the loading screen.
- **No menus for core actions.** Shop, contracts, loadout, and queue all happen in the room.
- **Weather:** the storm outside changes with live events. Rare "black tide" nights change lobby light and music.

Full layout and metrics are in `04_LEVEL_DESIGN.md`.

---

## 12. UI and UX

**Diegetic first:**

- Oil is a glass gauge on the lamp, visible in the lower-right of the view.
- Flood depth is a mark on the wall, plus water on the camera.
- Objectives are on a clipboard you can raise (Tab) — a physical item, not a quest log.
- Tether tension is a small amber bead line at the edge of the screen.
- Teammates are shown by tether pulses, not floating names. Name tags appear only within 5m.

**Minimal HUD:**

- Bottom-left: breath/stamina bar, only while relevant.
- Bottom-right: oil gauge, only while the lamp is out.
- Top: one line of objective text, fade after 5 seconds.
- Center: interaction prompt.
- Grabbed: six-second ring and "flare" prompt.

**Settings:** sensitivity, FOV, subtitles for sound cues, reduce camera shake, reduce flicker, colour-blind safe red/green alternatives, master audio, voice chat toggle, photosensitivity mode.

**Accessibility commitments:**
- Every audio tell has a visual subtitle and a screen-edge icon.
- No required colour discrimination: red light also has a distinct hum and icon.
- No quick-time event requires more than one button.
- A "reduced filaments" option lowers the Lank's fine detail for visual comfort.
- Full remapping on PC.

---

## 13. Art and audio direction (summary)

- **Palette:** sump black, wet slate, rust, sodium amber, emergency red, resin gold, bone.
- **Light:** 90% darkness, 10% warm pools. Practical lights. Volumetric fog. Wet specular.
- **World:** real concrete bunker, steel pipes, puddles, practical lamps. No fantasy architecture, no steampunk.
- **The Lank:** wet black filament, hollow sockets, needle mouth, too-long limbs. Studies from the owner's sketch, not a new design. No glowing eyes. No gore.
- **Presence in frame:** every room frame stages one thing that should not be there: a hand, a turned back, a shadow, a black arm. Empty rooms are corridors.
- **Sound:** water, pumps, cable hum, sub-bass, wet creaks. The Lank sounds like a rope under tension and a person breathing through a wall.
- **Music:** sparse. Hub radio only. During hunts, no melody — just pulse and breath.

See `05_ART_DIRECTION.md` and `06_AUDIO_DIRECTION.md`.

---

## 14. Economy and monetisation (summary)

**Roblox:** free. Cosmetics, suit packs, lamp skins, charms, hub radio, and an optional +25% Dross pass. No paid objectives, no paid revives, no loot boxes, no power in a run. Details in `12_MONETIZATION_AND_LIVE_OPS.md`.

**Unity:** one purchase, no microtransactions. Cosmetics earned in-game.

---

## 15. Scope of this package

**In scope (this package):**

- This design and all supporting docs.
- Research, milestones, backlog, QA, monetisation, risk, launch plan.
- Concept art for the Lank, the other entities, the hub, rooms, props, and key art.
- Technical plans for Unity and Roblox. They are build briefs, not code.

**Out of scope (by owner decision for now):**

- A playable Unity or Roblox build.
- Code, scenes, place files, packages, or plugins.
- Online multiplayer, final animation, voice acting, licensed music.
- Console ports, full six strata, UGC, localisation, live-ops tooling.

When production starts, use `09_ROADMAP_AND_MILESTONES.md` and `15_BACKLOG.md` as the gate. Do not start with code before the art lock and the greybox plan are approved.

---

## 16. Success metrics

| Metric | Target | Why |
|---|---|---|
| Tutorial completion | 70% | The first run must teach the rules |
| Run completion (first 3 runs) | 35–50% | Scary but fair |
| D1 retention (Roblox) | 25% | Strong enough for organic growth |
| D7 retention | 10% | Progression and social loop |
| Average session | 25+ minutes | 2+ runs per session |
| Run length | 12–18 min | Respects short play sessions |
| Like ratio | 90%+ | Quality bar |
| Crash-free sessions | 99.5% | Table stakes |
| Reports per 1k players | < 2 | Moderation health |

Telemetry events are defined in `11_QA_AND_PLAYTEST.md`.

---

## 17. Locked decisions

1. One roaming killer (the Lank) plus five support entities, not a roster of room events. See `17_ENTITY_ROSTER.md`.
2. The Lank is blind; light and sound are the rules.
3. The hub is a physical place with no main menu.
4. Short runs, 10 rooms, 12–18 minutes.
5. Tether is the signature co-op system.
6. Death is a tax, not a wipe; gear is kept.
7. No pay-to-win and no paid revives.
8. Roblox first for reach; Unity vertical slice for quality and PC path.

**Parked for v1.1:** voice mimicry by the Choir, a second monster type, PvP mode, user-generated contracts, level editor.
