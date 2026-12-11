# HOLLOWDEEP — Art Direction

| Field | Value |
|---|---|
| Version | 1.0 |
| Style | Wet folk-industrial horror, grounded, low-saturation. Photoreal target on PC; PBR realistic on Roblox. |
| Engine constraints | Roblox low-poly, Unity mid-poly |
| Key emotion | Cold, quiet dread with warm pockets of safety |

---

## 1. The look in one paragraph

The world is wet, dark, and handmade. Everything looks like it was built by people who did not have enough money and then left in a hurry. Paint peels in long strips. Iron blooms orange. Water sits in every low place. Light comes from a few tired practical lamps: sodium amber, emergency green, cage red. The only beautiful thing is the resin, and it is wrong. The Lank is a hole in the world shaped like a person, made of wet black fibre. There are no glowing eyes, no gore, and no neon. The horror is in the silhouette and the sound.

### 1.1 Photoreal target

The PC/Unity version targets photoreal PBR: wet skin, rough canvas, pitted iron, volumetric fog, practical lights, soft film grain, and real lens response. The Roblox version keeps the same design language with Future lighting, PBR materials, and meshes, at lower fidelity.

The images in `assets/` are **look targets**, not in-game screenshots. They show material response, lighting and silhouette. They are not final textures and should not be shipped as flat decals.

**Photoreal rules:**

- Wet surfaces are the default. Dry surfaces look wrong.
- Light comes from practical sources. No invisible fill.
- Shadows are soft and deep, but edges stay readable.
- Skin and cloth show subsurface warmth only when backlit.
- Water reflects the room, not the sky.
- Grain, bloom and chromatic aberration stay subtle. No Instagram filters.
- The Lank is matte black with wet highlights. It is never glossy rubber.

---

## 2. Colour palette

| Name | Hex | Use |
|---|---|---|
| **Sump black** | `#07090A` | Deep shadow, the Lank's body, water at night |
| **Wet slate** | `#1C2426` | Concrete, wet rock, metal in shadow |
| **Rust** | `#7A3E22` | Pipes, bolts, lockers, rails |
| **Sodium amber** | `#FFB454` | Work lamps, lamp glow, safe warm light |
| **Emergency red** | `#C4372C` | Lift cage, warnings, red lamp mode |
| **Resin gold** | `#D9A441` | Resin, amber clues, valuable loot |
| **Bone** | `#D8D3C3` | Teeth, old paper, name tags |
| **Moss** | `#4B5A45` | Wet stone, algae, the Bunkline |
| **Cold sky** | `#6C7F86` | Shaft light, storm, outside |

**Rules:**
- 80% of the frame is in the black-to-slate range.
- One warm amber light per room. It is the eye's anchor.
- Red is reserved for the lift, danger, and the red lamp. It is never decorative.
- Resin gold is the only saturated colour that is not a light source. Use it sparingly.
- No pure white lights except the player's white lamp and the camera flash.

---

## 3. Lighting

### 3.1 Principles

1. **Light is a map.** The player should be able to read the room from the warm pools.
2. **Light is a threat.** White light attracts the Lank. The most beautiful light is the most dangerous.
3. **Darkness is not empty.** Use silhouettes, rim light, and fog to suggest space. Never pure black in the walk path.
4. **Practical sources.** Every light comes from a visible object: a cage lamp, a gauge, a window, a flare, resin.
5. **Wet surfaces.** The world is wet. Specular highlights are the main texture. Roughness varies: wet metal is glossy, wet concrete is matte with puddles.

### 3.2 Per-stratum lighting

| Stratum | Key colour | Fog | Contrast | Special |
|---|---|---|---|---|
| Sump House | Warm amber + cold storm | Low | Medium | Safe, lived-in |
| Floodworks | Sodium amber | Medium | High | Industrial, readable |
| Bunkline | Bare bulb warm | Medium | High | Personal, tight |
| Resin Gallery | Resin gold | Thick | Low | Beautiful, dreamlike |
| Choirworks | Bioluminescent green | Thick | Low | Wrong, organic |
| Underlake | No key, rope lights | Very thick | Very high | Void, warm water |
| The Wick | One lamp far below | Low | Extreme | Final, vertical |

### 3.3 Unity settings (prototype)

- Built-in Render Pipeline, Linear colour space.
- Fog: exponential squared, density 0.035, colour wet slate.
- Ambient: flat, very dark (`#0A0C0D`).
- One directional light for the hub storm, low intensity.
- Spot lights for lamps, range 12–18m, spot angle 55–70°, intensity 2–4.
- Point lights for practicals, range 4–6m, warm.
- Real-time shadows: only the player lamp and the main room light. Other lights use baked or no shadows for performance.
- Post: subtle grain, vignette, colour grading (cool shadows, warm highlights). No heavy chromatic aberration.

### 3.4 Roblox settings (launch)

- `Lighting.Technology = Future`.
- `Lighting.Ambient` ≈ `#0B0D0E`, `OutdoorAmbient` ≈ `#101416`.
- `Lighting.Brightness` 0.6, `ExposureCompensation` −0.4.
- `Atmosphere.Density` 0.45, `Offset` 0.1, `Color` slate, `Decay` dark.
- `FogEnd` 120 studs in normal rooms, 60 in deep rooms.
- PointLights limited: max 8 visible at once. Use SurfaceLights for small props.
- No future lighting on low-end mobile: fall back to ShadowMap, raise ambient slightly.

---

## 4. Materials and surfaces

| Surface | Look | Unity | Roblox |
|---|---|---|---|
| Wet concrete | Dark grey, puddles, stains | Standard, smoothness 0.35 | Concrete, colour slate, puddle decals |
| Rusted iron | Orange bloom, peeling paint | Standard, metallic 0.6, smoothness 0.25 | CorrodedMetal, rust colour |
| Painted metal | Chipped, one accent colour | Standard, smoothness 0.4 | Metal, custom colour |
| Wet wood | Dark, swollen, grain | Standard, smoothness 0.2 | Wood, dark brown |
| Water (shallow) | Black, reflective, ripples | Transparent plane + normal map | Glass/Plastic transparent, slight wave |
| Resin | Amber, glossy, translucent | Standard, emission 0.2 | Neon/Glass, amber, low brightness |
| Filament (Lank) | Black, wet, fibrous | Standard, smoothness 0.75 | SmoothPlastic + hair cards |
| Paper | Bone, damp, curled | Standard, smoothness 0.1 | Paper material, off-white |
| Chalk | White, dusty | Decal | SurfaceGui/Decal |

**Texture budget:**
- Unity: 1K–2K for hero props, 512 for set dressing, trim sheets for walls.
- Roblox: no custom textures at launch except UI and decals. Use materials and colours. Add 512px decals for hero props later.

---

## 5. The Sump House art pass

**Feeling:** a warm lifeboat in a storm. The player should want to stay.

- **Architecture:** 1920s brick and iron pump station. High windows with storm outside. A mezzanine with lockers. A flooded lower floor with a walkway.
- **Light:** amber cage lamps, a green desk lamp at Marn's cage, a cold blue shaft from the high window. The lift has a red lamp.
- **Props:** mugs, oil cans, rope coils, diving helmets, a kettle, a radio, a wall of names, a map with pins, a chalk tally, a mop, boots.
- **Marn's cage:** an old diving bell with a cut door. Shelves of flares, lamps, charms, and a shotgun she never uses.
- **Dive board:** corkboard, paper contracts, red string, a tide chart, a photo of the 1974 crew with one face scratched out.
- **Codex wall:** pinned notes, photos, a child's drawing of the lift, a map with a black hole in it.
- **The lift:** a steel cage with a red lamp, a brass lever, and a warning sign. It should look like it has gone down too many times.

**Concept images:** `assets/lobby/sump-house-wide.jpg`, `dive-board.jpg`, `quartermaster-cage.jpg`, `cage-lift.jpg`.

---

## 6. The Floodworks art pass

**Feeling:** a machine that died and was left running.

- **Architecture:** brick arches, iron pipes, riveted tanks, catwalks, valves, gauges, a flooded lower level.
- **Water:** ankle-deep in corridors, waist-deep in the hall. Black with amber reflections and fine fibre.
- **Props:** pump housings, broken gauges, a bell, rope, oil drums, a dead diver's boot, a lunch box, a canary cage (empty).
- **Signage:** stencilled numbers and arrows, hand-painted warnings, Meridian safety forms. No long readable text in art images.
- **Landmark:** the flooded bell in the hall. It hangs just above the water and rings when the pump starts.
- **Colour script:** slate and rust, amber pools, one red lamp at the exit. The resin room adds gold.

**Concept images:** `assets/rooms/entry-lock.jpg`, `pump-hall.jpg`, `breaker-room.jpg`, `drowned-bunks.jpg`, `lift-exit.jpg`, `vent-crawl.jpg`, `corridor-scare.jpg`.

---

## 7. The Lank art pass

See `02_MONSTER_THE_LANK.md` for the full bible.

**Rules for artists:**
- No glowing eyes. The sockets are holes.
- No gore. Black fibre, wet sheen, bone teeth.
- The silhouette must read as a hanging black tear at 30m.
- The head is the acting centre. It leads every movement.
- The creature should look sad for one frame after a kill. Not evil. Lost.
- Filaments must move in still air.
- Scale: 5.2m. A 1.8m human reaches its waist.

**Concept images:** `assets/monster/lank-fullbody.jpg`, `lank-face.jpg`, `lank-listen.jpg`, `lank-ceiling.jpg`, `lank-design-board.jpg`, `lank-proportion-guide.png`. The fullbody and face are the model lock; `lank-listen` and `lank-ceiling` are earlier head passes.

**Other entities:** `assets/entities/drowned.jpg`, `bellkeeper.jpg`, `choir-wall.jpg`, `silt-fry.jpg`, `bloom.jpg`.

---

## 8. UI and HUD

**Style:** diegetic, analogue, military-surplus.

- Stencil type, stamped numbers, handwritten notes.
- Paper, brass, glass, chipped paint. No glossy sci-fi panels.
- The lamp gauge is a glass oil window with a needle.
- The objective clipboard is a real object with typed lines and a pencil mark.
- The tether indicator is a small amber bead on a wire at the edge of the screen.
- Menus (pause/settings) use a dark paper texture and simple type.

**Fonts:** use open-licence fonts only. Suggestions:
- Headings: **Oswald** (SIL OFL) or **Barlow Condensed** (SIL OFL).
- Body: **IBM Plex Sans** (SIL OFL) or **Inter** (SIL OFL).
- Handwriting: **Caveat** (SIL OFL).
Include licence files if fonts are added. The planned build uses engine default fonts to avoid licence risk.

**HUD inventory:**
- Oil gauge (bottom right)
- Breath ring (bottom left, only while holding)
- Objective line (top, fades)
- Interaction prompt (centre)
- Tether beads (right edge)
- Grabbed ring (centre)
- Subtitles for sound cues (bottom centre, optional)
- No minimap, no health bar, no ammo counter.

---

## 9. VFX

| Effect | Use | Notes |
|---|---|---|
| Water ripple | Footsteps, drips, Lank movement | Small, frequent |
| Drip splash | Ceiling leaks | Random, ambient |
| Dust motes | Lamp beams | Light volumetric feel |
| Fog wisps | Doorways, deep rooms | Slow |
| Lamp flicker | Lank proximity, bad wiring | Wave from nearest light |
| Filament shed | Lank movement, flare hit | Black fibres, no blood |
| Resin glow pulse | Loot, spore bloom | Amber, slow |
| Camera shake | Grab, pump start, lift | Option to reduce |
| Water surge | Flood stage rise | Ankle to waist |
| Breath fog | Cold rooms | Subtle |
| Screen grain | Always, very subtle | Option to disable |

**No:** blood sprays, screen blood, jump-scare face flashes, heavy lens distortion, strobing.

---

## 10. Cameras

- First person, eye height 1.65m.
- FOV 75° default, 85° sprint, 70° crouch. Smooth.
- Head bob: subtle, 0.02m, disabled by accessibility option.
- Grab: camera tilts 25°, pulls toward the Lank's head, then black.
- Lift: camera shakes during descent, then settles.
- No cinematic camera in normal play. The player's eyes are the camera.

---

## 11. Reference board

| Image | Use |
|---|---|
| `assets/keyart/cover.jpg` | Cover, store page, poster |
| `assets/keyart/hero-wide.jpg` | README hero, press |
| `assets/keyart/roblox-thumbnail.jpg` | Roblox thumbnail |
| `assets/branding/*` | Icon, social preview, wordmark |
| `assets/lobby/*.jpg` | Hub modeling and lighting reference |
| `assets/rooms/*.jpg` | Level blockout and lighting reference |
| `assets/monster/*.jpg` | Creature modeling and animation reference |
| `assets/props/*.jpg` | Hero prop modeling reference |
| `assets/lore/field-notes.jpg` | Codex and paper UI reference |

All images are **concept art**, not final in-game assets. They are generated for this project and stored in the repo. See `assets/README.md` for provenance and usage.

---

## 12. Asset pipeline

### Unity
1. Model in Blender or use ProBuilder for greybox.
2. Export FBX, scale 1 unit = 1 m, Y-up.
3. Materials: Standard shader, packed metallic/smoothness.
4. Textures: PNG, sRGB for albedo, linear for masks.
5. Prefabs: `Assets/HollowDeep/Prefabs/`. The planned build uses primitives, so art can be dropped in later.
6. LODs for hero props at 60%, 30%, 10%.
7. Lighting: real-time for lamp, mixed for rooms.

### Roblox
1. Build with parts and CSG only when necessary. Avoid unions on mobile.
2. One material per surface, use colour variation instead of textures.
3. Max 8 point lights visible. Use SurfaceLights for props.
4. Keep a run under 12k parts. Target 8k.
5. Use `StreamingEnabled`, `ModelStreamingMode = Atomic` for rooms.
6. Collision: simple boxes, no mesh collision on props.
7. LOD: swap hero props to a low-part version beyond 80 studs.
8. No free models. All assets original or licensed with a file in `assets/third_party/`.

---

## 13. Style tests

Before the art pass is approved, these five screenshots must work:

1. **The first lift view:** player sees the Flooded Hall, the bell, and one amber lamp. It should look like a place, not a level.
2. **The locker view:** player inside a locker, looking through slats at the Lank passing. The silhouette must read.
3. **The pump room:** two levels, one warm valve light, water reflections.
4. **The resin gallery:** beautiful amber, wrong organic shapes, one dark exit.
5. **The hub:** warm, safe, lived-in. The player should want to stay.

If a screenshot does not work in black and white, the lighting is wrong. Value first, colour second.

---

## 14. Art approvals

| Checkpoint | Approver | Criteria |
|---|---|---|
| Greybox | Design | Metrics, routes, readability |
| Lighting pass | Art + Design | Value structure, safe/danger read |
| Monster pass | Art + Creative | Silhouette, no glowing eyes, scale |
| Hub pass | Art + Creative | Warm, functional, no menu feel |
| Final | Creative | Cohesive, performant, accessible |
