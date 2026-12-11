# HOLLOWDEEP — QA and Playtest Plan

| Field | Value |
|---|---|
| Version | 1.0 |
| Scope | Roblox launch, Unity vertical slice |
| Goal | Find unfair deaths, boring rooms, and broken saves before players do |
| Owner | QA / community lead |

---

## 1. Quality goals

1. **Every death is explainable.** A player can name the cause in one sentence.
2. **Every run is completable.** No seed, entity combo, or physics bug can trap a player.
3. **Every save is safe.** No lost Dross or cosmetics on a normal leave or shutdown.
4. **Every device runs.** 60 fps on the target phone and mid-range PC.
5. **Every report is handled.** Moderation and support have a rota before launch.

---

## 2. Test levels

| Level | What | When | Owner |
|---|---|---|---|
| **Smoke** | Boot, lobby, start run, finish run | Every build | Engineer |
| **Functional** | Each system and interaction | Every feature | Engineer + QA |
| **Regression** | Top 30 critical paths | Every patch | QA |
| **Performance** | FPS, memory, parts, ping | Weekly in beta | Engineer |
| **Network** | 1/2/4 players, leave, join, shutdown | Weekly in alpha | Roblox engineer |
| **Security** | Remote spam, invalid args, currency | Before beta | Roblox engineer |
| **Moderation** | Gore, voice, reports, age gate | Before launch | Community |
| **Accessibility** | Subtitles, flicker, colour, remap | Before beta | QA |
| **Playtest** | Real players, observed | Every milestone | Designer |

---

## 3. Functional test matrix

### 3.1 Hub

| Test | Steps | Expected |
|---|---|---|
| Spawn | Join server | Player spawns on the Sump House deck, no menu |
| Board | Walk to dive board, interact | Contract cycles; card light changes; text updates |
| Shop | Interact with flare shelf with enough Dross | Dross decreases; flare added; no double charge |
| Shop fail | Interact with too little Dross | Clear message; no charge |
| Lockers | Interact with locker | Loadout/cosmetic panel opens in-world |
| Codex | Interact with notes | Field Note page opens; can close |
| Lift | Stand in lift, interact | 5-second countdown; all players in lift join |
| Lift cancel | Leave lift during countdown | Countdown cancels; no run starts |
| Hub safety | Wait 10 minutes | No Lank, no damage, no flood |

### 3.2 Run

| Test | Steps | Expected |
|---|---|---|
| Build | Start run | 10 rooms, one entry, one exit, all objectives reachable |
| Seed | Run same seed twice | Same layout, same objective rooms |
| Tether | Walk 55m from anchor | Cable taut; no recharge beyond 30m |
| Tether cut | Get grabbed at the cable | Cable cuts; repair prompt appears |
| Lamp white | Toggle white | Oil drains; Lank attraction radius 28m |
| Lamp red | Toggle red | Oil drains slower; Lank radius 6m |
| Lamp off | Toggle off | No drain; no light attraction |
| Oil can | Interact with oil can | +45 oil; can disappears |
| Breath | Hold breath 8s | Silence; then gasp 15m |
| Sprint | Sprint 6s | Stamina empty; speed drops; 22m noise |
| Crouch | Crouch and walk | 2m noise; slower |
| Wading | Enter waist water | 25% slower; 50% louder |
| Hide | Enter locker | Camera inside; movement locked |
| Hide fail | Enter locker while Lank is watching | Lank checks locker; grab unless flare |
| Objective: power | Flip 3 breakers | Section lights on; counter 1/3 |
| Objective: pump | Turn 3 valves | Flood −12 each; water level drops |
| Objective: salvage | Carry 3 tags to lift | Counter 3/3; speed penalty while carrying |
| Objective: survey | Photograph 4 anomalies | Flash light event; counter 4/4 |
| Locked lift | Interact before objectives | "Lift locked — N remain" |
| Extraction | Interact with all objectives | 6s call; 30s hold; Lank approach; results |
| Flood fail | Wait at 100 | Run fails; results; no lost gear |
| Death | Get grabbed without flare | Death card; cause; Field Note unlock |
| Flare | Use flare during grab | Escape; Lank retreats 8s |
| Rescue | Teammate hits the Lank with a flare during the grab | Player freed; Lank retreats 8s |
| Grab timer | No rescue after 6s | Death card; no bleed-out |
| Return | Press E on results | Player returns to Sump House; Dross added |

### 3.3 Entities

| Test | Expected |
|---|---|
| Drowned first spawn | Pale hand visible before grab |
| Drowned drag | Player can reach dry land or use wrench |
| Drowned catwalk | Cannot grab on catwalk |
| Bellkeeper ring | 2s inhale, then bell; Lank stimulus; audio muffled |
| Bellkeeper cut | 2.5s hold; bell silent; 15m noise |
| Choir whisper | Repeats approved lines only; no private data |
| Choir trigger | Interact or voice within 3m; scream; Lank comes |
| Choir cut | 4s hold; wall silent; 20m noise |
| Fry white light | Swarm blinds and slows |
| Fry red light | No attraction |
| Bloom white light | Bursts; spores; 20m noise |
| Bloom red harvest | 3s hold; resin sample; no burst |

### 3.4 Data and security

| Test | Expected |
|---|---|
| First join | Default data loads; no error |
| Leave and rejoin | Dross, Research, cosmetics persist |
| Server shutdown | Data saved in `BindToClose` |
| DataStore off | Session data works; warning; no crash |
| Remote spam | Rate-limited; no state change |
| Fake objective | Rejected: distance/type/state |
| Fake purchase | Rejected: funds/item/range |
| Negative Dross | Impossible; server clamps |
| NaN argument | Rejected |
| Cross-player rescue | Only valid target, range, grabbed state, 6s window |

### 3.5 Accessibility

| Test | Expected |
|---|---|
| Subtitles on | All key sounds and voices have text |
| Flicker reduction | No strobing above 3 Hz |
| Colour-blind mode | Red/green cues have icons and patterns |
| Camera shake off | Grab/lift shake reduced |
| Remap (PC) | All keys remappable |
| Mono audio | No phase cancel |
| No audio | Game is completable with subtitles and icons |

---

## 4. Performance targets

| Metric | Roblox | Unity |
|---|---|---|
| Frame rate | 60 fps mid phone, 30 fps low | 60 fps GTX 1060 |
| Parts per run | < 12,000 | < 150k tris |
| Lights visible | < 8 point lights | < 12 real-time lights |
| Draw calls | N/A | < 300 |
| Server frame | < 4 ms | N/A |
| Network | < 40 KB/s per player | N/A |
| Load to lobby | < 10 s | < 5 s |
| Load to run | < 5 s (lift hides it) | < 3 s |
| Memory | < 1.5 GB phone | < 4 GB PC |
| Crash-free | 99.5% beta, 99.7% launch | 99.5% demo |

**Device matrix:**

- iPhone 11 / 12 (baseline iOS)
- Pixel 6a (baseline Android)
- Low-end Android: 4 GB RAM, 2022 chip
- iPad 9th gen
- PC: GTX 1060, 16 GB RAM
- PC: integrated graphics (30 fps low)
- Steam Deck (PC version)

---

## 5. Playtest plan

### 5.1 Session format (45 minutes)

| Time | Activity |
|---|---|
| 0–5 | Welcome, consent, no spoilers |
| 5–10 | Controls and hub exploration, no help |
| 10–25 | First run, think-aloud |
| 25–30 | Break, short interview |
| 30–42 | Second run, attempt to extract |
| 42–45 | Survey and close |

**Rules:**
- Do not explain the Lank. Let the game teach.
- Note the first confusion, not every confusion.
- Record deaths and the player's explanation.
- Ask "What did you think would happen?" after a death.
- Do not defend the design during the session.

### 5.2 Survey (1–5)

1. I understood what the Lank was doing.
2. My deaths felt fair.
3. The lamp/tether choices were interesting.
4. The hub was a place I wanted to stay in.
5. The run was the right length.
6. I want to play another run.
7. The game looks high quality.
8. The audio helped me.
9. I would recommend this to a friend.
10. What was the best moment? (open)
11. What was the worst moment? (open)
12. What confused you? (open)

**Target:** 4.0+ on fairness and "another run"; 3.8+ on looks.

### 5.3 Observation sheet

```text
Player:
Date:
Build:
Run 1: survived / died at ____ / cause ____ / time ____
Run 2: survived / died at ____ / cause ____ / time ____
First confusion:
First laugh:
First scare:
Lamp mode usage:
Tether clipped %:
Hiding spots used:
Did they read the Field Note? Y/N
Quote:
```

---

## 6. Telemetry

### 6.1 Events

| Event | Properties | Why |
|---|---|---|
| `session_start` | platform, device, version | Reach |
| `hub_enter` | player_id, time | Hub use |
| `contract_select` | contract, modifier | Content preference |
| `run_start` | seed, contract, party_size | Funnel |
| `objective_complete` | type, room, time | Pacing |
| `noise_event` | type, radius, room | Balance |
| `lamp_mode` | mode, oil, time | Core loop |
| `tether_state` | clipped, distance | Core loop |
| `hide_enter` | spot, room, heard | Balance |
| `lank_state` | state, distance, room | AI health |
| `grab` | cause, room, time, saved | Fairness |
| `death` | cause, room, time, party | Fairness |
| `rescue` | time, distance | Co-op |
| `run_end` | survived, time, objectives, dross | Funnel |
| `purchase` | item, price, currency | Monetisation |
| `report` | reason, target | Moderation |
| `error` | code, context | Stability |

### 6.2 Funnels

1. Join → enter hub → select contract → start run → finish run.
2. First run → second run → third run.
3. Death → read Field Note → next run.
4. Hub visit → shop open → purchase.
5. Report → action → outcome.

### 6.3 Guardrails

- No personal data beyond platform display name.
- No voice recording.
- No chat logs unless a report is filed.
- Data retention: 90 days for raw events, aggregated after.
- Publish a simple privacy note in the hub.

---

## 7. Bug severity

| Severity | Definition | Response |
|---|---|---|
| **P0** | Crash, data loss, exploit, server down, impossible run | Stop the build; fix now |
| **P1** | Progression blocked, unfair death loop, broken objective | Fix before next patch |
| **P2** | Visual/audio bug, minor UI, balance issue | Next scheduled patch |
| **P3** | Cosmetic, typo, nice-to-have | Backlog |

**Triage rules:**
- Every P0 gets a reproduction seed and a video.
- Every death bug gets the Director log (distance, state, noise).
- No patch ships with an open P0 or two open P1s.

---

## 8. Moderation test

- Report flow works from the pause menu.
- Mute/block works across sessions.
- Voice chat is off for under-13 accounts and can be disabled.
- No gore, blood, or dismemberment in any entity.
- The Choir never repeats private data.
- Player display names are filtered for slurs by Roblox.
- A moderator can join a run invisibly and review.
- A ban/kick does not break the run for others.

---

## 9. Data loss test

1. Play for 10 minutes, earn Dross.
2. Force-close the client.
3. Rejoin. Dross should be at the last save (within 120s).
4. Stop the server. Rejoin. Data should be intact.
5. Disable API access. Data should fall back to session only and warn.
6. Run two servers with the same user (session lock test). Only one should write.

Add session locking before launch. Without it, a fast rejoin can overwrite progress.

---

## 10. Launch readiness sign-off

- [ ] All P0/P1 closed.
- [ ] 100 testers, 3 runs each.
- [ ] 60 fps on baseline phone.
- [ ] Data loss test passed.
- [ ] Security review passed.
- [ ] Moderation rota staffed.
- [ ] Store assets approved.
- [ ] Privacy note published.
- [ ] Rollback plan tested.
- [ ] On-call schedule for 7 days.
- [ ] Community channels open.
- [ ] First patch scheduled.

**Sign-off:** creative director, lead engineer, QA lead, community lead.
