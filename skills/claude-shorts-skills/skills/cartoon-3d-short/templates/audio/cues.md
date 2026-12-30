# The Bridge That Fell for a Song - soundtrack cue sheet

All sound is original: synthesized in numpy/scipy by `sfx_gen.py` / `instruments.py`, placed by `sfx.py` / `music.py`, mixed by `mix.py`. Voice = `voice/voice.wav`, gain only (no EQ, no compression, no pitch). This is this short's generated sheet, not a general SFX rule; rerunning `mix.py` regenerates the full 358-event table into this file.

## Files
- `mix.wav` — final mix, 48 kHz, stereo, 24-bit, 3,240,000 samples = 67.500 s.
- `stem_voice.wav` / `stem_music.wav` / `stem_sfx.wav` — stems at mix gain; they sum to the mix before the master limiter.

## Master loudness (own BS.1770-4 meter)
- Integrated **-15.0 LUFS**, true peak **-1.2 dBTP**, LRA 2.6 LU, max momentary -9.0 LUFS, max short-term -12.5 LUFS. ffmpeg `ebur128` agrees (-15.0 LUFS, -1.2 dBFS peak, LRA 2.6 LU; verbatim block in detail file).
- Stems: voice -15.4 LUFS, music -25.8 LUFS, sfx -29.1 LUFS (voice gain +1.20 dB, same gain on every stem).
- Master limiter (4x oversampled look-ahead, ceiling -1.2 dBTP): max gain reduction 1.45 dB, active (>0.1 dB) on 3.53 % of samples, >0.5 dB on 0.63 %.

## Voice on top: per-section loudness
LUFS integrated per stem at mix gain. bed = music + sfx; margin = voice − bed. Speech median / p10 = median and 10th percentile of the 400 ms momentary margin over windows centred on spoken words. Voice margin is 8.2–18.1 LU in every section (widest in water, where music drops out).

| section (shots) | time s | voice | music | sfx | bed | margin LU | speech median LU | speech p10 LU |
|---|---|---|---|---|---|---|---|---|
| hook (1) | 0.00-4.33 | -15.4 | -25.2 | -28.7 | -23.6 | 8.2 | 8.4 | 0.7 |
| town (2) | 4.33-9.43 | -15.5 | -25.7 | -29.6 | -24.2 | 8.7 | 9.6 | 2.5 |
| march (3) | 9.43-14.80 | -15.8 | -25.9 | -31.2 | -24.8 | 9.0 | 7.5 | 2.4 |
| bounce (4-5) | 14.80-21.43 | -15.4 | -25.6 | -32.0 | -24.7 | 9.2 | 8.7 | 4.6 |
| whistle (6) | 21.43-27.43 | -16.0 | -25.5 | -30.7 | -24.3 | 8.4 | 9.0 | 2.6 |
| groan (7) | 27.43-32.90 | -14.0 | -24.6 | -27.2 | -22.7 | 8.7 | 9.9 | 2.3 |
| snap+fall (8) | 32.90-37.80 | -15.1 | -29.0 | -24.3 | -24.2 | 9.1 | 9.0 | 2.6 |
| water (9-10) | 37.80-43.43 | -15.6 | -59.7 | -33.7 | -33.7 | 18.1 | 17.2 | 12.1 |
| sway (11) | 43.43-47.03 | -15.3 | -27.5 | -35.8 | -26.9 | 11.6 | 11.1 | 7.4 |
| swing (12) | 47.03-54.00 | -15.7 | -27.3 | -36.1 | -26.7 | 11.0 | 10.5 | 5.1 |
| march2 (13) | 54.00-57.83 | -15.2 | -25.7 | -31.8 | -24.8 | 9.6 | 9.8 | 5.9 |
| rule (14) | 57.83-62.10 | -14.3 | -26.5 | -28.7 | -25.0 | 10.7 | 10.3 | 1.1 |
| tourists (15) | 62.10-67.50 | -15.4 | -26.3 | -26.8 | -23.6 | 8.2 | 7.5 | 1.0 |

## Music map (original march, Bb major, 120 bpm: quarter note = footfall)
Music target per section, LU under the voice (after a -3 dB speech duck keyed from words.json): hook -9.5, town -10.5, march -10.0, bounce -10.0, whistle -9.5, tension -10.0, sway -12.0, swing -11.5, march2 -10.5, rule -11.5, tourists -11.0. Applied section gains (dB): hook -7.6, town -3.2, march -6.8, bounce -7.1, whistle -6.0, tension -6.2, sway -7.2, swing -6.5, march2 -4.9, rule -3.4, tourists -7.2, dropout -6.2.

Rides (music only, dB): 3.65-4.30 s -3.0, 26.95-27.36 s -2.0, 32.20-32.77 s -4.0, 61.25-61.98 s -3.0 — so quiet sentence-final words stay on top and the band blooms in the gaps after them. The hook's last two footfalls (3.5, 4.0) are also 3 dB lower in the SFX for '...walking across it.'

| time s | frame | music |
|---|---|---|
| 0.00 | 0 | hook: theme A1-A2 tutti, 7 whistlers, tuba/after-beats/snare; snare fill 3.0-4.3 under 'across it.' |
| 4.33 | 130 | Bb button + light clash exactly on the white flash (frame 130), then the band is gone |
| 5.00 | 150 | story: theme A1-A2 light (glock + fife, tuba on 1/3, horns on 2/4, light snare) |
| 9.00 | 270 | full band: theme A3-A8 (cymbal), boots are the bass drum |
| 15.00 | 450 | tuba switches to bouncing octaves as the bridge starts bouncing |
| 21.00 | 630 | vamp bar, no melody: room for 'Somebody starts whistling' |
| 22.25 | 668 | solo whistler: 3-note pickup D-Eb-F into theme A on 23.0 (in Bb, on the beat) |
| 23.75 | 712 | the column joins the whistling (8 more whistlers by 24.75) |
| 29.22 | 877 | whistlers falter one by one (pitch droops, 29.2-29.7): faces turn nervous |
| 29.50 | 885 | tension: F7 pedal, tuba eighths, snare drive |
| 31.00 | 930 | chromatic climb F7 - F#dim7 - Gm - G#dim7, glock ticking 16ths, snare roll crescendo |
| 33.00 | 990 | DEAD STOP on 'Then,' - music silent through the bolt, the drop and the two-feet-deep joke |
| 43.43 | 1303 | warm return: pad Bb - Eb/Bb - Bb - F7, soft low brass, vibes pendulum on each sway extreme (84 bpm) |
| 47.24 | 1417 | music-box waltz (116 bpm, 3/4): one bar per swing cycle, pizzicato oom-pah-pah |
| 48.79 | 1464 | pushes 48.79 / 50.34 / 51.89 / 53.44 = downbeats (tiny triangle ting), melody climbs each bar |
| 53.62 | 1609 | music-box run up 'higher and higher' into the march |
| 54.00 | 1620 | march returns soft and golden, 6 whistlers, theme A1-A2 |
| 58.85 | 1766 | snare roll pp-mf into the rule |
| 59.79 | 1794 | brass stab Bb + timpani on hammer blow 1 ('rule'), F on blow 2 ('Never'), Bb + cymbal on blow 3 ('step') |
| 62.00 | 1860 | relaxed tourist version: swung, laid-back vibes melody, walking pizzicato bass, brushes |
| 67.00 | 2010 | final Bb chord on 'tourists' (66.72-67.24), rings out, faded to silence at 67.5 |

## SFX events (358 total)
Level convention: every EVENT has a naive level (LU vs the voice stem, as the event's max momentary loudness); applied = naive − 6 dB (standard mix rule) + distance/intensity offsets. BEDS are integrated loudness, not reduced. 'mix LUFS' = the event's max momentary loudness in the final mix (voice stem = -15.4 LUFS integrated). Column sounds also get the camera-distance low-pass and more valley reverb. Frame = time × 30. Exact row for every event is in the detail file.

### Repeated cues (summarized; exact rows in detail file)
| cue | count | time s | naive LU | applied LU | mix LUFS | pan | what varies |
|---|---|---|---|---|---|---|---|
| stroll_step | 147 | 62.021-67.413 | -9 | -25.0 to -20.9 | -41.0 to -36.3 | -0.38 to +0.64 | 24 tourists out of step, own pace each |
| stomp | 78 | 0.000-57.500 | -8 | -27.0 to -11.5 | -42.6 to -26.9 | 0.00 | 74 boots in step; shot, camera distance (3–80 m), intensity ×1.00–1.50 |
| deck_flex | 56 | 0.000-57.500 | -10 | -29.7 to -17.1 | -45.1 to -32.5 | 0.00 | deck whump + plank creak + hangers; bounce amp 0.02–0.54 |
| whoosh_cam | 14 | 1.600-65.400 | -12/-11 | -18.0 to -17.0 | -33.4 to -32.4 | 0.00 | camera moves: push-ins 1.600/2.933/21.433, cuts/swings 9.433/14.800/17.800, crane 23.900/35.400/65.400, low wide 27.433, whip to bolt 32.900, drift 56.167, to sign 59.000, along tourists 63.500 |
| swing_squeak | 9 | 47.628-53.828 | -12 | -25.4 to -18.0 | -40.7 to -33.4 | +0.15 | forward/back, arc grows 6°→50° |
| whoosh_xfade | 5 | 43.433-62.100 | -12 | -18.0 | -33.4 | 0.00 | to golden light 43.433, park 47.033, bridge 54.000, bank 57.833, rebuilt bridge 62.100 |
| sway_creak | 5 | 43.757-46.614 | -12 | -18.0 | -34.8 | ±0.20 alternating | bridge sways by itself (0.7 Hz), creak at each extreme |
| bolt_strain | 4 | 33.000-34.500 | -12 to -9 | -18.0 to -15.0 | -33.4 to -30.4 | -0.15 | bolt jerks with each footfall, close-up, rising |
| swing_push | 4 | 48.790-53.440 | -14 | -20.0 | -35.4 | +0.10 | hands on back + chain jingle, on the waltz downbeats |
| bolt_tick | 3 | 34.310-34.570 | -14 | -20.0 | -35.4 | -0.15 | metal fatigue ticks before the snap |
| groans | 3 | 40.420-42.700 | -12/-18 | -18.0/-24.0 | -39.8 to -33.7 | 0.00 | hurt soldiers in the shallows |
| hammer_swish + hammer | 3+3 | 59.700-61.690 | -20 / -5,-5,-4 | -26.0 / -11.0,-11.0,-10.0 | -41.4 / -26.4,-26.4,-25.4 | +0.30 | sign-nailing blows at 59.790/60.330/61.690, each preceded by a swish |
| bolt_land | 2 | 35.550, 35.670 | -16 | -22.0 | -37.4 | -0.50, +0.10 | bolt halves land on the bank: tink, tink-tink |

### Ambience beds (integrated, not reduced)
| time s | cue | naive/applied LU | mix LUFS | what |
|---|---|---|---|---|
| 0.000 | amb_day | -30.0 | -45.4 | daytime valley air: breeze, river below, sparrows, tower flags (shots 1-8) |
| 36.950 | amb_water | -19.0 | -34.4 | river around the soldiers: flow, babble, lapping, sloshes, drips (shots 9-10) |
| 43.300 | amb_golden | -29.0 | -44.4 | golden-hour calm: soft breeze, blackbird, faint crickets, distant river (shots 11-13) |
| 57.700 | amb_bank | -26.0 | -41.4 | river bank: river close by, breeze, sparrows (shot 14) |
| 61.950 | amb_town | -29.0 | -44.4 | town day air on rebuilt bridge: breeze, sparrows, flags, river (shot 15) |

### One-off cues
| time s | cue | naive LU | applied LU | mix LUFS | pan | what |
|---|---|---|---|---|---|---|
| 0.000 | chain_groan_hook | -10 | -16.0 | -31.4 | -0.30 | chains groaning under the bouncing column (hook) |
| 4.333 | crowd_murmur | -10 | -16.0 | -31.5 | 0.00 | townsfolk both banks, ~22 voices, early hurrahs (shot 2) |
| 4.333 | flash_whoosh | -5 | -11.0 | -26.4 | 0.00 | reverse swell into white flash (frame 130) + soft low whoomp |
| 7.600 | crowd_cheer | -6 | -12.0 | -27.5 | 0.00 | cheer on 'pride of the whole town': hurrahs, kids, applause |
| 16.000 | bounce_first | -10 | -20.0 | -35.4 | 0.00 | first big flex 'boing' + long plank groan; faces react 16.17 |
| 28.900 | chain_groan | -6 | -12.0 | -27.4 | -0.35 | chains groaning, rising in pitch and strength with each footfall (28.9 → snap) |
| 29.950 | chain_groan_swell | -4 | -10.0 | -25.4 | -0.35 | chains groan out loud after 'groaning,' (swells 30.0 + 30.5) |
| 34.620 | bolt_snap | 0 | -6.0 | -21.4 | -0.20 | BOLT SNAPS (loudest event): crack + halves ringing/Doppler + release thunk + chain jolt |
| 34.620 | chain_whip | -4 | -10.0 | -25.4 | -0.40 | snapped backstay whips up: swish + rattle + clank |
| 34.870 | column_halt | -16 | -22.0 | -37.5 | 0.00 | column stops dead: boots scuff and shuffle |
| 35.800 | timber_tear | -6 | -12.0 | -27.4 | +0.10 | near half tears loose: timber creak + splintering, peaks at DROP0 36.35 |
| 36.950 | fall_air | -8 | -14.0 | -29.4 | 0.00 | air rush of falling deck (DROP0 36.35 → DROP1 36.95) |
| 36.950 | splash_big | -2 | -8.0 | -23.4 | 0.00 | BIG SPLASH: thump, slap, water body, bubble cloud, spray raining back (6 sources along the deck) |
| 36.950 | wood_crack | -4 | -10.0 | -25.4 | 0.00 | deck slams water: splintering crack + timber boom |
| 36.970 | oofs | -4 | -10.0 | -25.4 | 0.00 | 74 men landing in two feet of water: a dozen 'oof'/'ugh'/'oh'/'ow' |
| 37.050 | debris | -12 | -18.0 | -33.4 | 0.00 | planks and kit clattering into the shallows |
| 62.000 | town_murmur | -11 | -17.0 | -32.6 | 0.00 | townsfolk chatting on the banks (shot 15) |

## Detail Files
- `~/workspace/custom-skills/claude-shorts-skills/bridge-song-sfx-events.md` — ffmpeg ebur128 block and all 358 SFX event rows (time, frame, cue, description, naive/applied/mix levels, pan). Open with `muse.read` when an exact repeated-cue row (stomp, deck_flex, stroll_step) or any single event's exact level/pan is needed.
