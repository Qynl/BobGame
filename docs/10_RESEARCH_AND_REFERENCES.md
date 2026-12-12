# HOLLOWDEEP — Research and References

| Field | Value |
|---|---|
| Version | 1.0 |
| Research date | 11 December 2026 |
| Method | Web research, official docs, official/community wikis, reviews, developer interviews |
| Use | This file supports the design and technical plans. It is not a source of assets. |

---

## 1. Executive summary

1. **Pressure proves the model.** A walkable hub, clear monster rules, short co-op runs, and death-as-knowledge can reach a huge audience. It launched on 7 July 2024 and reached about 495M visits and a ~111K–112K concurrent peak by March 2026. The baseline in late 2026 is ~1.2K–1.5K concurrent, which shows the difference between a launch spike and a live game.
2. **Readable rules beat many monsters.** Pressure's entities each test a different habit: hide, look, light, listen, route. HOLLOWDEEP should use one stalker with a deep ruleset, plus five supporting entities that remove options.
3. **The hub is content.** Pressure's Submarine Bay is a physical place with shops, documents, cosmetics, and social rituals. Our Sump House must do the same, not become a menu.
4. **Audio-first is non-negotiable.** Pressure was nominated for Best Use of Audio and Voice at the 2025 Roblox Innovation Awards. Sound cues arrive before visuals. Our Lank is blind; audio is the main channel.
5. **Death is the tutorial.** Pressure unlocks a document about the monster that killed you. Field Notes do this for the Lank and the supporting roster.
6. **Monetise cosmetics, not tension.** Pressure sells suits, charms, boosts, and revives. We reject paid revives and paid objectives. Sell suits, lamps, charms, and hub decor.
7. **Short runs win.** Lethal Company's ~11-minute days, Content Warning's oxygen timer, and Pressure's fixed expeditions all use a hard clock. Our 12–18 minute run with a rising flood is in the same family.
8. **Technical choices are current.** Unity 6.3 LTS is the stable choice; Unity 6.7 LTS is the newest. Built-in Render Pipeline is deprecated but supported through 6.7. Roblox provides official Rojo, DataStore, remote validation, and streaming guidance. Use them.
9. **Originality is a legal and ethical requirement.** We do not use Pressure's names, characters, facility, monsters, art, or code. We use genre conventions and learn from public analysis.
10. **The monster is the brand.** All research points to the same conclusion: the creature must be readable at 30m, sound unique, and obey fixed rules. That is the vertical slice's main test.

---

## 2. Pressure: verified facts

| Fact | Detail | Source |
|---|---|---|
| Developer | Urbanshade: Hadal Division; lead Zeal / YourFriendZeal | https://urbanshade.org/wiki/Pressure |
| Public release | 7 July 2024; console support 15 July 2024 | https://urbanshade.org/wiki/Pressure |
| Genre | First-person co-op roguelite horror in the Hadal Blacksite | https://urbanshade.org/wiki/The_Hadal_Blacksite |
| Core structure | ~115 rooms per expedition, drawn from ~1,433 rooms; doors count down 100 → 1 | https://urbanshade.org/wiki/Main_Expedition |
| Players per run | 1, 2, 3, 4, 8, or 50 (50 via gamepass) | https://urbanshade.org/wiki/Submarine_Bay |
| Lobby | Walkable Submarine Bay in the Faroe Islands; piers, submarines, shops, documents | https://urbanshade.org/wiki/Submarine_Bay |
| Queue | Walk into a submarine; 3–60s departure timers depending on player count | https://urbanshade.org/wiki/Submarine_Bay |
| Monster design | Each entity tests a different habit: hide, look, light, observe, route | https://urbanshade.org/wiki/Monsters |
| Death loop | Death unlocks a document with lore and explicit counterplay | https://urbanshade.org/wiki/Pressure |
| Currencies | Research (in-run), Kroner (meta) | https://urbanshade.org/wiki/Currency |
| Monetisation | Cosmetics, boosts, pets, admin pass, revives, ad revive | https://urbanshade.org/wiki/Gamepasses |
| Peak CCU | ~111K–112K on 28 March 2026 | https://romonitorstats.com/experience/12411473842 |
| Late 2026 baseline | ~1.2K–1.5K concurrent | https://www.roblox.com/games/12411473842/Pressure |
| Visits | ~495.5M; ~1.66M favourites | https://bloxg.com/games/pressure |
| Rating | ~87% positive in Dec 2026 | https://bloxg.com/games/pressure |
| Awards | Nominated for Best Use of Audio and Voice, 2025 RIA | https://newgame.co.jp/metaverse/roblox-innovation-awards-2025 |
| Update cadence | Quarterly majors in 2024–25; ~6–8 months by 2026, with near-monthly patches | https://urbanshade.org/wiki/Update_Logs |

**Caveat:** `urbanshade.org` is a community-maintained "official" wiki, not developer-published documentation. Mechanics can change between patches. Treat numbers as directional.

### 2.1 What Pressure does well

- **Physical hub.** The lobby is a place with diegetic shops and a queue you can walk into. It is not a menu.
- **Readable counters.** The Angler family tells you to hide; Eyefestation tells you to look away; Squiddles tell you to control light; Good People tell you to read the room. Each monster is a habit test.
- **Failure gives content.** Death unlocks a document that teaches the counter. Losing still advances the bestiary.
- **Audio-first cues.** Lights flicker, a roar builds, and the sound tells you what to do before the visual arrives.
- **Social scale.** Free 1–8 player co-op plus a 50-player pass creates clips and shared stories.
- **Live cadence.** Seasonal events and constant patches give lapsed players a reason to return.
- **Distinct world.** Flooded industrial corridors and a corporate deep-sea frame justify scarcity and darkness.

### 2.2 What Pressure does that we will not copy

- **A new monster rule every room.** We want mastery of one stalker.
- **A long fixed expedition.** Our runs are 12–18 minutes, not 100 rooms.
- **Paid revives and paid currency boosts.** We sell cosmetics only at launch.
- **Its names, facility, monsters, and art.** We build an original world.
- **A full-screen shop or document menu.** We keep the hub physical and the codex in-world.

### 2.3 Sources

- Pressure wiki: https://urbanshade.org/wiki/Pressure
- Submarine Bay: https://urbanshade.org/wiki/Submarine_Bay
- Monsters: https://urbanshade.org/wiki/Monsters
- Currency: https://urbanshade.org/wiki/Currency
- Gamepasses: https://urbanshade.org/wiki/Gamepasses
- Main Expedition: https://urbanshade.org/wiki/Main_Expedition
- Update Logs: https://urbanshade.org/wiki/Update_Logs
- Roblox page: https://www.roblox.com/games/12411473842/Pressure
- Stats: https://romonitorstats.com/experience/12411473842
- Review/analysis: https://endsights.com/pressure-roblox
- Review: https://lva-accolades.net/4468/arts-and-entertainment/game-review-pressure

### 2.4 Pressure visual language (art research, December 2026)

This is the reference behind the current art pass. It is a reading of the game's look, not a copy of its assets.

**Rendering.** Hand-authored mid-poly meshes with painted diffuse textures. Not photoreal, and not blocky Roblox parts. Rooms are modular and orthogonal: corridors, L-shapes, T-shapes, catwalks, circular greenhouse rooms. Props are recognisable industrial primitives: pipes, valves, fuse boxes, blast doors, lockers, server racks. Monsters are the opposite: smooth, deformed organic meshes. That contrast is the style.

**Palette.** No published hex values exist. The read is a cool blue-grey base, near-black blue darkness, dim red emergency light, bright green eyes, orange searchlight beams, brown-pink flesh, and verdant green in the oxygen gardens. The environment stays at roughly 10–30 percent saturation. Saturation is reserved for light emitters and gameplay objects. A typical frame holds one cool key, one saturated accent, and near-black everywhere else.

**Lighting.** Darkness is a mechanic, not a mood. A dark room starts a ~40 second timer before dim red emergency lights come on. A single flicker is the tell for the Angler. Bloom, blur and colour correction carry the image. Light sources are diegetic and sparse: ceiling fluorescents, emergency lamps, turret status lights, a green door light, green flares.

**Materials.** Dark grey-green metal with orange-brown rust blooms at edges and fixings. Grey-blue concrete with dark water staining rising from the floor. Everything horizontal has a wet specular sheen. Hazard stripes, coloured floor paths, redaction bars on paper.

**Monster rules.**

1. Silhouette first. Most entities read as one shape at five metres: a mouth, a mass, a tentacle bundle, a light.
2. Emissive eyes are the focal point and usually the brightest thing in frame.
3. Gore is implied, not rendered. Flesh is described as brown, melting, disfigured; the render stays low-detail.
4. One humanising detail on a monster: a cat pin, a wedding ring, a hand-drawn face.
5. The Angler's body is hidden by thick dark blue smoke, so only the face reads. Community sources describe that face as a camera-facing billboard that always looks at you; the official wiki confirms the smoke, not the billboard. Either way, the trick only works because the art is stylised.

**UI and type.** Five fonts, purpose-assigned: Michroma for the main interface, Zekton for tooltips, keycards and notices, Jura for document buttons, Roboto Mono for document body, Sarpanch for action hints. Health sits bottom-left and reddens toward a skull. The hotbar is bottom-centre with numbered slots. No minimap. Documents are monochrome with redaction bars.

**Composition.** First person, roughly 70 degree field of view, camera at about 1.6 m, horizon slightly below centre. 70–85 percent of the frame in shadow. One warm ceiling fixture makes a hard pool at mid-frame. A wet floor gives a vertical specular smear. Something emissive sits at 40–60 percent frame height. The exit door is on the far wall.

**Why it scares without realism.**

1. It withholds the monster's body: a face in smoke, a black shape with a glowing face, a seam in the wall.
2. Stylisation removes the uncanny-valley escape hatch. A semi-real model invites you to read it as a model; a stylised one reads as a thing.
3. Darkness is systematic. Players learn to fear the light changing.
4. Colour is a threat language. You flinch at a hue.
5. The architecture is legible, so any anomaly is instantly visible.
6. Sound does the rendering: muffled audio, footsteps out of sync, breathing in a locker.

**What HOLLOWDEEP takes:** the blue-black base and one-accent rule, the silhouette-first monster, the diegetic light sources, the wide geometric type, the legible corridor with a black exit, and the idea that a stylised frame is scarier than a photoreal one. It does not take the facility, the monsters, the colour code, the keycards, or the fonts as brand assets.

Sources: https://urbanshade.org/wiki/Settings · https://urbanshade.org/wiki/The_Angler · https://urbanshade.org/wiki/Squiddles · https://urbanshade.org/wiki/Wall_Dwellers · https://urbanshade.org/wiki/Eyefestation · https://urbanshade.org/wiki/Searchlights · https://urbanshade.org/wiki/Pandemonium · https://urbanshade.org/wiki/Sebastian_Solace · https://urbanshade.org/wiki/Health · https://urbanshade.org/wiki/Keycard · https://urbanshade.org/wiki/Documents · https://devforum.roblox.com/t/how-do-i-replicatebuild-those-types-of-rooms/3237896
- Ranking: https://www.criticalhit.net/gaming/roblox-horror-games/

---

## 3. Horror design lessons

### 3.1 Lethal Company

- **The job frame makes fear funny.** A quota, a ship, and a bad employer turn panic into stories.
- **Monsters are consequences, not random events.** Players must believe encounters are avoidable.
- **Short days.** ~11-minute real-time scrambles are short enough to lose without rage.
- **Death is a tax.** A small money penalty and a respawn next day; a full wipe loses the ship's scrap.
- **Bodies are objectives.** Carrying a body back is a cooperative job and a natural difficulty balancer.
- **The hub has a role.** The terminal operator is still killable. Safety is never absolute.

Sources:
- Zeekerss dev log: https://www.patreon.com/zeekerss/posts/what-exactly-is-69724231
- PC Gamer: https://www.pcgamer.com/lethal-companys-co-op-horror-comedy-is-like-an-immediately-more-chaotic-and-deadly-phasmophobia/
- Unwinnable analysis: https://unwinnable.com/2024/02/16/lethal-company-and-the-ethos-of-the-bad-job
- Mechanics wiki: https://lethal.miraheze.org/wiki/Mechanics

**What we take:** short runs, death as a tax, bodies as a retrieval choice, social chaos, a hub with a job.

**What we reject:** comedy tone, quota grind, a ship terminal as the main interface.

### 3.2 Phasmophobia

- **Scale difficulty by removing information**, not by adding health. Fewer evidence types, less setup time, faster sanity drain.
- **Progression is knowledge.** The player gets better at reading the ghost, not at out-statting it.
- **Do not give the player a win button.** The developer refused a "capture the ghost" feature because it made the player stronger than the ghost.
- **Insurance teaches risk.** Dying loses gear; insurance returns a percentage.

Sources:
- GDC 2025 Unity Summit: https://schedule.gdconf.com/session/unity-developer-summit-building-fear-the-tech-behind-phasmophobia-presented-by-unity/911621
- GameSpot interview: https://www.gamespot.com/articles/phasmophobia-dev-is-preparing-to-shake-things-up-again/1100-6535210/
- Difficulty table: https://phasmophobia.wiki.fextralife.com/Difficulty_and_Custom_Settings
- PCGamesN interview: https://www.pcgamesn.com/phasmophobia/live-service-interview

**What we take:** knowledge progression, information removal as difficulty, no win button, insurance-style soft failure.

**What we reject:** evidence spreadsheets, a ghost-hunting toolkit, a truck hub.

### 3.3 Content Warning

- **The camera is the objective.** One player films; the group watches the clip later. The recording survives if the camera extracts.
- **A hard oxygen timer** forces an extract-or-greed decision.
- **The hub is a ritual.** Face customization, gear buy, then a couch watch-party.
- **Procedural rooms plus off-screen monster warps** punish camping.

Sources:
- Landfall press kit: https://landfall.se/content-warning-press-kit
- RPS: https://www.rockpapershotgun.com/content-warning-how-to-get-views
- MobyGames: https://www.mobygames.com/game/220980/content-warning

**What we take:** a physical "proof" objective (our camera survey), a hard clock (our flood), a hub ritual, anti-camping director.

**What we reject:** the viral-video frame, the comedy tone, the short 3-day quota.

### 3.4 Dark Deception

- **Guarantee an escape route.** Smarter monkeys made a level impossible, so the team cut the count from 4 to 3.
- **Lives scale with level.** 3 → 4 → 5 lives; grades gate lore.
- **Episodic content hurts cadence.** The director later said the episodic pipeline was a mistake because gaps grew.

Sources:
- Patch notes: https://store.steampowered.com/news/posts?appgroupname=Dark+Deception&appids=332950
- Review: https://goldplatedgames.com/2018/10/15/review-dark-deception
- Dev interview (JP): https://www.gamespark.jp/article/2025/10/01/157932.html

**What we take:** escape routes, no impossible corners, clear grading.

**What we reject:** episodic release, arcade lives, a chapter select.

### 3.5 Proximity voice

- Proximity voice is a tension generator. You can only talk to people near you.
- Splitting for efficiency creates silence; silence is a mechanical state, not a bug.
- Mood whiplash works: fear, then laughter, then fear.
- Give voice a job: the camera operator, the cursed words, the Choir.

Sources:
- Push to Talk analysis: https://www.pushtotalk.gg/p/how-lethal-company-sold-10-million-copies
- Siliconera: https://www.siliconera.com/lethal-company-is-already-the-best-co-op-game-of-2023/
- Cursed Companions dev blog: https://www.gamedeveloper.com/design/how-we-developed-the-co-op-horror-game-cursed-companions

**What we take:** proximity voice, split-and-silence, the Choir as a voice mechanic.

**What we reject:** always-on voice as a requirement. The game must work with text pings and no mic.

### 3.6 Procedural level grammar

- **Socket-and-tile with guaranteed beats.** Lethal Company facilities have a main entrance, a deepest Apparatus room, fire exits, and room counts by size.
- **Branch ends need destinations**, not dead ends. Cap tiles give a reason to explore.
- **Constrain generation for legibility.** Mineshafts are limited to a set distance so the interior stays interconnected.
- **Guarantee landmark encounters.** Pressure forces a specific entity by a specific room.
- **Procedural behaviour can beat procedural architecture.** Phasmophobia randomizes the ghost, not the house.

Sources:
- Dungeon Path analysis: https://dungeonpath.com/posts/lethal-company/interior-layouts-guide
- Steam discussion: https://steamcommunity.com/app/1966720/discussions/0/4140564923177621836/
- V70 dev update: https://steamcommunity.com/app/1966720/discussions/0/600779688755877126
- Phasmophobia GDC: https://schedule.gdconf.com/session/unity-developer-summit-building-fear-the-tech-behind-phasmophobia-presented-by-unity/911621

**What we take:** 10-room grammar, one landmark, one secret, one safe room, guaranteed pacing beats, seeded runs.

**What we reject:** full random dungeons with no authored moments.

---

## 4. Technical research

### 4.1 Unity

| Fact | Detail | Source |
|---|---|---|
| Current LTS | Unity 6.7 LTS `6000.7.0f1`, released 9 Dec 2026 | https://unity.com/blog/unity-6.7-lts-is-now-available |
| Stable LTS | Unity 6.3 LTS, latest patch `6000.3.30f1` (3 Dec 2026), supported to Dec 2027 | https://unity.com/releases/unity-6/support |
| Built-in Render Pipeline | Still supported in Unity 6, including 6.7, but marked deprecated in 6.6/6.7 docs | https://docs.unity.com/en-us/engine/6000.7/manual/render-pipelines/built-in-render-pipeline |
| 3D template packages | ugui 2.0.0, timeline 1.8.6, inputsystem 1.12.0, collab-proxy 2.3.1, visualscripting 1.9.2, development feature | https://packages.unity.com/com.unity.template.3d |
| Legacy Input Manager | Still works in Unity 6, deprecated, not recommended for new projects | https://docs.unity.com/en-us/engine/6000.7/manual/input/legacy/class-input-manager |
| Active Input Handling | Player > Other Settings > Configuration; restart required | https://docs.unity.com/en-us/engine/6000.6/manual/input/introduction |

**Decision:** use **Unity 6.3 LTS** for the first build. It is stable, supported to 2027, and avoids the two-day-old 6.7 release. Use the Built-in pipeline for the greybox, with a migration gate to URP at M2 if the art needs it. Support both input systems in the build plan.

**Risk:** Built-in is deprecated. Do not build a five-year pipeline on it without a URP migration plan. The tech plan includes one.

### 4.2 Roblox

| Fact | Detail | Source |
|---|---|---|
| Rojo structure | Realm-first: `src/ReplicatedStorage`, `src/ServerScriptService`, `src/Workspace`; settings in `default.project.json` | https://create.roblox.com/docs/projects/rojo/fully-managed |
| Rojo template | `src/shared` → ReplicatedStorage.Shared; `src/server` → ServerScriptService.Server; `src/client` → StarterPlayerScripts.Client | https://github.com/rojo-rbx/rojo/blob/master/assets/project-templates/place/default.project.json |
| DataStore | Buffer in memory; save every 180s, on leave, on shutdown, at purchase checkpoints | https://create.roblox.com/docs/cloud-services/data-stores/best-practices |
| Retries | `pcall`, exponential backoff with jitter, cap attempts, process retries in order per key | https://create.roblox.com/docs/cloud-services/data-stores/best-practices |
| UpdateAsync | Prefer when the write depends on the current value or multiple servers may write | https://create.roblox.com/docs/cloud-services/data-stores |
| Session locking | Atomically write a lock in the key metadata; check it before read/write | https://create.roblox.com/docs/cloud-services/data-stores/player-data-purchasing |
| Remote validation | Validate context, type, range, ownership; reject NaN; server is the source of truth | https://create.roblox.com/docs/scripting/security/client-server-boundary |
| Rate limits | ~500 requests/s per client, shared across RemoteEvents of a type | https://create.roblox.com/docs/reference/engine/classes/RemoteEvent |
| StreamingEnabled | On by default in new places; cannot be set from a script | https://create.roblox.com/docs/workspace/streaming |
| Streaming settings | Min 64, target 1024, Improved, PauseOutsideLoadedArea, Opportunistic | https://create.roblox.com/docs/workspace/streaming |

**Decision:** use Rojo 7.7.1, a single place with a hub and a generated run 400 studs below, server-authoritative state, `UpdateAsync` with ordered retries, and streaming. Add session locking before launch. Use a 10 Hz state packet, not a remote per action.

**Risk:** one run per server and no matchmaking in the first design. Plan reserved servers or multiple run slots if concurrency grows.

### 4.3 Platform limits

- Roblox horror moderation is stricter than PC. No gore, no realistic human suffering, no child danger, no self-harm.
- Mobile performance is the lowest common denominator. Target 60 fps on a 3-year-old mid-range phone.
- Voice chat requires age checks and experience settings. The game must work without it.
- AI-generated concept art is fine as reference, but check Roblox's asset and IP rules before shipping any generated image as a decal.

---

## 5. What we borrow, what we reject

| Source | Borrow | Reject |
|---|---|---|
| Pressure | Walkable hub, readable rules, death-as-knowledge, audio-first, short co-op runs | 100-room runs, paid revives, its names and monsters |
| Lethal Company | Short job runs, death tax, body retrieval, social chaos | Comedy tone, quota grind, terminal hub |
| Phasmophobia | Knowledge progression, information-removal difficulty, no win button | Evidence spreadsheets, truck hub |
| Content Warning | Camera objective, hard timer, hub ritual, anti-camping | Viral-video frame, 3-day quota |
| Dark Deception | Escape routes, clear grades | Episodic pipeline, arcade lives |
| The Descent / Iron Lung | Tight spaces, grief, a machine in the wrong place | Direct visual copying |

---

## 6. Originality guardrails

1. No Pressure names, logos, characters, facility names, monster names, room names, or assets.
2. No traced or copied art. Concept images are generated for this project or original commissions.
3. No Roblox free models. Every mesh, texture, and sound has a licence file.
4. No real company logos or real people's likenesses.
5. "Inspired by" is not a licence. The design must stand on its own mechanics: tether, white/red lamp, flood, hub.
6. Keep a public devlog that shows the original work. This is good marketing and good provenance.

---

## 7. Open research questions

| Question | Why it matters | How to answer |
|---|---|---|
| Does white/red lamp switching feel tactical or annoying? | Core loop | M1 playtest, 5 users |
| Is the tether hum trade-off readable? | Signature system | M2 test, 20 users |
| Does the 3D hub work on mobile? | Roblox reach | M1 device test |
| Is the Lank readable at 30m in fog? | Brand | M2 screenshot test |
| Does the Choir work without voice chat? | Safety and reach | M2 text-only test |
| Does session locking break small servers? | Launch stability | M4 load test |
| Is the Roblox audience willing to pay for cosmetics only? | Revenue | M5 soft launch |
| Does the Unity slice have a PC audience? | Platform strategy | M7 demo |

---

## 8. Source quality note

- Official Roblox and Unity documentation is treated as authoritative.
- Pressure's community wiki is treated as a good but changing source. Numbers are cross-checked where possible.
- Reviews and analyses are used for design lessons, not for facts about code.
- Some player counts are third-party snapshots. Treat them as directional, not exact.
- All sources were accessed on 11 December 2026.

---

## 9. Reading list for the team

1. Pressure wiki: Main Expedition, Monsters, Submarine Bay.
2. Lethal Company dev logs by Zeekerss.
3. Phasmophobia GDC 2025 talk.
4. Content Warning press kit and RPS interview.
5. Rojo docs: fully managed project.
6. Roblox DataStore best practices and client-server boundary.
7. Unity 6.3 LTS manual: render pipelines, input, packages.
8. *The Descent* (2005) and *Iron Lung* (2022) for tone.
9. *House of Leaves* for spatial dread and unreliable documents.
10. North Atlantic fishing town oral histories for texture and work-worn detail.
