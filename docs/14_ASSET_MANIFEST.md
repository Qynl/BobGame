# HOLLOWDEEP — Asset Manifest

| Field | Value |
|---|---|
| Version | 1.0 |
| Total concept images | 36, plus 3 branding files |
| Location | `assets/` |
| Status | Concept and look-target art. Not final in-game textures. |
| Gallery | `assets/GALLERY.md` |

---

## 1. Monster and creature art

| File | Size | Use | Status |
|---|---|---|---|
| `assets/monster/lank-fullbody.jpg` | 832×1248 | Main full-body look target, codex, store | Locked |
| `assets/monster/lank-face.jpg` | 1024×1024 | Face close-up, death screen, codex | Locked |
| `assets/monster/lank-listen.jpg` | 1248×832 | Listen behaviour, mood target | Earlier pass |
| `assets/monster/lank-ceiling.jpg` | 1392×752 | Ceiling reveal, mood target | Earlier pass |
| `assets/monster/lank-design-board.jpg` | 1800×1200 | Canonical one-page design board | Locked |
| `assets/monster/lank-proportion-guide.png` | 900×1200 | Reconstructed scale guide | Scale reference |
| `assets/monster/lank-scale.jpg` | 1400×1100 | 1.8m human scale comparison | Approved |
| `assets/entities/drowned.jpg` | 832×1248 | The Drowned concept | Early concept |
| `assets/entities/bellkeeper.jpg` | 832×1248 | The Bellkeeper concept | Early concept |
| `assets/entities/choir-wall.jpg` | 1392×752 | The Choir concept | Early concept |
| `assets/entities/silt-fry.jpg` | 1392×752 | Silt Fry concept | Early concept |
| `assets/entities/bloom.jpg` | 880×1184 | The Bloom concept | Early concept |

**Model lock:** `lank-fullbody.jpg` and `lank-face.jpg` are the canonical pair. `lank-listen.jpg` and `lank-ceiling.jpg` are earlier head passes; use them for mood and behaviour only.

**Entity art status:** an early concept pass. The rules in `17_ENTITY_ROSTER.md` win over the images.

**Missing monster assets:** back view, three-quarter turnaround, eye macro, mouth macro, hand detail, animation keyframes, Roblox low-poly model, Unity high-poly model. These are production tasks in `15_BACKLOG.md`.

---

## 2. Key art and store art

| File | Size | Use | Status |
|---|---|---|---|
| `assets/keyart/cover.jpg` | 832×1248 | Cover, store page, GitHub preview | Approved |
| `assets/keyart/hero-wide.jpg` | 1600×900 | README hero, press, design board | Approved |
| `assets/keyart/roblox-thumbnail.jpg` | 1392×752 | Roblox thumbnail A/B test | Approved |
| `assets/branding/roblox-icon.jpg` | 512×512 | Roblox game icon | Approved |
| `assets/branding/social-preview.jpg` | 1280×640 | GitHub social preview | Approved |
| `assets/branding/logo.svg` | vector | Wordmark | Draft |

**Missing:** final 512×512 store icon (a concept exists at `assets/branding/roblox-icon.jpg`), 1280×720 thumbnail variants, 1920×1080 press screenshot frame, final logo lockup, Steam capsule sizes. These are in the backlog.

---

## 3. Hub (Sump House)

| File | Size | Use | Status |
|---|---|---|---|
| `assets/lobby/sump-house-wide.jpg` | 1392×752 | Hub layout and lighting reference | Approved |
| `assets/lobby/dive-board.jpg` | 1184×880 | Contract board prop reference | Approved |
| `assets/lobby/quartermaster-cage.jpg` | 1184×880 | Marn's shop reference | Approved |
| `assets/lobby/cage-lift.jpg` | 880×1184 | Lift prop reference | Approved |
| `assets/lobby/sump-house-exterior.jpg` | 1392×752 | Establishing shot, loading screen | Approved |

**Missing:** floor plan, locker wall, codex wall, radio bar, map table (a separate image is planned), hub lighting breakdown.

---

## 4. Rooms

| File | Size | Use | Status |
|---|---|---|---|
| `assets/rooms/entry-lock.jpg` | 1392×752 | Entry room look target | Approved |
| `assets/rooms/pump-hall.jpg` | 1392×752 | Floodworks hero room | Approved |
| `assets/rooms/breaker-room.jpg` | 1392×752 | Power objective room | Approved |
| `assets/rooms/drowned-bunks.jpg` | 1392×752 | Bunkline / lore room | Approved |
| `assets/rooms/resin-gallery.jpg` | 1392×752 | Resin Gallery | Approved |
| `assets/rooms/choir-shaft.jpg` | 880×1184 | Choirworks vertical room | Approved |
| `assets/rooms/underlake.jpg` | 1392×752 | Underlake crossing | Approved |
| `assets/rooms/lift-exit.jpg` | 1392×752 | Extraction room | Approved |
| `assets/rooms/vent-crawl.jpg` | 1248×832 | Crawlspace connector | Approved |
| `assets/rooms/corridor-scare.jpg` | 1392×752 | Long corridor reveal | Approved |

**Missing:** junction safe room, secret nook, flooded bell close-up, pump room upper catwalk, Bunkline corridor, Wick finale. Add during M2.

---

## 5. Props and lore

| File | Size | Use | Status |
|---|---|---|---|
| `assets/props/sump-lamp.jpg` | 1024×1024 | Hero prop: the lamp | Approved |
| `assets/props/diver-suit.jpg` | 1024×1024 | Player suit reference | Approved |
| `assets/props/breaker-box.jpg` | 1024×1024 | Breaker prop | Approved |
| `assets/props/resin-sample.jpg` | 1024×1024 | Loot prop | Approved |
| `assets/props/flare.jpg` | 1024×1024 | Flare prop | Approved |
| `assets/lore/field-notes.jpg` | 1184×880 | Codex / paper UI reference | Approved |

**Missing:** Marn character sheet, tether spool, valve wheel, lift console, chalk wall, mugs, map table, 12 Field Note paper layouts, UI icons, HUD mockup.

---

## 6. Branding

| File | Size | Use | Status |
|---|---|---|---|
| `assets/branding/social-preview.jpg` | 1280×640 | GitHub and social share preview | Approved |
| `assets/branding/roblox-icon.jpg` | 512×512 | Roblox game icon | Approved |
| `assets/branding/logo.svg` | Vector | Wordmark and lockup | Draft |

The logo uses a system font fallback. Replace it with a licensed font or outlined paths before print or store use.

---

## 7. Asset rules

### 6.1 Naming

- Lowercase, hyphenated: `lank-fullbody.jpg`.
- Group by use, not by engine: `monster/`, `entities/`, `rooms/`, `lobby/`, `props/`, `lore/`, `keyart/`.
- No spaces, no dates in filenames, no "final-final".
- Version variants: `lank-fullbody-v2.jpg`, and keep the old file until approved.

### 6.2 Image rules

- No text baked into concept art. Text is added in the layout or UI.
- No logos, watermarks, or signatures.
- No gore, blood, or dismemberment.
- The Lank must obey the visual lock in `02_MONSTER_THE_LANK.md`.
- Keep the source prompt and the output file together for provenance.
- Do not ship a concept image as a flat texture or decal without an art review.

### 6.3 Resolution

| Use | Minimum |
|---|---|
| Concept / reference | 1024 px longest edge |
| Roblox thumbnail | 1920×1080 |
| Roblox icon | 512×512 |
| Steam capsule | 1920×620 (and variants) |
| In-game texture | 512–2048, power of two |
| Codex image | 1024×1024 |

### 6.4 Provenance

- All current images were generated for this project on 11 December 2026.
- The monster sketch was supplied by the project owner in chat.
- The uploaded sketch did not reach the workspace as a file. The proportion guide and design board are reconstructions from it.
- Keep the original upload in `assets/monster/original-upload/` when available. Do not overwrite it.
- Add a licence line for every commissioned or third-party asset in `assets/third_party/LICENSES.md`.

### 6.5 AI disclosure

- Label these files as **concept art / look targets** in store and press material.
- Do not claim they are in-game screenshots.
- Final game assets should be modelled and textured by a human artist, using these images as reference.
- Check platform policy before uploading AI images as Roblox decals.

---

## 8. Asset production queue

| Priority | Asset | Owner | Milestone |
|---|---|---|---|
| P0 | Lank high-poly model and 6 animations | 3D artist | M1 |
| P0 | Lank low-poly Roblox model | 3D artist | M1 |
| P0 | Player suit model and first-person arms | 3D artist | M1 |
| P0 | Sump House kit (board, cage, lift, lockers) | 3D artist | M1 |
| P0 | Floodworks kit (pipes, pumps, valves, doors) | 3D artist | M2 |
| P0 | Lamp, tether, flare, breaker props | 3D artist | M2 |
| P1 | 5 entity models | 3D artist | M3 |
| P1 | 12 Field Note layouts | UI artist | M3 |
| P1 | HUD icons | UI artist | M2 |
| P1 | Final 512×512 icon and 3 thumbnails | Art director | M5 |
| P2 | Hub radio, mugs, boots, personal props | 3D artist | M4 |
| P2 | Steam capsule and logo lockup | Designer | M7 |

---

## 9. Asset QA checklist

- [ ] File opens and is not corrupt.
- [ ] Correct dimensions and aspect.
- [ ] No text or watermark.
- [ ] Matches the palette.
- [ ] Matches the Lank visual lock (if applicable).
- [ ] No gore or moderation risk.
- [ ] Alt text written for the gallery.
- [ ] Use and owner recorded in this manifest.
- [ ] Licence recorded (if third-party).
- [ ] Optimised file size (< 2 MB for concept art).
