# Changelog

## [Unreleased]

## [1.1.1] - 2026-12-19
### Added
- The factory presets are now exposed to the host as programs: DAWs and bridges (e.g. 32to64) can list and select them, and the chosen preset is remembered by the host. Nothing changes inside the plugin's own preset browser.

## [1.1.0] - 2026-11-24
### Added
- Seven new song styles (20 in all): Christmas (sleigh-bell oom-pah, sometimes a carol in 3/4), Gospel, Impressionist (washes held by the pedal),
  Neoclassical (steady sixteenth-note arpeggios), Ambient (rolled pads and floating bells), modern R&B (sparse, laid-back rolled 7th / 9th chords, for ballads) and Pop (driving eighth-note piano chords).
  The Lullaby style (waltz) was already there. New songbook themes; the older themes do not move.
### Removed
- The Slow Tango style (songs saved with the Village style move one place in the list).
### Changed
- Songs flow from one section to the next: the energy eases across section borders (no more cliffs between verse and chorus), the last bar of every section carries a stepwise
  fill into the next chord, the chorus lands with a harder low octave, and the key change of the last chorus is prepared with the dominant of the new key.
- More human: the melody leads the accompaniment by a few milliseconds and every 4-bar phrase swells and releases.
- Songbook version 5: favourites saved before may sound a little different.

## [1.0.0] - 2026-11-22
### Added
- Modal piano engine, no samples: inharmonic string partials, 2-3 detuned strings per note, double decay, hammer spectrum by velocity,
  strike-position comb, dampers, continuous sustain pedal (half pedal), sympathetic resonance, soundboard modes, 32-voice polyphony with click-free voice stealing.
- Six instruments: concert grand, upright, felt piano, honky-tonk, toy piano, celesta.
- Memory macro plus Warmth, Intimacy, Time and Space.
- Layers of life: wood (bench, key action, pedal, dampers), tape (wow / flutter, saturation, dull highs, hiss, dropouts), vinyl (crackle, rumble, needle pop),
  world (rain, wind, fireplace, dawn birds) and five rooms.
- Hands v2: a song composer (intro / verse / chorus / bridge / outro) with functional harmony, developing motifs, hooks, expressive performance and pedalling; 6 styles, 8 scales, any key, 16-128 bars,
  with their own tempo and PLAY button; they never follow the DAW transport; New variation, Random song with locks; export as MIDI or WAV (drag into the DAW or save).
- Classical style: Pachelbel's Canon in D (public domain) with growing variations. Three more styles: Jazz Ballad, Lo-Fi Loop and a Chopin-style Nocturne.
- Sympathetic resonance is subtle and short now (it could sound like an organ with the pedal down); computer-keyboard notes play at mezzo-forte instead of full velocity; candle shadows without banding; the scene no longer shows a static Memory label.
- Random sound generator with section locks.
- One-page interface: room scene, Memory slider, Hands, sound generator and every control.
- GPU shader room: a real 3D ray-marched scene (soft shadows, AO, reflections, volumetric light with dust, rain on glass, candle, film ageing), piano keys that go down with the notes, three quality levels, CPU fallback.
- Wind ambience (replaces the cafe): gusts on three time scales, breathy body, soft whistling, rumble, rustling leaves; the room curtains sway in the scene.
- The distant-audience ambience is gone (voiced murmur sounded organ-like); the cafe is gone too.
- Factory bank curated: 210 presets, each checked for organ-like sustained drones, level-matched and not near-duplicates of each other.
- Browsing presets quickly no longer piles up test chords (the previous chord is released before a new one is struck).
- GPU scene: starts without waiting for a window, a lighter shader tier if the first one fails, safe smoothstep for Intel drivers, status line in Settings and log in Documents/DSK Music/Memoria/gpu-log.txt.
- Film flaws are round, irregular specks instead of squares.
- Shader fix for Intel graphics (a function name clashed with a GLSL built-in: noise3).
- The Hands never follow the DAW transport any more: they play only on the instrument's own PLAY (a loaded plugin is silent until notes arrive). Export the MIDI to use the music in a DAW.
- The test chord when selecting a preset is off by default (Settings); the maximum level of every ambience (rain, wind, fireplace, birds) is half of before.
- Output limiter (ceiling -1 dB) and an overall level about 3 dB lower (default Master -9 dB, factory presets re-levelled).
- Strings view: 88 live strings, hammers, dampers and pedal in the Piano panel.
- Click on the song map to jump to that bar while playing (in a DAW the song is aligned to the host position).
- Composer v3: pre-chorus, hook repeats, bass approach notes, pushed chords, key lift in the last chorus, best-of-six takes by melodic quality.
- Presets: each category has its own signature sound (instrument, brightness, room, character); Tone / Hammer / Body have a much wider effect.
- Video captions: UTF-8 fixed (Spanish accents), English first then Spanish.
- Rain, wind (gusts, whistling, rustling leaves), fireplace and birds ambiences rebuilt and level-capped.
- Room scene (window light, dust, rain, candle) that ages with Memory.
- Rule-based preset generator with offline validation and level matching; 210 factory presets in 10 categories; Surprise me button.
- Long audio export (WAV, FLAC, OGG) with the hands playing; preset import / export.
- MemoriaTool: tests, factory bank, listening material, screenshots, demo video and trailer.
- Bilingual interface (English / Spanish), resizable, A/B, undo / redo, MIDI learn, click-free preset changes.

## Unreleased - sound and songs
- Fix: saturated sound at ff velocities (velocity range narrowed, tape saturation measured at output level, look-ahead limiter instead of a fast clipper).
- Hands: melodies are now hand-written songbook phrases (question/answer, verse/chorus) over chosen progressions; music lint and gain-staging tests added.
- Hands: songbook grown to 20 themes (8 per style, so the same style gives many different songs); repeats are never copies (second verse with anticipations and passing notes), choruses add a counter-melody and a low bass octave, the last chorus is doubled and lifts a tone (now from 32 bars).
- New instruments: Electric Piano (Rhodes-style) and Vibraphone, with 12 new presets (222 in total).
- Hands: songbook expanded to 200 themes (20 hand-written + 180 composed offline from motifs, sequences and cadences, scored and filtered; picked per style by mood), 8 progressions for waltzes and 28 for 4/4. Music lint now checks 30 seeds per style.
- New instruments: Glockenspiel, Music Box and Marimba (each folds the low notes up into its own register), Rhodes tremolo and chorus, vibraphone motor. 10 more presets (232 in total).
- Hands: song form (full song, 8-bar loop, chorus only, short piece) and favourite songs (saved with the songbook version); four new styles (Bossa Nova, Singer-Songwriter, Slow Tango, Village) with their own accompaniment and rhythms; 124 more themes (about 300).
- Scene: hour of the day and season (eased, never a hard cut), a wall clock that follows the light, a soft-focus photograph per preset, curtains / candle / light react to the music (choruses more). Auto keeps the previous look.
- Tools: `scenegrid` renders every hour x season; the shader source lives in `tools/room3d.glsl` (assembled into the C++ literal by `tools/r5.py`), the songbook generator in `tools/gen_book.py`.
