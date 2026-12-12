# HOLLOWDEEP — Roadmap and Milestones

| Field | Value |
|---|---|
| Version | 1.0 |
| Start | When the art lock and this package are approved |
| Plan length | 12–18 months to Roblox 1.0 |
| Team | 3–5 people, plus contractors |
| Working style | Vertical slice first. One engine at a time. No feature before its test. |

---

## 1. Production principles

1. **Plan, then build.** This package is the gate. Do not start code until the monster, hub, and core loop are approved.
2. **Roblox first.** It pays for the project, gives feedback fast, and proves the loop.
3. **Unity second.** The PC version is a quality play and a portfolio. It follows the Roblox learnings.
4. **One mechanic per milestone.** Do not add entities, strata, and multiplayer in the same sprint.
5. **No feature without a test.** Every milestone has an exit test with real players.
6. **Cut content, not quality.** If time runs out, cut a stratum, not the monster.
7. **Protect the 12–18 minute run.** Short runs are the product.

---

## 2. Team

| Role | Count | Responsibility |
|---|---|---|
| Creative director / designer | 1 | Vision, loop, balance, writing, art direction |
| Roblox engineer | 1 | Lobby, server, round, data, security |
| Unity engineer | 1 | Single-player slice, tools, performance |
| 3D / environment artist | 1 | Monster, rooms, props, materials |
| Audio designer / composer | 0.5 contract | Monster voice, ambience, hub radio |
| QA / community | 0.5 | Playtests, bug triage, moderation |
| Producer | 0.25 | Schedule, vendors, store, legal |

A founder-led 3-person team can ship the Roblox version if the content is cut to 3 strata at launch. Do not plan 6 strata with 3 people.

---

## 3. Milestone map

```text
M0 Plan ── M1 Greybox ── M2 Vertical Slice ── M3 Alpha
                                                  │
                                          M4 Beta ┴─ M5 Roblox Launch
                                                          │
                                                  M6 Live Ops ── M7 PC Demo ── M8 1.0
```

| # | Milestone | Weeks | Goal | Exit test |
|---|---|---|---|---|
| **M0** | Pre-production | 0–2 | Lock design, art, scope | This package approved; monster locked; budget signed |
| **M1** | Greybox prototype | 3–8 | Prove the loop | 10-minute run, 5 testers, no blocking bugs |
| **M2** | Vertical slice | 9–16 | Prove the quality | 15-minute Floodworks run, 20 testers, 60 fps |
| **M3** | Alpha content | 17–26 | Prove the volume | 3 strata, 4 entities, 30-minute session |
| **M4** | Beta | 27–36 | Prove the live game | 5 strata, co-op, data, mobile, 100 testers |
| **M5** | Roblox launch | 37–42 | Ship and learn | Soft launch, stable servers, fair monetisation |
| **M6** | Live ops season 1 | 43–52 | Retain | New contract, cosmetic drop, seasonal event |
| **M7** | PC demo | 45–56 | Test premium | Steam page, demo, Next Fest |
| **M8** | 1.0 | 57–72 | Finish | 6 strata, endings, console if metrics support |

Weeks are relative. Add 20% for illness, platform review, and scope creep.

---

## 4. Milestones in detail

### M0 — Pre-production (weeks 0–2)

**Goal:** make the project cheap to change before it is expensive to change.

**Deliverables:**
- Game design document, monster bible, world, level design.
- 30+ concept images: monster, entities, hub, rooms, props, key art.
- Technical plans for Unity and Roblox.
- Research, risk register, backlog, QA plan, monetisation plan.
- Art lock: silhouette, palette, hub layout.
- Scope lock: 3 strata at Roblox launch; 6 by 1.0.

**Exit criteria:**
- Owner approves the Lank design and the 3D hub.
- Two engineers review the tech plans and agree on risks.
- Budget and team are confirmed.
- No code has started.

**Kill criteria:** If the monster cannot be made readable at 30m in a greybox, stop and redesign before production.

---

### M1 — Greybox prototype (weeks 3–8)

**Goal:** prove that the loop is fun without art.

**Deliverables:**
- Unity solo: Sump House blockout, one 10-room run, lamp, tether, noise, 3 objectives, Lank AI, extraction.
- Roblox: 3D lobby blockout, lift, one run, server-authoritative objectives, Lank AI.
- A 10-minute playable build on both.
- First telemetry: run time, deaths, objective completion.

**Exit criteria:**
- 5 external testers finish a run.
- At least 3 of 5 say "I want another run".
- At least 3 of 5 can explain the Lank's rules after one death.
- 60 fps on the target low-end Roblox device.
- No blocking bugs.

**Kill criteria:** If testers cannot explain why they died, the rules are not readable. Fix before art.

---

### M2 — Vertical slice (weeks 9–16)

**Goal:** prove the look and sound.

**Deliverables:**
- Floodworks art pass: materials, lights, props, water, fog.
- The Lank model, 6 animations, signature audio.
- Sump House art pass: board, Marn, lockers, lift.
- Final HUD and subtitles.
- Unity slice and Roblox slice both playable.
- First trailer shot list and 10 screenshots.

**Exit criteria:**
- 20 testers; 70% say the game looks like a real game, not a prototype, in a blind comparison.
- 60 fps on mid-range PC and phone.
- The Lank reads at 30m in a screenshot test.
- The hub reads as a place, not a menu, in a 5-second test.
- No unlicensed assets.

**Kill criteria:** If the Lank looks like a generic skull or a man in a suit, stop and fix the model. The silhouette is the brand.

---

### M3 — Alpha content (weeks 17–26)

**Goal:** prove the game has enough variety.

**Deliverables:**
- 3 strata: Floodworks, Bunkline, Resin Gallery.
- 4 contract types: Power, Pump, Salvage, Survey.
- 4 entities: Lank, Drowned, Bellkeeper, Bloom.
- Progression: Dross, Research, 3 gear sidegrades, 20 cosmetics.
- Roblox co-op 1–4, grab/rescue, data saving.
- 20 Field Notes.

**Exit criteria:**
- 30-minute session without repetition complaints.
- 50 testers; D1 return rate 20%+ in a closed test.
- Co-op rescue used in 60% of 4-player runs.
- No entity combo produces an unavoidable death.
- Data survives server shutdown.

---

### M4 — Beta (weeks 27–36)

**Goal:** prove the live game is stable and fair.

**Deliverables:**
- 5 strata, 6 entities, 6 contracts.
- Full Roblox progression, shop, cosmetics, daily contract.
- Mobile controls and performance pass.
- Accessibility: subtitles, flicker reduction, colour-blind modes, remapping on PC.
- Moderation tools: report, mute, kick, ban, voice chat gating.
- Analytics dashboard.
- 100 external testers.

**Exit criteria:**
- Crash-free sessions 99.5%.
- 35–50% completion in the first 3 runs.
- Fewer than 2 reports per 1,000 players.
- 60 fps on a 3-year-old mid-range phone.
- No P0 bugs open for 7 days.

---

### M5 — Roblox launch (weeks 37–42)

**Goal:** ship to a real audience and learn.

**Deliverables:**
- Store page, icon, thumbnails, trailer.
- Onboarding: first contract, 3 Field Notes, controls.
- Soft launch to 500–1,000 CCU target.
- Creator codes and a small content-creator kit.
- Live ops calendar for 8 weeks.
- Support and moderation rota.

**Exit criteria:**
- 90%+ like ratio in the first 7 days.
- D1 25%, D7 10% (or a clear plan to fix).
- No server-breaking update.
- Average session 25+ minutes.
- A pipeline for a patch every 2 weeks.

---

### M6 — Live ops season 1 (weeks 43–52)

**Goal:** learn to run a live game.

**Deliverables:**
- One new contract and one new room type.
- One cosmetic collection.
- A seasonal event: "The Black Tide".
- Balance patch based on telemetry.
- Community challenge and creator support.
- First content poll.

**Exit criteria:**
- 30-day retention 6%+.
- Event participation 40%+.
- No monetisation backlash.
- A repeatable patch cadence.

---

### M7 — PC demo (weeks 45–56)

**Goal:** test the premium version.

**Deliverables:**
- Unity vertical slice polished to 20 minutes.
- Steam page, trailer, demo build.
- Steam Next Fest participation.
- Wishlist target: 5,000–10,000.
- A clear answer: is there a PC audience?

**Exit criteria:**
- 1,000 demo players.
- 30% wishlist conversion from demo.
- 70% positive demo feedback.
- A decision to continue or stop the PC version.

---

### M8 — 1.0 (weeks 57–72)

**Goal:** finish the promised game.

**Deliverables:**
- 6 strata, 6 entities, 3 endings.
- Full progression and cosmetics.
- Localisation for 3 languages (if metrics support).
- Console port evaluation.
- Launch trailer and press kit.

**Exit criteria:**
- 1.0 feature complete for 4 weeks.
- 99.7% crash-free.
- 90%+ like ratio.
- A live-ops plan for 12 months.

---

## 5. Critical path

```text
Monster art lock -> Lank model + animation -> Lank readability test
      -> Vertical slice -> Roblox co-op -> Beta -> Launch
```

The longest pole is **the Lank**. It must be modelled, animated, and sounded before the vertical slice can be judged. Do not wait until beta.

The second longest pole is **Roblox co-op and data**. Start the network model in M1, not M3.

---

## 6. Budget estimate

Low and high estimates in USD, for the Roblox 1.0. Assumes a founder does design and direction.

| Item | Low | High | Notes |
|---|---|---|---|
| Art (monster, rooms, props) | 15,000 | 30,000 | 6–10 months contract |
| Animation | 3,000 | 8,000 | Lank, entities, first-person |
| Audio | 4,000 | 8,000 | Ambience, monster, radio |
| QA | 2,000 | 5,000 | 100 testers, tools |
| Marketing | 3,000 | 10,000 | Trailer, creators, ads |
| Tools and licences | 500 | 1,500 | Fonts, SFX, storage |
| Contingency | 4,000 | 9,000 | 15% |
| **Total** | **31,500** | **71,500** | Roblox 1.0 only |

PC version adds 15,000–35,000 for art, porting, and store.

If the budget is zero: cut to 3 strata, use one environment kit, and ship one monster with 3 support entities (4 total). The loop still works.

---

## 7. Weekly cadence

| Day | Ritual |
|---|---|
| Monday | Plan: one goal per person, risks |
| Wednesday | Playtest: 30 minutes, notes |
| Friday | Build: internal build, bug triage, next week |
| Bi-weekly | Public devlog or teaser |
| Monthly | Milestone review, cut list |

**No crunch.** A horror game made by exhausted people looks exhausted.

---

## 8. What not to build yet

- Unity online multiplayer.
- A second roaming monster.
- An open-world hub.
- UGC items or a level editor.
- Voice recognition for the Choir.
- A battle pass.
- Console ports.
- Localisation before the English script is locked.

These are good ideas for later. They are not M1.

---

## 9. Milestone acceptance template

Use this for every milestone:

```text
Milestone:
Date:
Owner:
Deliverables (done / not done):
Exit test result:
Top 3 bugs:
Top 3 player quotes:
What we cut:
What we learned:
Go / no-go:
```

Store the filled template in `docs/milestones/` when the project starts.
