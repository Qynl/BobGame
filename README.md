# HOLLOWDEEP

**The dark below remembers.**

A co-op descent horror game set in a flooded mine. One blind thing follows the light home.

`Pre-production package` · `Planning and visual assets only` · `39 concept images` · `21 numbered documents` · `No game build yet`

![HOLLOWDEEP key art](assets/keyart/hero-wide.jpg)

---

## What this repository is

This is the **complete pre-production package** for HOLLOWDEEP:

- The finished game idea, design, lore and monster bible.
- 39 concept images: in-game look targets for the Lank, five support entities, the bunker hub, fourteen room cards, props and key art.
- Stylised game art in the spirit of Pressure: chunky readable shapes, painted textures, thick fog, near-black frames and one saturated light per shot. Scary, not photoreal.
- Research on Pressure and other co-op horror games.
- Unity and Roblox technical plans.
- A 12–18 month roadmap with milestones, budget and exit tests.
- QA, playtest, monetisation, risk, backlog and launch plans.

**By request, this package contains no playable Unity or Roblox build.** The engine documents are build briefs for later. There is no game code, scene, place file or plugin.

The GitHub repository is named `BobGame`. The game is HOLLOWDEEP.

### Repository settings

- **Description:** HOLLOWDEEP — a co-op descent horror game. Pre-production plan and visual bible.
- **Topics:** `horror-game`, `game-design`, `game-plan`, `roblox`, `unity`, `concept-art`, `monster-design`.
- **Social preview:** upload [`assets/branding/social-preview.jpg`](assets/branding/social-preview.jpg) in Settings → General.
- **Default branch:** `main`.
- **Code:** none yet, by request. The first build starts at milestone M1.

---

## The hook

You are a **Sump Diver** for Meridian Survey. You enter the **Sump House**, a physical 3D hub built into a sealed concrete bunker and pump station. You take a contract, choose a lamp and two tools, and ride the cage lift into the flooded mine.

Your job: restore pumps, flip breakers, recover resin, and come back up. The water is rising. The Lank is listening.

It is five metres tall. It is made of wet black thread. It has no eyes. It hears every step and follows every white light. It is not a monster to kill. It is a rule to learn.

---

## The Lank

![The Lank — silhouette study](assets/monster/lank-silhouette.jpg)

**Locked design.** Tall funnel head, wide at the top and narrow at the chin. Two huge hollow sockets. No eyes, no glow, no nose. A long vertical mouth of thin needle teeth. Body of wet black filament, not muscle. Arms too long, hands with five claws. Legs too long, feet that splay into roots. **5.2 m tall.** A 1.8 m human reaches the thigh.

- **Blind.** It cannot see you.
- **Hears** footsteps, splashes, doors, tools, breathing.
- **Follows white light** within 28 m. Red light within 6 m. Off: invisible.
- **Follows the tether hum** every 45 seconds while you are clipped in.
- **Listens** every 8–12 seconds. Freeze.
- **Grabs** for six seconds. Use a flare or be pulled into the dark.
- **Never** enters the lift or the hub. **Never** spawns in your view. **Never** kills without a tell.

![The Lank — needle mouth detail](assets/monster/lank-mouth.jpg)

Full bible: [`docs/02_MONSTER_THE_LANK.md`](docs/02_MONSTER_THE_LANK.md) · Design sheet: [`assets/monster/lank-design-board.jpg`](assets/monster/lank-design-board.jpg) · Scale sheet: [`assets/monster/lank-scale.jpg`](assets/monster/lank-scale.jpg)

---

## The game

| Field | Value |
|---|---|
| Genre | First-person co-op descent horror |
| Players | 1–4 |
| Run length | 12–18 minutes |
| Platform | Roblox (free), Unity/PC (premium) |
| Audience | 13–24, fans of Pressure, Lethal Company, Content Warning |
| Camera | First person |

### Three tensions

1. **Light vs. safety.** White light shows the way and calls the Lank. Red light is safe and short.
2. **Noise vs. speed.** Sprinting saves time and gives you away. Walking is quiet and slow.
3. **Greed vs. extraction.** The best loot is deeper, and the water is always rising.

### The core loop

```text
Sump House -> contract -> loadout -> cage lift -> 10 rooms
-> objectives -> flood rises -> Lank hunts -> extraction
-> Dross + Research -> cosmetics, lore, deeper contracts
```

Death is a tax, not a wipe. You lose carried loot, not your gear. Every death unlocks a Field Note that teaches one rule.

---

## The 3D lobby

The hub is a **physical place**, not a menu. You walk to the dive board, talk to Marn in her cage shop, read the codex wall, and stand in the cage lift to start. The lift physically descends. There is no full-screen lobby UI.

![The Sump House](assets/lobby/sump-house-wide.jpg)

- **Dive board:** three contract cards with red string.
- **Marn's cage:** a steel decompression chamber turned into a shop. Extinguishers, oil, lamps, charms.
- **Lockers:** suit, lamp skin, loadout.
- **Codex wall:** Field Notes from dead divers.
- **Map table:** discovered rooms and the flood forecast.
- **Cage lift:** the queue, the transition, the way home.

More: [`docs/04_LEVEL_DESIGN.md`](docs/04_LEVEL_DESIGN.md)

---

## The roster

Six entities, six questions. No single reflex keeps you alive.

| Entity | Home | Counter |
|---|---|---|
| **The Lank** | All strata | Douse white light, crouch, hold breath, flare |
| **The Drowned** | Waist-deep water | Stay on catwalks, wrench, flare |
| **The Bellkeeper** | Junctions | Cut the clapper or use the ring as bait |
| **The Choir** | Choirworks | Ignore the voices, cut the root |
| **Silt Fry** | Shallow water | Red light, stand still, flare |
| **The Bloom** | Resin Gallery | Red light, distance, careful harvest |

![The Drowned](assets/entities/drowned.jpg)

Full roster: [`docs/17_ENTITY_ROSTER.md`](docs/17_ENTITY_ROSTER.md) · Gallery: [`assets/GALLERY.md`](assets/GALLERY.md)

---

## What is inside

### The plan

| Document | What it covers |
|---|---|
| [`00_ONE_PAGE_PITCH.md`](docs/00_ONE_PAGE_PITCH.md) | The game in one page |
| [`01_GAME_DESIGN.md`](docs/01_GAME_DESIGN.md) | Full design, loop, systems, content, scope |
| [`02_MONSTER_THE_LANK.md`](docs/02_MONSTER_THE_LANK.md) | Art lock, anatomy, AI, audio, lore |
| [`03_WORLD_AND_LORE.md`](docs/03_WORLD_AND_LORE.md) | Carrow, Meridian, timeline, strata, endings |
| [`04_LEVEL_DESIGN.md`](docs/04_LEVEL_DESIGN.md) | Hub layout, room kit, metrics, pacing |
| [`05_ART_DIRECTION.md`](docs/05_ART_DIRECTION.md) | Palette, lighting, materials, stylised game look |
| [`06_AUDIO_DIRECTION.md`](docs/06_AUDIO_DIRECTION.md) | Sound layers, monster recipe, mix, licensing |
| [`07_UNITY_TECH_PLAN.md`](docs/07_UNITY_TECH_PLAN.md) | Unity 6.3 build brief |
| [`08_ROBLOX_TECH_PLAN.md`](docs/08_ROBLOX_TECH_PLAN.md) | Roblox/Rojo build brief |
| [`09_ROADMAP_AND_MILESTONES.md`](docs/09_ROADMAP_AND_MILESTONES.md) | 12–18 month plan, budget, exit tests |
| [`10_RESEARCH_AND_REFERENCES.md`](docs/10_RESEARCH_AND_REFERENCES.md) | Pressure, horror lessons, technical sources |
| [`11_QA_AND_PLAYTEST.md`](docs/11_QA_AND_PLAYTEST.md) | Test matrix, telemetry, playtest script |
| [`12_MONETIZATION_AND_LIVE_OPS.md`](docs/12_MONETIZATION_AND_LIVE_OPS.md) | Cosmetics, pricing, seasons, ethics |
| [`13_RISK_REGISTER.md`](docs/13_RISK_REGISTER.md) | 15 risks, mitigations, kill criteria |
| [`14_ASSET_MANIFEST.md`](docs/14_ASSET_MANIFEST.md) | Every image, size, use, production queue |
| [`15_BACKLOG.md`](docs/15_BACKLOG.md) | M1–M2 tasks with acceptance criteria |
| [`16_LAUNCH_CHECKLIST.md`](docs/16_LAUNCH_CHECKLIST.md) | 8-week launch runbook |
| [`17_ENTITY_ROSTER.md`](docs/17_ENTITY_ROSTER.md) | 6 entities, counters, combo rules |
| [`18_ROOM_BIBLE.md`](docs/18_ROOM_BIBLE.md) | 14 room dossiers, variants, in-frame scares, validation |
| [`19_GENERATION_SYSTEM.md`](docs/19_GENERATION_SYSTEM.md) | Seeded contracts, slots, graph, Director, flood, tests |
| [`20_SCARE_LEDGER.md`](docs/20_SCARE_LEDGER.md) | 40 staged scares, escalation, staging rules |

The room bible (`18`), the generation system (`19`) and the scare ledger (`20`) turn the room kit into 14 authored rooms, a seeded 10-room contract generator, and 40 staged scares. Each room has one thing in frame that should not be there.

### The visuals

| Folder | Contents |
|---|---|
| [`assets/monster/`](assets/monster/) | Lank silhouette, socket, mouth, design sheet and scale |
| [`assets/entities/`](assets/entities/) | Drowned, Bellkeeper, Choir, Silt Fry, Bloom |
| [`assets/lobby/`](assets/lobby/) | Sump House interior, dive board, shop, lift, exterior |
| [`assets/rooms/`](assets/rooms/) | 15 room look targets |
| [`assets/props/`](assets/props/) | Lamp, suit, breaker, resin, flare |
| [`assets/keyart/`](assets/keyart/) | Cover, hero wide, Roblox thumbnail |
| [`assets/lore/`](assets/lore/) | Field Notes wall |
| [`assets/branding/`](assets/branding/) | Logo, social preview, 512×512 Roblox icon |
| [`assets/GALLERY.md`](assets/GALLERY.md) | All 39 concept images, plus 3 branding files |

---

## Why it is not a Pressure clone

HOLLOWDEEP learns from Pressure's walkable hub, readable rules, short runs, and death-as-knowledge loop. It does not use Pressure's names, characters, facility, monsters, or art.

| Pressure | HOLLOWDEEP |
|---|---|
| Deep-sea blacksite | Flooded mine under a dying town |
| Long 100-room expedition | Short 10-room contract |
| Many room-specific monsters | One persistent stalker + five support entities |
| Flashlight battery | White/red lamp that attracts or hides |
| Submarine bay | Physical Sump House and cage lift |
| Hiding is the main counter | Tether, lamp mode, breath, noise, flare |
| Paid revives | No paid revives, no pay-to-win |

The tether is the signature: it recharges your lamp, but it hums, and every 45 seconds the Lank learns your room. Clip in to survive. Unclip to hide. Argue with your friends.

Read the research: [`docs/10_RESEARCH_AND_REFERENCES.md`](docs/10_RESEARCH_AND_REFERENCES.md)

---

## Roadmap at a glance

| Milestone | Weeks | Goal |
|---|---|---|
| M0 Plan | 0–2 | This package. Art lock. |
| M1 Greybox | 3–8 | Prove the loop. 10-minute run. |
| M2 Vertical slice | 9–16 | Prove the quality. 15-minute Floodworks. |
| M3 Alpha | 17–26 | 3 strata, 4 entities, co-op. |
| M4 Beta | 27–36 | 5 strata, mobile, data, moderation. |
| M5 Roblox launch | 37–42 | Soft launch and learn. |
| M6 Live ops | 43–52 | Season 1: The Black Tide. |
| M7 PC demo | 45–56 | Steam demo and Next Fest. |
| M8 1.0 | 57–72 | 6 strata, 3 endings. |

Full plan: [`docs/09_ROADMAP_AND_MILESTONES.md`](docs/09_ROADMAP_AND_MILESTONES.md)

---

## How to use this package

1. Read the one-page pitch.
2. Approve or change the Lank design. It is the brand.
3. Review the hub and the 10-room Floodworks layout.
4. Choose the first engine. The plan says Roblox first.
5. Fund the 8-week greybox. Do not start with art.

**Next gate:** approve the Lank, the Sump House, and the 8-week greybox plan.

Backlog: [`docs/15_BACKLOG.md`](docs/15_BACKLOG.md) · Risks: [`docs/13_RISK_REGISTER.md`](docs/13_RISK_REGISTER.md) · Launch: [`docs/16_LAUNCH_CHECKLIST.md`](docs/16_LAUNCH_CHECKLIST.md)

---

## A note on the monster art

The creature is locked to the project owner's sketch. The sketch supplied in chat still does not reach the workspace as a file, so the monster pages use stylised 3D game studies of it: a near-black silhouette, a socket macro and a mouth macro. The body is wet black fibre, the sockets are holes with no glow, and the teeth catch one glint. These are studies, not a new design and not a final 3D model.

Put the original scan in [`assets/monster/original-upload/`](assets/monster/original-upload/) when you have it. The original is the highest authority. When the file is added, it replaces the study panels one for one.

![The Lank design sheet](assets/monster/lank-design-board.jpg)

---

## Licence

All rights reserved. See [`LICENSE`](LICENSE).

HOLLOWDEEP is an original project. It is not affiliated with Pressure, Urbanshade, Lethal Company, Phasmophobia, Content Warning, or Roblox. All third-party names belong to their owners.
