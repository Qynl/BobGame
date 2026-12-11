# HOLLOWDEEP — Assets

This folder holds the visual package: 36 concept images, 3 branding files, and the monster design control.

- **Gallery:** `GALLERY.md` — every image with a caption and use.
- **Manifest:** `../docs/14_ASSET_MANIFEST.md` — size, status, production queue.
- **Art direction:** `../docs/05_ART_DIRECTION.md`.
- **Monster bible:** `../docs/02_MONSTER_THE_LANK.md`.

---

## 1. What these images are

They are **look targets**. They show the intended silhouette, light, material and mood. They are not in-game screenshots, final textures, or shipping assets.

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
| Date | 11 December 2026 |
| Source | Generated for this project from original art direction |
| Monster source | A sketch supplied by the project owner in chat |
| Original upload | Not available as a file in the workspace |
| Reconstruction | `monster/lank-proportion-guide.png` and `monster/lank-design-board.jpg` |
| Licence | All rights reserved (see `../LICENSE`) |

### The original sketch

The owner supplied a black-and-white creature sheet in chat. It was not exposed as a downloadable file to the workspace. The proportion guide and design board are reconstructions from the visible design, not copies of the file.

**Action:** put the original scan in `monster/original-upload/` when available. Keep the filename `the-lank-original.png` or `.jpg`. Do not overwrite it. Update the manifest.

The locked design rules are in `../docs/02_MONSTER_THE_LANK.md`. If an image disagrees with the rules, the rules win.

---

## 3. AI disclosure

- These are AI-assisted concept images, directed and selected by the project team.
- They are labelled as concept art, not gameplay.
- Final game assets should be modelled and textured by a human artist, using these images as reference.
- Check the platform's AI content policy before uploading any image as a Roblox decal or store asset.
- Keep this provenance note with the files.

---

## 4. Folder map

```text
assets/
├── monster/          The Lank: full body, face, listen, ceiling, board, guide, scale
├── entities/         Drowned, Bellkeeper, Choir, Silt Fry, Bloom
├── keyart/           Cover, hero wide, Roblox thumbnail
├── lobby/            Sump House interior, board, shop, lift, exterior
├── rooms/            10 room look targets
├── props/            Lamp, suit, breaker, resin, flare
├── lore/             Field Notes wall
└── branding/         Logo, social preview, 512×512 Roblox icon
```

---

## 5. Naming and sizes

- Lowercase and hyphenated: `lank-fullbody.jpg`.
- Group by use, not engine.
- No spaces, no dates, no "final-final".
- New versions: `lank-fullbody-v2.jpg`; keep the approved file until the new one is signed off.
- Concept art: 1024 px longest edge minimum.
- Roblox icon: 512×512.
- Roblox thumbnail: 1920×1080.
- Steam capsule: 1920×620 plus the required variants.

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

No third-party images are included. If you add any:

- Create `third_party/LICENSES.md`.
- Record the author, source URL, licence, and date.
- Keep the licence text with the file.
- Do not use "found on Google" images.
- Do not use Roblox free models in the Roblox build without a licence check.

---

## 8. Branding files

- `branding/social-preview.jpg` — 1280×640, GitHub and social share.
- `branding/roblox-icon.jpg` — 512×512, Roblox icon.
- `branding/logo.svg` — draft wordmark. Replace the system font before final use.

---

## 9. Current gaps

- Original monster sketch (owner upload).
- Lank turnaround and detail macros.
- Final 3D models and textures.
- Game logo lockup and 512×512 icon.
- 1920×1080 thumbnails and press shots.
- UI icons and HUD mockup.
- Marn character sheet.
- Audio files.

These are production tasks in `../docs/15_BACKLOG.md`.
