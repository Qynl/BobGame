# HOLLOWDEEP — Roblox Technical Plan

> **Planning only.** This repository contains no Roblox place or Rojo project. Use this document as the build brief when production starts.

| Field | Value |
|---|---|
| Tooling | Rojo 7.7.1, Luau, Roblox Studio |
| Structure | Realm-first Rojo project |
| Place | One place: Sump House + generated run far below it |
| Players | 1–4 per run; 8 per server |
| Authority | Server-authoritative for objectives, monster, currency |
| Scope | Planned loop: 3D lobby, contract, run, Lank, extraction, shop, save |

---

## 1. Why one place

The Sump House is at the origin. A run is generated **400 studs below** it, inside a sealed shaft. The lift physically takes players down. This gives us:

- A real 3D lobby with no separate menu.
- No `TeleportService` place IDs or reserved servers for the first build.
- A visible descent that hides loading.
- Easy cleanup: destroy the run folder and bring players back up.

**Limitation:** one run at a time per server. Other players stay in the lobby. This is fine for the first build and for small servers. Later, use reserved servers or multiple run slots at different X offsets.

---

## 2. Rojo layout

```text
roblox/HollowDeep/
├── default.project.json
├── README.md
├── src/
│   ├── shared/
│   │   ├── Config.luau          # all balance numbers
│   │   ├── Remotes.luau         # RemoteEvent/Function creation
│   │   ├── Types.luau           # Luau types
│   │   └── SoundIds.luau        # empty placeholders, documented
│   ├── server/
│   │   ├── Main.server.luau     # boot order
│   │   ├── DataService.luau     # DataStore, retries, session cache
│   │   ├── LobbyBuilder.luau    # 3D Sump House
│   │   ├── ShopService.luau     # in-world purchases
│   │   ├── RoundService.luau    # state machine, contracts, payout
│   │   ├── LevelBuilder.luau    # 10-room generation at depth
│   │   ├── LankService.luau     # monster model and AI
│   │   ├── EntityService.luau   # spawn budget for support entities
│   │   ├── entities/
│   │   │   ├── Drowned.luau
│   │   │   ├── Bellkeeper.luau
│   │   │   └── Bloom.luau
│   │   └── ObjectiveService.luau# breakers, valves, tags, lift
│   └── client/
│       ├── Main.client.luau     # wiring
│       ├── Hud.luau             # minimal HUD
│       ├── LampController.luau  # local light, oil UI, server state
│       ├── Interaction.luau     # prompts and hold interactions
│       └── Effects.luau         # fog, camera shake, fade, heartbeat
└── build/
    └── HOLLOWDEEP.rbxlx         # planned output, built by Rojo
```

Rojo mapping:

```json
{
  "name": "HOLLOWDEEP",
  "tree": {
    "$className": "DataModel",
    "ReplicatedStorage": {
      "Shared": { "$path": "src/shared" }
    },
    "ServerScriptService": {
      "Server": { "$path": "src/server" }
    },
    "StarterPlayer": {
      "StarterPlayerScripts": {
        "Client": { "$path": "src/client" }
      }
    },
    "Workspace": {
      "$properties": {
        "StreamingEnabled": true,
        "Gravity": 196.2
      }
    },
    "Lighting": {
      "$properties": {
        "Ambient": [0.043, 0.051, 0.055],
        "OutdoorAmbient": [0.063, 0.078, 0.086],
        "Brightness": 0.6,
        "ExposureCompensation": -0.4,
        "FogEnd": 120,
        "FogColor": [0.078, 0.094, 0.098]
      }
    },
    "SoundService": {
      "$properties": {
        "AmbientReverb": "Cave"
      }
    }
  }
}
```

If Rojo rejects a property type, remove it and set it in `Main.server.luau` with `Lighting` assignments. The build must succeed; the place is the planned deliverable.

---

## 3. Server boot order

`Main.server.luau`:

1. Set server identity and attributes (`RoundState = "Lobby"`).
2. Require `DataService`, start player loading.
3. Build the Sump House with `LobbyBuilder.Build()`.
4. Create the lift and board.
5. Start `ShopService`.
6. Start `RoundService`.
7. Start `ObjectiveService`.
8. Start `LankService` in dormant mode.
9. Start `EntityService` after LankService; it waits for a run state before spawning.
10. Set `Workspace:SetAttribute("HollowdeepReady", true)`.

Order matters: lobby before remotes, remotes before player data.

---

## 4. Data model

### 4.1 Player data

```lua
type PlayerData = {
    version: number,
    dross: number,
    research: number,
    runs: number,
    wins: number,
    deaths: number,
    bestDepth: number,
    contract: string,
    ownedCosmetics: { [string]: boolean },
    equippedSuit: string,
    equippedLamp: string,
    settings: { voice: boolean, shake: boolean, flicker: boolean },
}
```

Default:

```lua
{
    version = 1,
    dross = 0,
    research = 0,
    runs = 0,
    wins = 0,
    deaths = 0,
    bestDepth = 0,
    contract = "Floodworks",
    ownedCosmetics = { ["Suit_Rust"] = true, ["Lamp_Standard"] = true },
    equippedSuit = "Suit_Rust",
    equippedLamp = "Lamp_Standard",
    settings = { voice = true, shake = true, flicker = true },
}
```

- Key: `"Player_" .. userId`.
- Use `UpdateAsync` with a migration function.
- Load on `PlayerAdded`, retry 3 times with jitter.
- Save on `PlayerRemoving`, every 120s, and after a purchase or payout.
- Use `BindToClose` to save all cached data (with a 25s yield limit).
- In Studio without API access, fall back to an in-memory session profile and warn once.
- No session locking in the first build. Document the risk and the upgrade path in `docs/13_RISK_REGISTER.md`.
- Never trust a client with currency. All changes are server-side.

### 4.2 Leaderstats

- `Dross` (IntValue), `Runs` (IntValue). Useful for social proof, not core UI.

### 4.3 Run state

```lua
type RunState = {
    active: boolean,
    seed: number,
    contract: string,
    players: { [Player]: boolean },
    objectives: { Objective },
    done: number,
    total: number,
    flood: number,
    startedAt: number,
    phase: string, -- "Descent" | "Run" | "Extraction" | "Results"
}
```

`RoundService` owns it. Every mutation is server-side. Clients get a compact state table via a `RemoteEvent` (10 Hz max).

---

## 5. Lobby (3D, not UI)

`LobbyBuilder` builds the Sump House at the origin from parts:

| Area | Position | Contents |
|---|---|---|
| Spawn deck | south | SpawnLocation, chalk wall, stairs |
| Dive board | north wall | 3 contract cards with SurfaceGui and ProximityPrompt |
| Marn's cage | north-east | counter, shelves, flare prompt, suiting mirror |
| Lockers | west | cosmetic prompts, suit colour |
| Codex wall | north-west | pinned notes, SurfaceGui text |
| Map table | centre | map part, contract details |
| Radio bar | east | seats, radio prop, ambient emitter |
| Cage lift | centre-south | cage, red lamp, lift prompt |

**Rules:**
- No full-screen lobby UI. Only Roblox's standard topbar and a small "settings" text button (optional).
- Contract selection uses a physical card. The selected card gets a warm light and a check mark.
- The lift uses a `ProximityPrompt` and a 5-second countdown. All players inside the lift join.
- Marn is a simple NPC model (no animation) behind a cage. She has a SurfaceGui dialogue line above the counter, not a dialogue UI.
- Shop items are physical props: flares on a shelf, oil cans in a crate, suits on hooks. A prompt buys them.
- The codex wall shows the last unlocked Field Note as a SurfaceGui page.

**Metrics:** 1 stud = 0.28m. Hub 65×50 studs, ceiling 18 studs. Lift cage 11×11×11 studs.

**Spawn:** `SpawnLocation` at the south deck, neutral, duration 0.

---

## 6. The run

### 6.1 LevelBuilder

- `Build(seed, contract)` returns `LevelData`:
  - `folder` (Model in Workspace at `CFrame.new(0, -400, 0)`)
  - `spawnCFrame`
  - `liftCFrame`
  - `waypoints` (array of `{id, position, room, neighbours}`)
  - `rooms` (array of `{id, type, model, center, size}`)
  - `objectives` (array of `{id, type, position, done}`)
  - `hidingSpots`
  - `waterY`
- Rooms are part-based, built with a helper `roomPart(size, cframe, colour, material)`.
- Each room has a floor, four walls with door gaps, ceiling, water plane, 1–2 lights, props, and a name attribute.
- Stud metrics: corridor 9 studs wide, ceiling 11, tall hall 24, door 4.2×7.8.
- Use a fixed validated layout with seed-based variation in props, objective spots, and water level. This is safer than a fully random graph for the first build.
- Layout:
  - Entry Lock at (0, 0, 0)
  - Service Corridor at (0, 0, -40)
  - Flooded Hall at (0, 0, -95)
  - Pump Room at (55, 0, -95)
  - Breaker Room at (55, 0, -150)
  - Drowned Bunks at (0, 0, -150)
  - Secret Resin Nook at (-55, 0, -95)
  - Junction at (0, 0, -205)
  - Sump Crossing at (0, 0, -260)
  - Lift Exit at (0, 0, -320)
- Corridors connect doorways. `LevelBuilder` adds door frames and open doors.
- Set all parts `Anchored = true`, `CanCollide` for floors/walls only.
- Use `CollectionService` tags: `HD_Room`, `HD_Locker`, `HD_Objective`, `HD_Oil`, `HD_Flare`, `HD_Vent`, `HD_Waypoint`.
- `StreamingEnabled` is on; set each room model `ModelStreamingMode = Enum.ModelStreamingMode.Atomic`.
- Keep parts under 12k. Merge decorative pipes with `UnionAsync` only if the count exceeds 12k.

### 6.2 Objectives

- `ObjectiveService` binds ProximityPrompts to objective parts.
- Prompt triggers `RemoteEvent:ObjectiveInteract(objectiveId)`.
- Server validates:
  - Round is active.
  - Player is in the run and alive.
  - Distance < 12 studs.
  - Objective not done.
  - Correct interaction type (hold for valve).
- Breaker: 1.2s hold, +25m noise, section lights on.
- Valve: 2.5s hold, flood −12, +18m noise.
- Tag: instant, +20 Dross, +5m noise.
- Anomaly: instant camera flash (server sets a light), +20m light.
- Lift: 6s hold; only if all objectives done; starts extraction.

### 6.3 Flood

- Starts at 0, +0.09/s in the run, +0.12/s in extraction.
- Server broadcasts every 1s.
- Client shows water plane at `waterY + flood/100 * 4` studs and a HUD bar.
- At 70, player speed ×0.75; at 90 warning; at 100 fail.
- Water plane: one large transparent part per room, moved by server attributes. Keep it simple.

### 6.4 Extraction

- 30s hold. The Lank is scripted to approach at 15s.
- Players must be in the lift area. A grabbed player must be freed before the cage closes; there is no carrying.
- At 0, survivors get payout; run folder is destroyed after 10s; players teleport to the lobby.
- Payout: base 100 + 25 per objective + 50 survival + loot; 10% per extra survivor.
- Research: +1 per anomaly, +1 first win.
- DataService adds Dross and stats.

---

## 7. The Lank (Roblox)

### 7.1 Model

`LankService.createModel()` builds:

- Root `Model` named "TheLank", `PrimaryPart = Torso`.
- Torso: 1.2×2.2×0.9 studs, black SmoothPlastic, anchored.
- Head: wedge/part cluster, 2.6×2.2×1.4, black Slate.
- Two eye sockets: black parts inset, no light. Use `Neon` with black colour? Neon black is not visible; use `SmoothPlastic` black and a rim of dark grey.
- Mouth: a dark red-black part with 12 thin white teeth parts.
- Arms: 2 segments each, 0.35×4.2×0.35, black.
- Hands: 3 thin fingers each.
- Legs: 2 segments each, 0.4×4.8×0.4.
- 22–28 parts total. Weld all to the torso. No Humanoid.
- Add a `BillboardGui`? No. No name tag.
- Server moves the model with `PivotTo`. Clients see replication at the default rate. For smoothness, a client-side `LankVisual` can interpolate, but keep server authority for position.
- Animation: server updates arm/leg CFrames at 20 Hz with sine offsets, but avoid many property writes. Better: 4 tweens on loops? For the first build, a subtle body bob (root CFrame only) is enough. Add a `LankAnimator` client module later.

### 7.2 AI

- Server loop at 10 Hz.
- States: Dormant, Patrol, Listen, Investigate, Hunt, Search, Grab, Retreat.
- `waypoints` from LevelBuilder. A* or BFS on the small graph. Move with `CFrame.lookAt` + `PivotTo` at speed.
- Hearing:
  - Server samples each player's velocity every 0.5s.
  - If speed > 20 studs/s: emit noise 22m.
  - If wading (humanoid HipHeight / water): 12m.
  - Walking: 8m.
  - Breathing: 3m, unless the client sets `HoldingBreath` (server validates stamina? Keep simple).
  - Server actions (breaker, valve, flare) emit noise directly.
- Light:
  - Client sets `LampMode` on its player via remote. Server validates enum and cooldown.
  - Lank checks distance and raycast. White radius 28m, red 6m.
- Tether:
  - Server knows `TetherClipped` (default true). Every 45s, if clipped, stimulus at player's room.
- Attack:
  - Within 7 studs and line of sight: wind-up 0.8s, then grab.
  - Grab: set player `Grabbed` attribute, anchor HumanoidRootPart, camera effects, 6-second timer.
  - A teammate within 10 studs can free the player with a flare or a wrench hit. The grabbed player can use their own flare.
  - If not freed in 6 seconds, the player dies: `Humanoid.Health = 0`, `Deaths += 1`. No 45-second bleed-out. Do not show gore. The body stays; carried loot drops.
- Fairness:
  - Grace 45s.
  - No spawn within 90 studs.
  - No grab in the lift/lobby.
  - Hunt cooldown 60s.
  - One scripted approach at extraction.

### 7.3 Client effects

- `Effects` sets `Lighting` fog, `Atmosphere`, `ColorCorrection`, and a camera shake based on distance to the Lank.
- Footstep sounds: use `SoundIds` (empty by default). If empty, no sound. Keep the code path.
- Heartbeat: client timer based on Lank distance; visual pulse on HUD.
- Lamp flicker: client-side light intensity, but server owns `LampMode`.
- No local monster movement. Server is authoritative.

### 7.4 Support entities (launch)

`EntityService` owns the spawn budget and the simple server loops for the launch roster. It reads room tags from `LevelBuilder` and places:

- **Drowned:** water rooms, 2–4 per run (first-build cap: 2), never within 15 studs of the entry or a dry route.
- **Bellkeeper:** a fixed 2–3 room route, max 1 per run, never in the first two rooms.
- **Bloom:** the Resin Gallery or any resin-tagged room, 2–4 per run.

| Entity | Server behaviour | Counter |
|---|---|---|
| Drowned | Hidden part in water; on touch, grabs an ankle and pulls at 0.6 m/s. A flare or wrench frees the player. It cannot leave water. | Catwalk, wrench, flare |
| Bellkeeper | Patrols a CFrame route. Every 30–40s it emits a 40m noise event to `LankService`. A clapper prompt removes the bell. | Cut the clapper, avoid, bait |
| Bloom | Proximity check against `LampMode`. White light within 6m or touch causes a burst: 20m noise and a spore slow. Red light for 3s harvests resin. | Red light, distance |

Rules:

- No entity spawns in the lift, hub, first room, or a player's view.
- `EntityService` checks `RoundService.state` and the Director intensity before spawning.
- The Lank is the only entity with a full state machine. Supports use short loops and one counter each.
- Choir and Silt Fry are 1.0 content. The launch roster is Lank + 3 supports (4 total). `17_ENTITY_ROSTER.md` has the full design.

---

## 8. Remote events and security

`Remotes.luau` creates:

| Remote | Direction | Payload | Validation |
|---|---|---|---|
| `SetLamp` | C→S | mode string | Enum, alive, 0.2s cooldown |
| `SetBreath` | C→S | boolean | Alive, in run |
| `SetTether` | C→S | boolean | Alive, in run, near anchor if reclip |
| `ObjectiveInteract` | C→S | objectiveId string | In range, type, not done, hold check |
| `StartDive` | C→S | none | In lift, 3s cooldown, lobby state |
| `SelectContract` | C→S | contract string | In range of board, lobby state |
| `BuyItem` | C→S | itemId string | In range, funds, stock |
| `RescuePlayer` | C→S | player | In range ≤10 studs, target grabbed, 6s window, rescuer has flare or wrench |
| `Flare` | C→S | none | Has flare, alive, cooldown |
| `RequestState` | C→S | none | Rate-limited |
| `RunState` | S→C | table | Compact, 10 Hz |
| `HudEvent` | S→C | table | Messages, objectives, oil |
| `MonsterEvent` | S→C | table | State, position, grab |
| `Grabbed` | S→C | table | Target, 6s timer |

**Rules:**
- Server never trusts distances, funds, items, or states from the client.
- Rate-limit all remotes per player. Drop invalid calls. Log repeated abuse.
- Validate `typeof`, string length, and enum membership.
- Do not send the full map or monster path to clients.
- Currency is server-only.
- Use `Player:GetAttribute` for replicated state (lamp, grabbed, tether) so the client can render without extra remotes.

---

## 9. Client HUD

- Bottom-right: oil bar and mode icon (white/red/off).
- Top-centre: one objective line.
- Top-left: flood bar with depth label.
- Bottom-left: breath ring, only while holding.
- Centre: hold prompt (ProximityPrompt handles most).
- Grabbed: centre text and 6-second ring.
- Subtitles: bottom, event-driven.
- No inventory, no minimap, no health bar.
- All UI is created in code; no image assets required. Keep it under 50 frames.

Mobile:
- Roblox default touch controls.
- Add three buttons: Lamp, Red, Flare. Breath button in the bottom-right action cluster. Tether toggle in the topbar.
- Disable jumping: set `Humanoid.JumpPower = 0` and `Humanoid.JumpHeight = 0`. Test that no touch button can jump.
- Use `UserInputService.TouchEnabled` to show them.
- Ensure prompts are reachable.

---

## 10. Performance

| Metric | Target |
|---|---|
| Parts per run | < 12,000 |
| Parts per room | < 1,200 |
| Point lights visible | < 8 |
| Server heartbeat | < 4 ms |
| Client frame | 60 fps on a mid-range phone |
| Replication | < 40 KB/s per player |
| Concurrent sounds | < 30 |

**Techniques:**
- Shared materials and colours.
- `StreamingEnabled` with atomic rooms.
- Anchor all parts.
- No unions on mobile; no mesh parts at launch.
- Reuse props via `Clone()`.
- Limit lights to hero rooms.
- Destroy the run folder after the round.
- Use attributes and a 10 Hz state packet instead of many remotes.

---

## 11. Build and test

### Build

```bash
cd roblox/HollowDeep
rojo build -o build/HOLLOWDEEP.rbxlx
```

If Rojo is not installed:

```bash
curl -L -o rojo.zip https://github.com/rojo-rbx/rojo/releases/download/v7.7.1/rojo-7.7.1-linux-x86_64.zip
unzip rojo.zip -d rojo-bin
./rojo-bin/rojo build -o build/HOLLOWDEEP.rbxlx
```

### Studio test

1. Open `build/HOLLOWDEEP.rbxlx`.
2. Enable `Game Settings > Security > Allow HTTP requests`? Not needed.
3. Enable `Studio Access to API Services` for DataStore testing.
4. Press Play. You spawn in the Sump House.
5. Walk to the dive board. Select a contract.
6. Walk into the lift. Press E. Wait 5s.
7. The cage descends and the run starts.
8. Check: lamp, oil, tether, objectives, flood, Lank, grab, flare, rescue, lift.
9. Complete the run. Check Dross and return to hub.
10. Stop and press Play again. Check saved Dross (with API access).

### Test matrix

| Test | Expected |
|---|---|
| 1 player solo | Run starts, Lank hunts, solo grab kills after 6s |
| 2 players | Rescue works, co-op bonus applies |
| 4 players | All spawn, one lift starts, no duplicate objectives, rescue works |
| Drowned | Ankle grab only in water; flare or wrench frees; cannot leave water |
| Bellkeeper | Ring sends the Lank; cutting the clapper silences it permanently |
| Bloom | White light or touch bursts; red light harvests resin |
| Player leaves mid-run | Removed from run, loot kept? No — lose carried loot |
| Server shutdown | Data saved in BindToClose |
| DataStore failure | Defaults load, warn, no crash |
| Spam remote | Rate-limited, no state change |
| Mobile | Buttons visible, prompts reachable |

---

## 12. Definition of done (Roblox)

- [ ] Rojo build succeeds.
- [ ] Place opens without errors.
- [ ] Sump House is 3D and walkable; no lobby menu.
- [ ] Contract board, shop, codex wall, lift work.
- [ ] Run generates at depth with 10 rooms.
- [ ] Lamp white/red, oil, tether, breath work.
- [ ] 3 objective types and flood work.
- [ ] The Lank patrols, hears, hunts, grabs, retreats.
- [ ] Grab, flare, rescue, death, payout work.
- [ ] Drowned, Bellkeeper and Bloom spawn and obey their counters.
- [ ] DataStore saves Dross and stats; failure is safe.
- [ ] 60 fps on a mid-range phone.
- [ ] No free models or unlicensed assets.
- [ ] README has build and Studio steps.

---

## 13. Known limits

- One run per server.
- No final animations or audio assets.
- No session locking in DataStore.
- No matchmaking; players join the same server.
- The Lank uses a waypoint graph, not PathfindingService.
- No anti-cheat beyond server validation and rate limits.
- No voice chat implementation; Roblox spatial voice is configured in the experience settings.

These are documented so the team can plan, not hidden.
