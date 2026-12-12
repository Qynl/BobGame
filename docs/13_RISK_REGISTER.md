# HOLLOWDEEP — Risk Register

| Field | Value |
|---|---|
| Version | 1.0 |
| Review cadence | Monthly, and at every milestone |
| Owner | Producer |
| Scoring | Likelihood × impact, 1–5 each; score 1–25 |

---

## 1. Top risks

| ID | Risk | Likelihood | Impact | Score | Mitigation | Trigger | Owner |
|---|---|---|---|---|---|---|---|
| R1 | Scope creep: 6 strata, 10 entities, multiplayer in two engines | 5 | 5 | 25 | 3 strata at launch, 4 entities, one engine at a time | New feature added without cutting one | Creative director |
| R2 | "Pressure clone" perception | 4 | 4 | 16 | Tether, white/red lamp, flood, original world, public devlog | Comments call it a clone | Creative director |
| R3 | Roblox moderation flags body horror or the Choir | 3 | 5 | 15 | No gore, no teeth, no child danger, pre-review | Asset warning or takedown | Community lead |
| R4 | Mobile performance below 60 fps | 4 | 4 | 16 | Part budget, 8 lights, streaming, low-end test device | FPS < 45 on baseline | Roblox engineer |
| R5 | Data loss or duplication | 3 | 5 | 15 | UpdateAsync, retries, session lock, BindToClose, tests | Any lost Dross report | Roblox engineer |
| R6 | Remote exploit: fake objectives, currency, kills | 3 | 5 | 15 | Server authority, validation, rate limits, audit | Exploit video or telemetry spike | Roblox engineer |
| R7 | Unity Built-in pipeline deprecation | 4 | 3 | 12 | Unity 6.3 LTS, URP migration gate at M2 | Art pass needs URP | Unity engineer |
| R8 | AI concept art inconsistency or licensing confusion | 4 | 3 | 12 | Art lock, ink studies, human review, provenance file | Asset looks off-model | Art director |
| R9 | Audio licensing or missing sound assets | 3 | 3 | 9 | CC0/original only, licence file per asset | No licence found | Audio lead |
| R10 | Founder burnout | 4 | 4 | 16 | Scope cuts, weekly cadence, no crunch, contractor help | Two missed weeks | Producer |
| R11 | Launch spike then drop (Pressure pattern) | 4 | 3 | 12 | Live ops, D7 focus, creator program, not just ads | CCU drops 50% in 2 weeks | Creative director |
| R12 | Voice chat safety and age gating | 3 | 4 | 12 | Off by default, age check, report flow, text pings | Report or policy change | Community lead |
| R13 | Lank reads as a generic skull or "Slender Man" | 3 | 5 | 15 | Hard visual lock, 30m silhouette test, no glowing eyes | Screenshot test fails | Art director |
| R14 | Entity combos create unfair deaths | 4 | 3 | 12 | Combination rules, Director logs, playtest | "That was unfair" > 20% | Designer |
| R15 | One run per server limits growth | 3 | 3 | 9 | Multiple run slots or reserved servers by M4 | Queues > 2 min | Roblox engineer |

---

## 2. Detailed plans

### R1 — Scope creep

**Why it happens:** the game is fun to imagine, and every new entity looks cheap on paper.

**Plan:**
- The launch scope is **3 strata, 4 entities, 3 contracts, 12 cosmetics**.
- Every new feature must remove one of equal size before it enters a milestone.
- The creative director keeps a public "not now" list.
- The milestone exit test is the only gate. Ideas do not enter because they are cool.

**Trigger:** a milestone slips two weeks or a new feature appears without a cut.

**Response:** cut the feature, not the quality. Ship a smaller game that works.

### R2 — Pressure clone perception

**Why it happens:** the game is a co-op descent horror with a physical hub on Roblox.

**Plan:**
- Lead with the differences in every trailer: blind stalker, white/red lamp, tether, flood.
- Use an original world, names, creature, and art.
- Publish a devlog that shows the design work and the monster sketch.
- Never use Pressure's names in marketing, tags, or thumbnails.
- Ask creators to describe it as "a new co-op descent horror", not "Pressure but".

**Trigger:** comment sections or creators call it a clone.

**Response:** publish a comparison post that explains the original systems. Do not argue. Show.

### R3 — Roblox moderation

**Why it happens:** horror with bodies, voices, and water can cross the line.

**Plan:**
- No gore, blood, dismemberment, or exposed organs.
- The Choir is toothless and bloodless.
- The Drowned is fully clothed, no wounds.
- No child characters or child danger.
- No self-harm, no real-world violence.
- Pre-submit key assets to Roblox support if unsure.
- Keep an alternate "soft" asset pack ready.

**Trigger:** an asset is rejected or a report is upheld.

**Response:** swap to the soft asset within 24 hours. Do not appeal with the same asset.

### R4 — Mobile performance

**Why it happens:** water, fog, many lights, and a big monster.

**Plan:**
- 12k part budget per run, 8 point lights, 30 sounds.
- StreamingEnabled and atomic rooms.
- Low-end quality tier: no future lighting, fewer particles, lower fog.
- Test on a 2022 low-end Android every week.
- The Lank gets a 6-part LOD beyond 60 studs.

**Trigger:** baseline phone drops below 45 fps.

**Response:** cut lights and particles before cutting the monster.

### R5 — Data loss

**Why it happens:** DataStore is a remote service with limits and failures.

**Plan:**
- `UpdateAsync` with ordered retries and jitter.
- Session lock before launch.
- Save on leave, every 120s, and BindToClose.
- Session cache fallback when API access is off.
- A "data restored" support flow with proof of purchase.
- Weekly restore drill in beta.

**Trigger:** any report of lost Dross or cosmetics.

**Response:** freeze purchases, inspect logs, compensate, fix, publish a note.

### R6 — Exploits

**Why it happens:** Roblox clients can send anything.

**Plan:**
- Server owns currency, objectives, monster, and grabbed states.
- Validate type, range, state, and cooldowns.
- Rate-limit every remote.
- No client-authored rewards or positions.
- A monthly security review with a checklist.
- Log rejected calls and watch for patterns.

**Trigger:** a video, a telemetry spike, or an economy anomaly.

**Response:** patch, roll back if needed, compensate, ban exploiters.

### R10 — Burnout

**Why it happens:** two engines, a live game, and a horror audience is a lot.

**Plan:**
- 4-day week after launch.
- One milestone at a time.
- Contractors for art and audio.
- No crunch in the last month; content is cut instead.
- A "stop" rule: if two consecutive weeks miss, cut scope.

**Trigger:** two missed weeks, or a team member works weekends for a month.

**Response:** pause new content, ship a stability patch, take a week off.

### R13 — The Lank looks generic

**Why it happens:** AI and 3D artists default to skulls, glowing eyes, and human muscles.

**Plan:**
- Hard visual lock in `02_MONSTER_THE_LANK.md`.
- 30m silhouette test in fog.
- No glowing eyes. No nose. No muscles. No hat brim.
- The owner's original sketch is the source of truth. The silhouette, socket and mouth files are the lock. If a study disagrees with the sketch, the sketch wins.
- Every new model is compared to the sketch and the lock files before use. No new creature design is allowed.

**Trigger:** a screenshot test fails or a team member says "it looks like Slender Man".

**Response:** stop, rebuild the head and silhouette, re-test.

---

## 3. Assumption log

| Assumption | Confidence | If wrong |
|---|---|---|
| Roblox players want a 12–18 minute co-op horror run | High | Shorten to 8–10 minutes |
| Cosmetic-only monetisation can sustain the game | Medium | Add a fair supporter pack, not power |
| A blind stalker is readable without a minimap | Medium | Add stronger audio/visual tells |
| The 3D hub is affordable on mobile | High | Simplify props, keep the layout |
| Unity PC has an audience | Medium | Ship Roblox only |
| A 3-person team can ship in 12 months | Low–Medium | Cut to 3 strata and 1 engine |

---

## 4. Kill criteria

Stop or pivot if:

1. After 20 testers, fewer than 30% want a second run.
2. The Lank cannot be read at 30m after two art passes.
3. Mobile cannot hold 30 fps on the baseline device after optimization.
4. Data loss cannot be made safe with session locking.
5. The team cannot fund 6 months of runway.
6. Roblox rejects the core assets twice.

Stopping is a valid outcome. A cancelled game is cheaper than a broken live game.

---

## 5. Review log

| Date | Change | Owner |
|---|---|---|
| 11 Dec 2026 | Initial register | Producer |
| | | |
