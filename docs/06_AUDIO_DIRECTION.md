# HOLLOWDEEP — Audio Direction

| Field | Value |
|---|---|
| Version | 1.0 |
| Style | Wet industrial ambience, sub-bass dread, no melodic horror |
| Priority | Audio is a gameplay system, not decoration |

---

## 1. Why audio matters

The Lank is blind. The player's main source of information is sound. A player with headphones must be able to tell:

- How far away the Lank is.
- What state it is in (patrol, listen, hunt, grab).
- Which direction the nearest water, pump, and lift are.
- Whether a teammate is in trouble.
- Whether the room is safe or has a hazard.

If the player cannot do these things with their eyes closed, the mix is wrong.

---

## 2. Sound layers

### 2.1 Ambience (always)

| Layer | Sound | Purpose |
|---|---|---|
| Room tone | Low rumble, air, distant water | Space |
| Water | Drips, lapping, pipe flow | Depth, flood state |
| Machine | Pump hum, electrical buzz, fan | Place |
| Weather | Rain on the roof, wind in the shaft | Hub, entrances |
| Structure | Metal creaks, settling, distant collapses | Tension |

Ambience should be **looped and layered**, with random one-shots. No music in the run.

### 2.2 Player

| Action | Sound | Notes |
|---|---|---|
| Footstep (dry) | Boot on grit, soft | 4 variations |
| Footstep (water) | Splash, shallow | 4 variations, louder |
| Footstep (deep) | Slosh, effort | 3 variations |
| Crouch step | Cloth, soft grit | Quiet |
| Sprint | Breath, hard steps | Loud |
| Breath | Slow inhale/exhale | Continuous when not holding |
| Hold breath | Silence, then heartbeat | 8s max |
| Gasp | Sharp inhale | After hold |
| Lamp click | Brass switch | White/red/off |
| Tether clip | Metal carabiner | Clear, 2 variations |
| Tether tug | Cable pulse, low | Teammate ping |
| Flare | Strike, hiss, crackle | Loud, 8s |
| Wrench | Metal clang | Loud |
| Camera | Shutter, flash whine | Distinct |

### 2.3 The Lank

Four layers, mixed by state. See `02_MONSTER_THE_LANK.md`.

1. **Body:** wet rope creak, leather stretch, filament whisper.
2. **Breath:** slow inhale through wet cloth, no exhale.
3. **Voice:** low human hum, one almost-word ("El-").
4. **Impact:** sharp inhale, wet crack, silence.

**Distance model:** the body layer is audible at 40m, the breath at 20m, the voice at 12m, the impact at 5m. The lamp flicker starts at 14m. The player should hear it before they see it.

### 2.4 Hazards

| Hazard | Sound |
|---|---|
| Fry | Tiny clicks, water tick, swarm buzz |
| Bloom | Soft pop, spore hiss |
| Choir | Whispered fragments, a child's hum, a name |
| Drowned | Wet hand on ankle, bubble, drag |
| Silt | Soft suction, squelch |
| Flood rise | Water finding a new path, gurgle |
| Breaker | Electric arc, metal snap |
| Valve | Rusted wheel, water hammer |
| Lift | Cable, motor, cage rattle |

---

## 3. Music

- **No score during a run.** The ambience is the music.
- **Hunt:** a single sub-bass pulse at 40 BPM, no melody. It rises in volume with proximity. It stops when the Lank stops.
- **Hub:** diegetic radio. A local station plays folk, sea shanties, and old jazz. Music must be original or public domain. The radio can be turned off.
- **Menu/pause:** silence, or a low room tone.
- **Ending:** a single sustained cello note, then water.

**Licensing rule:** no commercial tracks. Use original recordings, public-domain performances, or licensed library music with a file in `assets/third_party/`.

---

## 4. Voice

### 4.1 Marn

- Older woman, coastal accent, tired, dry.
- Recorded lines, not text-to-speech.
- 60–80 lines for the vertical slice.
- She talks to the player between runs, not during.

### 4.2 Mr. Pell

- Polite, calm, corporate. Never raises his voice.
- 20–30 radio lines.
- He reads safety notices and death reports.

### 4.3 The Choir

- Fragments of Marn, Pell, and player names, pitch-shifted and layered.
- Must be intelligible enough to unsettle, not enough to give information.
- In Roblox, use a fixed set of pre-recorded whispers with the player's display name inserted as text in the subtitle. Do not record live voice.

### 4.4 The Lank

- No voice actor. Use processed cello, breath, and a low male hum.
- One almost-word: "El-". It is never completed.
- Do not give it a roar.

---

## 5. Implementation

### 5.1 Unity

- `AudioSource` for 2D ambience and UI.
- 3D `AudioSource` on the Lank, lamps, pumps, and doors. Spatial blend 1.0, rolloff logarithmic, max distance 45m.
- Audio zones: trigger volumes set reverb and ambience (corridor, hall, hub).
- Mixer groups: Master, Ambience, SFX, Monster, Voice, UI. Duck ambience by 6 dB when the Lank is within 8m.
- Procedural placeholder audio in the planned build: a low drone, water drip, heartbeat, and lamp click generated with `AudioClip.Create`. This makes the slice playable without audio files.
- Occlusion: raycast from listener to source; low-pass filter when blocked. Prototype can skip occlusion.
- Subtitles: event-driven text for key sounds (LANK LISTENING, WATER RISING, TEAMMATE DOWN).

### 5.2 Roblox

- `SoundService.AmbientReverb = "Cave"` for runs, `"Room"` for the hub.
- `Sound` objects parented to parts for 3D audio. `RollOffMode = InverseTapered`, `RollOffMaxDistance` 100 studs.
- Use `SoundGroup` for Ambience, SFX, Monster, Voice, UI.
- Limit concurrent sounds to 30. Reuse emitters.
- Use `Sound.PlaybackSpeed` variation for footsteps (±5%).
- Occlusion is limited; use volume and low-pass via `EqualizerSoundEffect` on distant sources.
- Audio IDs go in `src/shared/SoundIds.luau`. The planned build ships with empty IDs and a mute-safe fallback.

---

## 6. The sound of the Lank (recipe)

This is the signature. Build it once, use it everywhere.

1. **Base:** a cello sustain, played with heavy rosin, slowed 400%.
2. **Layer:** a wet rope being pulled through a metal ring, recorded close.
3. **Layer:** a human breath, inhaled through a wool scarf, reversed.
4. **Layer:** a sub-bass sine at 38 Hz, sidechained to the breath.
5. **Process:** low-pass at 2 kHz, long reverb (4s), no high end.
6. **Result:** a low, wet, breathing creak that feels like a rope about to break.

**Listen pose:** raise the breath layer by 6 dB, add a 3-second silence before the sub-bass.
**Hunt:** add a fast wet click, 120 BPM, and raise the body layer.
**Grab:** cut all layers except a sharp inhale and the player's heartbeat.

---

## 7. Mix targets

| Bus | Level | Notes |
|---|---|---|
| Master | −14 LUFS integrated | Platform normalisation |
| Ambience | −24 to −18 dB | Never masks cues |
| Player SFX | −18 to −12 dB | Footsteps, breath |
| Monster | −12 to −6 dB | Always audible when close |
| Voice | −16 to −10 dB | Marn, Pell |
| UI | −20 dB | Subtle |
| Music (hub) | −22 dB | Diegetic |

**Dynamic range:** preserve it. Do not compress the life out of the mix. The silence before a grab is the loudest moment.

---

## 8. Accessibility

- Subtitles for all voiced lines and key sound cues.
- Visual indicators for directional sound: a small icon at the screen edge, optional.
- Separate volume sliders: master, ambience, SFX, monster, voice, music.
- Mono audio option.
- "Reduce high frequencies" option for players with sensitivity.
- No audio-only fail states. Every sound cue has a visual counterpart.
- The Choir's whispers are always subtitled with a speaker label ("CHOIR — MARN'S VOICE").

---

## 9. Audio asset list (priority)

### P0 — required for the slice
- [ ] Room tone loop (corridor, hall, hub)
- [ ] Water drip ×6
- [ ] Footstep dry ×4
- [ ] Footstep water ×4
- [ ] Breath loop, hold, gasp
- [ ] Lamp click ×3
- [ ] Tether clip, hum, tug
- [ ] Lank body, breath, listen, hunt, grab, retreat
- [ ] Valve, breaker, lift, flare
- [ ] Heartbeat
- [ ] UI click, objective complete
- [ ] Marn: 12 lines
- [ ] Pell: 6 lines

### P1 — alpha
- [ ] Choir whispers ×12
- [ ] Fry, Bloom, Drowned
- [ ] Ambience variations per room
- [ ] Hub radio tracks ×3
- [ ] Death sting (silence + water)

### P2 — launch
- [ ] Full Marn set (80 lines)
- [ ] Full Pell set (30 lines)
- [ ] Seasonal hub radio
- [ ] Footstep surface variants (metal, wood, silt, deep water)
- [ ] Creature vocalisations ×8
- [ ] Ending cues ×3

---

## 10. Sourcing and licences

| Source | Use | Licence |
|---|---|---|
| Original recording | Best | Owned by project |
| Freesound (CC0) | Drips, metal, water | Keep licence file |
| BBC Sound Effects | Ambience | Check licence per file |
| Sonniss GDC packs | Industrial, water | Royalty-free, keep licence |
| AIVA / generated music | Hub radio | Check commercial terms |
| Public-domain performance | Sea shanties | Keep source proof |

Every third-party file must have an entry in `assets/third_party/LICENSES.md` with source URL, licence, and author. No file without a licence.

---

## 11. Audio QA checklist

- [ ] A blindfolded player can tell patrol, listen, hunt, and grab.
- [ ] The player can find the lift by sound from the final junction.
- [ ] Footsteps change clearly between dry, ankle, and waist water.
- [ ] The lamp click is audible over the pump room.
- [ ] The Lank is never louder than a teammate's voice at the same distance.
- [ ] No sound clips at 0 dB.
- [ ] No audio plays in the pause menu.
- [ ] Subtitles match the audio.
- [ ] Mono mix has no phase issues.
- [ ] Mobile speakers can hear the Lank's breath within 10m.
