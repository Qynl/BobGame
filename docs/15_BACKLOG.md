# HOLLOWDEEP — Production Backlog

| Field | Value |
|---|---|
| Version | 1.0 |
| Purpose | Ready-to-start tasks for M1–M2 |
| Sizes | S = 1–2 days, M = 3–5 days, L = 1–2 weeks |
| Priority | P0 = must ship, P1 = should ship, P2 = later |
| Status | Not started. No code exists yet. |

---

## 1. Epics

| ID | Epic | Goal | Priority |
|---|---|---|---|
| E0 | Package and art lock | Finish the plan and visual bible | P0 (done) |
| E1 | Sump House hub | A 3D hub that works on mobile | P0 |
| E2 | Floodworks level | 10 rooms, readable, performant | P0 |
| E3 | Player and lamp | Movement, tether, light, noise | P0 |
| E4 | The Lank | Model, AI, animation, audio | P0 |
| E5 | Supporting entities | Drowned, Bellkeeper, Bloom, Fry, Choir | P1 |
| E6 | Objectives and extraction | The reason to go down and come up | P0 |
| E7 | Data and economy | Save Dross, Research, cosmetics | P0 |
| E8 | UI and onboarding | Teach without a manual | P0 |
| E9 | Audio | Make the dark readable | P0 |
| E10 | Art production | Models, materials, props, VFX | P0 |
| E11 | Platforms | Roblox build, Unity slice, store | P1 |
| E12 | Live ops | Season 1 content | P2 |
| E13 | QA and launch | Stable, fair, safe | P0 |

---

## 2. M1 tasks (weeks 3–8)

### E1 — Sump House hub

| ID | Task | Size | Priority | Acceptance |
|---|---|---|---|---|
| HUB-01 | Blockout the hub to the floor plan | M | P0 | Player can walk every station in 15s |
| HUB-02 | Build the dive board with 3 contracts | M | P0 | Interact cycles 3 cards; state is visible |
| HUB-03 | Build Marn's cage and a 1-item shop | M | P0 | Purchase works; no double charge |
| HUB-04 | Build the cage lift and countdown | M | P0 | 1–4 players can start; countdown cancels |
| HUB-05 | Build lockers and a loadout panel | M | P1 | Player can change suit colour |
| HUB-06 | Build the codex wall | S | P1 | A note opens and closes in-world |
| HUB-07 | Add hub ambience and radio | S | P1 | Hub sounds like a place |
| HUB-08 | Test hub on a low-end phone | S | P0 | 60 fps, readable in 5s |

### E2 — Floodworks level

| ID | Task | Size | Priority | Acceptance |
|---|---|---|---|---|
| LVL-01 | Greybox 10 rooms to metric | L | P0 | All rooms reachable; no overlaps |
| LVL-02 | Add doors, corridors, locked shortcuts | M | P0 | Main path and 2 branches work |
| LVL-03 | Add water plane and depth zones | M | P0 | Ankle/waist states affect speed and noise |
| LVL-04 | Add hiding spots | M | P0 | 2 per combat room |
| LVL-05 | Add tether recharge points | S | P0 | 2 per run; visual is clear |
| LVL-06 | Add oil, flares, tags | S | P0 | All interactable; no duplicates |
| LVL-07 | Build waypoint graph | M | P0 | Lank can reach every room |
| LVL-08 | Add landmark (two dead pumps over a black well) | S | P1 | Visible from 2 rooms |
| LVL-09 | Run a pathfinding and fairness audit | S | P0 | No spawn within 25m; one escape per hunt |

### E3 — Player and lamp

| ID | Task | Size | Priority | Acceptance |
|---|---|---|---|---|
| PLY-01 | First-person controller | M | P0 | Walk, sprint, crouch, no jump |
| PLY-02 | Stamina and breath | S | P0 | Sprint 6s; breath 8s; gasp 15m |
| PLY-03 | Footstep noise by surface/depth | M | P0 | Radii match the design |
| PLY-04 | Lamp white/red/off | M | P0 | Oil drain and light radius match |
| PLY-05 | Lamp flicker near Lank | S | P0 | Starts at 14m |
| PLY-06 | Tether clip/recharge/hum | M | P0 | 30m recharge, 45s clue |
| PLY-07 | Tug ping | S | P1 | Teammates see a pulse |
| PLY-08 | Flare escape | M | P0 | 6s grab escape; 8s retreat |
| PLY-09 | Hide and hold breath | M | P0 | Camera inside; Lank can check |
| PLY-10 | Grab, death and rescue | M | P0 | Clear cause; six-second rescue window |

### E4 — The Lank

| ID | Task | Size | Priority | Acceptance |
|---|---|---|---|---|
| LNK-01 | Model the Lank from the guide | L | P0 | Matches silhouette; no skull/nose |
| LNK-02 | Rig and 6 animations | L | P0 | Idle, walk, listen, hunt, grab, retreat |
| LNK-03 | State machine | L | P0 | All states transition correctly |
| LNK-04 | Hearing model | M | P0 | Noise events drive investigation |
| LNK-05 | Light model | M | P0 | White 28m, red 6m, LOS |
| LNK-06 | Tether clue | S | P0 | Every 45s while clipped |
| LNK-07 | Fairness Director | M | P0 | Grace, cooldown, no view spawn |
| LNK-08 | Grab and kill | M | P0 | 0.8s wind-up, 6s struggle |
| LNK-09 | Signature audio | M | P0 | Blindfold test passes |
| LNK-10 | 30m silhouette test | S | P0 | 8/10 testers read the shape |

### E5 — Support entities

| ID | Task | Size | Priority | Acceptance |
|---|---|---|---|---|
| ENT-01 | Drowned full-body model sheet | M | P1 | Front, side, back; 1.8m scale; water behaviour |
| ENT-02 | Bellkeeper full-body model sheet | M | P1 | Front, side, back; 3m scale; visible clapper |
| ENT-03 | Bloom full-body model sheet | M | P1 | Front, side, scale; spore pod; no gore |
| ENT-04 | Choir and Silt Fry model sheets | M | P2 | For 1.0; tubes and swarm |

### E6 — Objectives and extraction

| ID | Task | Size | Priority | Acceptance |
|---|---|---|---|---|
| OBJ-01 | Breaker interaction | S | P0 | 1.2s hold, 25m noise, light |
| OBJ-02 | Valve interaction | S | P0 | 2.5s hold, flood −12 |
| OBJ-03 | Tag carry | M | P0 | Speed penalty; lift counter |
| OBJ-04 | Survey camera | M | P1 | Flash is white light; 4 anomalies |
| OBJ-05 | Lift lock and call | M | P0 | Objectives gate the exit |
| OBJ-06 | 30s final hold | M | P0 | Scripted Lank approach |
| OBJ-07 | Results and payout | S | P0 | Dross granted once |
| OBJ-08 | Return to hub | S | P0 | Run destroys; hub restores |

### E7 — Data

| ID | Task | Size | Priority | Acceptance |
|---|---|---|---|---|
| DAT-01 | Player data schema | S | P0 | Versioned; defaults |
| DAT-02 | Load with retries | M | P0 | 3 tries; jitter; fallback |
| DAT-03 | Save on leave/120s/shutdown | M | P0 | No loss in test |
| DAT-04 | Purchase transaction | M | P0 | Server validates; idempotent |
| DAT-05 | Session lock | M | P1 | Two servers cannot both write |
| DAT-06 | Data restore drill | S | P1 | Restore within 1 hour |

### E8 — UI and onboarding

| ID | Task | Size | Priority | Acceptance |
|---|---|---|---|---|
| UI-01 | HUD: oil, breath, objective, flood | M | P0 | Readable at 720p |
| UI-02 | Interaction prompts and hold ring | S | P0 | Correct prompt per object |
| UI-03 | Grabbed and rescue UI | S | P0 | Clear 6s timer and action |
| UI-04 | Death card with cause | S | P0 | Cause text matches event |
| UI-05 | Results card | S | P0 | Dross, objectives, time |
| UI-06 | Controls card at spawn | S | P0 | Fades after 8s |
| UI-07 | Subtitles for sound cues | M | P1 | 100% of key cues |
| UI-08 | Mobile buttons | M | P0 | Lamp, red, flare, tether |
| UI-09 | First-run tutorial contract | M | P0 | 70% finish |

### E9 — Audio

| ID | Task | Size | Priority | Acceptance |
|---|---|---|---|---|
| AUD-01 | Lank body/breath/listen/hunt/grab | L | P0 | Blindfold test |
| AUD-02 | Player footsteps/breath/gasp | M | P0 | Surface variants |
| AUD-03 | Room tones and drips | M | P0 | No silent room |
| AUD-04 | Valve, breaker, lift, flare | M | P0 | Clear over ambience |
| AUD-05 | Hub radio | S | P1 | Diegetic; can turn off |
| AUD-06 | Subtitles pass | S | P1 | Matches audio |

### E13 — QA

| ID | Task | Size | Priority | Acceptance |
|---|---|---|---|---|
| QA-01 | Smoke test script | S | P0 | 10-minute pass |
| QA-02 | Functional matrix | M | P0 | All P0 rows pass |
| QA-03 | 5 external testers | M | P0 | Notes and survey |
| QA-04 | Performance profile | S | P0 | Baseline phone 60 fps |
| QA-05 | Security review | M | P1 | No currency exploit |
| QA-06 | Data loss drill | S | P1 | No loss |

---

## 3. M2 tasks (weeks 9–16)

- Art pass on Floodworks and Sump House.
- Lank final model, textures, 10 animations.
- Audio pass: all P0 sounds, reverb zones, mix.
- 3 contracts, optional objectives, secret room.
- Codex with 12 Field Notes.
- Hub polish: Marn lines, chalk wall, map table.
- Trailer shot list, 10 screenshots, 3 thumbnails.
- 20-tester playtest and fairness pass.
- 60 fps pass on baseline phone.
- Accessibility pass: subtitles, flicker, colour-blind, shake.

---

## 4. M3 tasks (weeks 17–26)

- Bunkline and Resin Gallery strata.
- Drowned, Bellkeeper, Bloom, Silt Fry.
- Progression: Dross, Research, 20 cosmetics, 3 gear sidegrades.
- Co-op 1–4, grab/rescue, tether ping.
- Daily contract and modifiers.
- Data persistence and shop.
- 50-tester closed alpha.

---

## 5. Not now

- Unity online multiplayer.
- A second roaming monster.
- The Choir with live voice recognition.
- UGC or a level editor.
- Battle pass.
- Console port.
- Localisation.
- Cross-platform save.
- Player housing.

Keep this list visible. It protects the milestone.

---

## 6. Definition of ready

A task is ready when:

- The outcome is testable.
- The owner is named.
- The files or systems it touches are known.
- The acceptance line is written.
- The dependency is done.
- The size is S/M/L.

## 7. Definition of done

A task is done when:

- It meets the acceptance line.
- It is tested on the target device.
- It has no new P0/P1 bug.
- It is documented in the build notes.
- It is reviewed by one other person.
- It is committed with a clear message.

---

## 8. Labels for GitHub Projects

`type:feature`, `type:bug`, `type:art`, `type:audio`, `type:design`, `type:qa`, `area:hub`, `area:level`, `area:lank`, `area:data`, `area:ui`, `priority:p0`, `priority:p1`, `priority:p2`, `size:S`, `size:M`, `size:L`, `status:ready`, `status:blocked`.

---

## 9. First sprint (2 weeks)

**Goal:** a 10-minute greybox run with one objective.

| Owner | Tasks |
|---|---|
| Designer | HUB-01, LVL-01, OBJ-01, UI-06 |
| Roblox engineer | HUB-02, HUB-04, DAT-01, PLY-01 |
| Unity engineer | LVL-01, PLY-01, PLY-04 |
| Artist | LNK-01 blockout, room kit blockout |
| Audio | AUD-01 first pass |

**Sprint exit:** one player can spawn, walk to the board, start a run, flip one breaker, and return.
