# HOLLOWDEEP — Assets

This folder holds the visual package: 39 concept images, 3 branding files, and the monster design control.

- **Gallery:** `GALLERY.md` — every image with a caption and use.
- **Manifest:** `../docs/14_ASSET_MANIFEST.md` — size, status, production queue.
- **Art direction:** `../docs/05_ART_DIRECTION.md`.
- **Monster bible:** `../docs/02_MONSTER_THE_LANK.md`.

---

## 1. What these images are

- **Look target, not realism.** The set is stylised 3D horror in the spirit of Pressure: chunky mid-poly shapes, painted grunge textures, crisp bevels, thick fog, near-black frames. The palette is cold blue-black with one saturated accent per shot. They are not photographs and not film stills.
- **Every room frame stages a presence.** A pale hand, a figure with its back turned, a black hand over a cabinet, or the Lank itself. An empty room is a corridor with better walls.
- **Environment, room, entity and prop images:** AI-assisted look targets. They show shape language, material read and light direction. They are not screenshots from a finished build.
- **The Lank:** stylised studies of the project owner's sketch. The lock files are the in-game silhouette, the socket and mouth macros, the design sheet and the scale sheet. They are not a new design. The written lock is `../docs/02_MONSTER_THE_LANK.md`.

All of them are **look targets**. They are not in-game screenshots, final textures, or shipping assets.

Use them to:

- Brief a 3D artist.
- Build a lighting or material test.
- Plan a thumbnail, trailer or store page.
- Compare a model against the design lock.

Do not:

- Ship them as flat decals or textures without an art review.
- Claim they are screenshots.
- Use them in paid ads without checking platform policy.
- Trace or copy another game's art.

---

## 2. Provenance

| Item | Detail |
|---|---|
| Project | HOLLOWDEEP (repository: BobGame) |
| Date | 12 December 2026 |
| Look | Stylised 3D game art in the spirit of Pressure; blue-black base, one practical light, one saturated accent, thick fog |
| Environment art | AI-assisted game concept art, graded to one look with a shared colour and bloom pass |
| Monster source | A sketch supplied by the project owner in chat |
| Monster art | Stylised studies of that sketch: silhouette, socket and mouth macros, design sheet, scale sheet |
| Board type | Michroma and IBM Plex Mono (SIL Open Font License) |
| Original upload | Still not available as a file in the workspace |
| Licence | All rights reserved (see `../LICENSE`) |

### The original sketch

The owner supplied a black-and-white creature sheet in chat. It was not exposed as a downloadable file to the workspace. The five lock panels are studies of the visible design, not copies of the file.

**Action:** put the original scan in `monster/original-upload/` when available. Keep the filename `the-lank-original.png` or `.jpg`. Do not overwrite it. Update the manifest. The original is the highest authority; when it is added, it replaces the study panels one for one.

The locked design rules are in `../docs/02_MONSTER_THE_LANK.md`. If an image disagrees with the rules, the rules win.

---

## 3. AI disclosure

- These are AI-assisted concept images, directed and selected by the project team.
- The Lank panels are studies of the owner's sketch, not a new creature.
- They are labelled as concept art, not gameplay.
- Final game assets should be modelled and textured by a human artist, using these images as reference.
- Check the platform's AI content policy before uploading any image as a Roblox decal or store asset.
- Keep this provenance note with the files.

---

## 4. Folder map

```text
assets/
├── monster/          The Lank: silhouette, socket, mouth, design sheet, scale; original-upload/
├── entities/         Drowned, Bellkeeper, Choir, Silt Fry, Bloom (look targets)
├── keyart/           Cover, hero wide, Roblox thumbnail
├── lobby/            Concrete bunker hub, board, shop, lift, exterior
├── rooms/            15 room look targets
├── props/            Lamp, suit, breaker, resin, flare
├── lore/             Field Notes wall
└── branding/         Logo, social preview, 512×512 Roblox icon
```

---

## 5. Naming and sizes

- Lowercase and hyphenated: `lank-silhouette.jpg`.
- Group by use, not engine.
- No spaces, no dates, no "final-final".
- New versions: `lank-silhouette-v2.jpg`; keep the approved file until the new one is signed off.
- Concept art: 1392×752 landscape, or 832×1248 portrait for the Lank.
- Detail panels: 600×750.
- Design board: 1800×1200. Scale board: 1400×1150.
- Key art: cover 832×1248, hero 1600×900, thumbnail 1392×752 (1920×1080 final is a production task).
- Roblox icon: 512×512. Social preview: 1280×640.

---

## 6. How to add an image

1. Put the file in the correct folder.
2. Add a row to `../docs/14_ASSET_MANIFEST.md`.
3. Add a caption and embed to `GALLERY.md`.
4. Write alt text.
5. Record the source and licence in `third_party/LICENSES.md` if it is not original.
6. Check it against the art direction and the Lank visual lock.
7. Compress to under 2 MB for concept art.

---

## 7. Third-party assets

No third-party images are included. The board type uses Michroma and IBM Plex Mono, both under the SIL Open Font License. If you add more:

- Create `third_party/LICENSES.md`.
- Record the author, source URL, licence, and date.
- Keep the licence text with the file.
- Do not use "found on Google" images.
- Do not use Roblox free models in the Roblox build without a licence check.

---

## 8. Branding files

- `branding/social-preview.jpg` — 1280×640, GitHub and social share.
- `branding/roblox-icon.jpg` — 512×512, Roblox icon.
- `branding/logo.svg` — vector funnel-head mark and wordmark, set in Michroma with a system fallback. Outline the type before final use.

---

## 9. Current gaps

- Original monster sketch (owner upload).
- Lank back view and three-quarter turnaround.
- Final 3D models and textures.
- Game logo lockup.
- 1920×1080 thumbnails and press shots.
- UI icons and HUD mockup.
- Marn character sheet.
- Audio files.

These are production tasks in `../docs/15_BACKLOG.md`.
