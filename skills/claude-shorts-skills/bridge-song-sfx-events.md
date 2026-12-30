# The Bridge That Fell for a Song — SFX event table (index)

Detail for `skills/cartoon-3d-short/templates/audio/cues.md`, which holds the summarized cue sheet. This file indexes the full 358-event SFX table for this short; open one of the detail files below when an exact event time, frame, level, or pan is needed, or to audit a repeated cue (stomp, deck_flex, stroll_step) row by row. Rerunning `mix.py` regenerates the full table into `cues.md`. Every row gives #, time s, frame, cue, what, naive LU, applied LU, mix LUFS, and pan, in that order.

## Level convention

Every EVENT has a naive level (LU vs the voice stem, as the event's max momentary loudness); applied = naive - 6 dB (standard mix rule) + distance/intensity offsets. BEDS are integrated loudness, not reduced. 'mix LUFS' = the event's max momentary loudness in the final mix (voice stem = -15.4 LUFS integrated). Column sounds also get the camera-distance low-pass and more valley reverb.

## ffmpeg ebur128 cross-check

```
Summary:
  Integrated loudness:
    I:         -15.0 LUFS
    Threshold: -25.0 LUFS
  Loudness range:
    LRA:         2.6 LU
    Threshold: -35.0 LUFS
    LRA low:   -16.2 LUFS
    LRA high:  -13.6 LUFS
  True peak:
    Peak:       -1.2 dBFS
```

## Cue index

Counts and time ranges across all 358 events; "file" is the detail file number below holding that cue's exact rows.

| cue | count | time s | file |
|---|---|---|---|
| amb_day (bed, integrated) | 1 | 0.000 | 1 |
| chain_groan_hook | 1 | 0.000 | 1 |
| deck_flex | 56 | 0.000–57.500 | 1, 2 |
| stomp | 78 | 0.000–57.500 | 1, 2 |
| whoosh_cam | 14 | 1.600–65.400 | 1, 2, 3, 4 |
| crowd_murmur | 1 | 4.333 | 1 |
| flash_whoosh | 1 | 4.333 | 1 |
| crowd_cheer | 1 | 7.600 | 1 |
| bounce_first | 1 | 16.000 | 1 |
| chain_groan | 1 | 28.900 | 1 |
| chain_groan_swell | 1 | 29.950 | 1 |
| bolt_strain | 4 | 33.000–34.500 | 2 |
| bolt_tick | 3 | 34.310–34.570 | 2 |
| bolt_snap | 1 | 34.620 | 2 |
| chain_whip | 1 | 34.620 | 2 |
| column_halt | 1 | 34.870 | 2 |
| bolt_land | 2 | 35.550–35.670 | 2 |
| timber_tear | 1 | 35.800 | 2 |
| amb_water (bed, integrated) | 1 | 36.950 | 2 |
| fall_air | 1 | 36.950 | 2 |
| splash_big | 1 | 36.950 | 2 |
| wood_crack | 1 | 36.950 | 2 |
| oofs | 1 | 36.970 | 2 |
| debris | 1 | 37.050 | 2 |
| groans | 3 | 40.420–42.700 | 2 |
| amb_golden (bed, integrated) | 1 | 43.300 | 2 |
| whoosh_xfade | 5 | 43.433–62.100 | 2, 3 |
| sway_creak | 5 | 43.757–46.614 | 2 |
| swing_squeak | 9 | 47.628–53.828 | 2 |
| swing_push | 4 | 48.790–53.440 | 2 |
| amb_bank (bed, integrated) | 1 | 57.700 | 2 |
| hammer_swish | 3 | 59.700–61.600 | 2 |
| hammer | 3 | 59.790–61.690 | 2 |
| amb_town (bed, integrated) | 1 | 61.950 | 2 |
| town_murmur | 1 | 62.000 | 2 |
| stroll_step | 147 | 62.021–67.413 | 3, 4 |

## Detail Files

- `~/workspace/custom-skills/claude-shorts-skills/bridge-song-sfx-events-01-march-bounce-groan.md` — exact rows for events 1–127, 0.000–32.900 s: hook, town, march, bounce, whistle, and chain groan, ending on the camera whip to the anchor bolt. Open with `muse.read` for any exact stomp/deck_flex row or one-off cue in that span.
- `~/workspace/custom-skills/claude-shorts-skills/bridge-song-sfx-events-02-bolt-fall-swing-sign.md` — exact rows for events 128–208, 33.000–62.000 s: bolt strain/ticks/snap, fall and splash, groans, sway, swing, golden march, sign hammering, and town murmur. Open with `muse.read` for any exact row in that span.
- `~/workspace/custom-skills/claude-shorts-skills/bridge-song-sfx-events-03-tourists-stroll-a.md` — exact rows for events 209–299, 62.021–65.390 s: tourist stroll steps, with the rebuilt-bridge crossfade at 62.100 s and camera move at 63.500 s. Open with `muse.read` to audit stroll_step rows in that span.
- `~/workspace/custom-skills/claude-shorts-skills/bridge-song-sfx-events-04-tourists-stroll-ending.md` — exact rows for events 300–358, 65.400–67.413 s: ending camera crane-out and the remaining tourist stroll steps. Open with `muse.read` to audit stroll_step rows in that span.
