# browser_visond, cowbird

The spikes of a cowbird recording (116 units, 28,677,819 spikes, 3.00 hours, in 3 tracks of
48, 51, 17 units) drawn as a raster and played as music in the browser, with the recording's own
audio and its spectrogram above them. It is the ViSoND midimatrix (https://github.com/Smear-Lab/ViSoND)
played note for note by a SoundFont player.

**Open it:** https://mattsmear.github.io/browser_visond_cowbird/ in Chrome (the only browser tried). The first load downloads about 130 MB
(the spikes and the audio's summary); more arrives as you zoom, and the first Play downloads the
instrument file (148 MB).

## What is on the page

From the top: the audio (its samples as a line and a band, silent); its spectrogram (0 to 15 kHz, up the
lane, in the colors of `ropa`, white where it is quiet); and the units (one row per unit, a colored strip
for its track). Each unit's colors run from its own 5th percentile firing rate (lightest) to its 95th (darkest).

- Zoom time with the mouse wheel; pan by dragging; click a spot to read it. **Help** lists the rest.
- **Play** scrolls the picture and plays a note for each spike. **Speed** sets how fast, compared with real time.
- **Show**: the whole recording, or only its song bouts: for each marked song, 2 s before its start to 2 s after
  it, with a white gap between bouts; the time axis counts within each bout, and the units are sorted by similarity
  worked out from the bouts alone (`data/bouts/`).
- **Sound settings**: **Song** plays the recording's own sound with the picture (at the Speed chosen, so slower
  is lower in pitch), and **Spike notes** switches the notes of the spikes off. Also volume, scale, key, how many
  notes the units share, an instrument for each track, and how long the notes ring.

## What is here

- `index.html` and the `.js` files: the viewer from SteinmetzLab/rasterViewer
  (https://github.com/SteinmetzLab/rasterViewer, forked at https://github.com/MattSmear/rasterViewer
  with its author's blessing), changed to draw and play ViSoND data. That repository has no license file.
- `data/`: the session. The spikes are packed (`spikes_*.gz.NN`, `manifest.json`); the audio's summary
  (`audio_blocks.bin.partN`); the spectrogram (`spec/l0` to `spec/l4`, files of 4,096 frames of 129 bytes);
  the audio's samples as FLAC files, 131,072 samples each (`audio/a<number>.flac`, lossless).
  The audio's samples are in `data/audio/`.
- `soundfont/`: **FluidR3_GM** by Frank Wen, MIT license (`soundfont/FluidR3_GM-copyright.txt`), in
  4 parts of at most 40 MB; the page joins them and checks the length and the SHA-256 (`74594e8f4250680adf590507a306655a299935343583256f3b722c48a1bc1cb0`).
- `vendor/`: the player, copied unchanged from npm: spessasynth_lib and spessasynth_core
  (Apache-2.0), stb-vorbis (Apache-2.0), fflate (MIT). The Save menu writes video with mediabunny (MPL-2.0), unchanged too.
  Versions and checksums: `vendor/SOURCES.txt`.

No license has been chosen yet for the changes made in this repository.

## Drum sounds

The drum sounds are samples of a real Roland TR-808 Rhythm Composer: *Roland TR-808 Rhythm Composer Sound Sample Set 1.0.0* (1994) by
Michael Fischer (Technopolis), 116 sounds recorded from the machine, 16 bits, 44.1 kHz. They are in the TidalCycles repository
https://github.com/tidalcycles/sounds-tr808-fischer, whose LICENSE file is CC0 1.0. `data/drum_samples.sf2` holds them; the page's **Sound settings** offers them under Drums.
