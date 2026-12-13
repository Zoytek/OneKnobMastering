# One-Knob Master

A browser-based mastering tool. Load a stereo mix, turn one knob called **Polish**, compare the result with the original at matched loudness, and export a WAV.

All audio is processed on your device. Nothing is uploaded.

This is a working prototype. It has not been tuned by ear on real music (see [Known limitations](#known-limitations)).

## Quick start

Open `standalone.html` in a desktop browser. It is a single file with no build step and no server. The demo loop loads automatically, so you can try the controls straight away.

1. Click **Load your mix** and choose a file.
2. Turn **Polish**. Drag up or down, use the arrow keys, or double-click for 50.
3. Press **Play**, then switch between **Original** and **Mastered**. Leave **Match loudness when comparing** on so the louder version doesn't sound better by default.
4. Optionally load a **reference track**.
5. Choose 16-bit or 24-bit and click **Export master**.

Fonts load from Google Fonts. Offline, the page falls back to system fonts.

## Controls

| Control | What it does |
|---|---|
| **Polish** (0 to 100) | Sets how far every stage moves. At 0 the audio is untouched. |
| **Gentle / Balanced / Loud** | Sets the loudness ceiling the app aims for at high Polish: about -14, -11 or -9 LUFS. |
| **Match loudness** | Plays both versions at the same loudness for a fair comparison. Affects playback only, never the export. |
| **Reference track** | Steers tone, loudness and compression towards a released song, within the same safety limits. |
| **Bit depth** | 24-bit, or 16-bit with dither. |

## What it does

Processing runs in this order.

| Stage | Behaviour |
|---|---|
| Analysis | Measures loudness, true peak, peak-to-loudness range, five tonal bands and stereo correlation over the whole file. |
| Subsonic filter | High-pass between 10 and 26 Hz, rising with Polish. |
| Tonal EQ | Low shelf (120 Hz), peaks at 300 Hz and 3.5 kHz, high shelf (8 kHz). Trims low build-up, mud and harshness, and lifts dull highs. Each band moves at most 2 dB, and all bands together at most 5 dB. |
| Bass control | Compresses only below 120 Hz, using a Linkwitz-Riley split. |
| Glue compression | 2:1 bus compression, calibrated so loud passages reach about 1.5 to 2 dB of reduction. Reduced for dense mixes. |
| Stereo | Removes side content below 100 Hz (bass goes to mono) and widens highs by up to 1.8 dB, only when there is room and the channels are well correlated. |
| Loudness | Raises level towards the target. The gain is capped so peaks stay controllable and punch is kept. |
| Limiter | Lookahead limiter with a -1.1 dB ceiling. |
| True-peak check | 8x oversampled measurement, with a final trim if needed. Output is designed to stay below -1 dBTP. |

When loudness or compression is held back, the **What changed** panel says so.

## Safety behaviour

- **Polish at 0 bypasses everything, including peak protection.** The export is bit-identical to the source when the bit depth matches.
- With Polish above 0, output is designed to stay below -1 dBTP.
- Dense or already-loud mixes get less compression and less added loudness. The master can come out quieter than the original, and the app tells you when it is more than 1 LU quieter.
- Silent files are passed through untouched.
- Reference matching moves towards the reference. It may not reach it.

## Input and output

- **Input:** anything the browser can decode. WAV is the safest. Mono is treated as dual mono.
- **Limits:** at least 1 second, at most 12 minutes, at most 400 MB, mono or stereo only.
- **Output:** stereo WAV at the input sample rate. 16-bit exports use fixed-seed triangular dither, so repeat exports are identical.
- **Hosted version:** the claude.ai page saves exports as a ZIP containing the WAV, because that viewer only allows certain file types. The standalone file downloads a plain WAV.

## Project layout

| File | Purpose |
|---|---|
| `engine.js` | The DSP engine. No dependencies, and it runs in a Web Worker or Node. |
| `page.html` | The interface. A placeholder in it is replaced with the engine at build time. |
| `build.py` | Builds `one-knob-master.html` (for publishing) and `standalone.html` (for opening from disk). |
| `test.js` | Engine tests in Node. |
| `e2e.py` | Browser tests with Playwright and Chromium. |
| `indep.js` | Cross-checks loudness and true peak against FFmpeg. |
| `prof.js` | Times each processing stage on a 4-minute signal. |

## Build and test

```bash
python3 build.py              # writes one-knob-master.html and standalone.html
node test.js                  # engine tests, prints "failures 0" when all pass
python3 e2e.py                # browser tests (needs Playwright and Chromium)
node indep.js                 # needs ffmpeg on the PATH
```

`e2e.py` creates its own test WAVs (`mix.wav`, `ref.wav`, `bad.wav`) in the project folder.

### What the tests cover

- The loudness meter reads -20.0 LUFS for a -20 dBFS 997 Hz sine, and the true-peak meter catches an inter-sample peak.
- Across 44.1, 48 and 96 kHz, quiet, loud and heavily clipped test signals, and Gentle, Balanced and Loud styles: peaks stay at or below -1 dBTP, compression and EQ stay within their limits, and the output is finite.
- Polish at 0 is an exact null. Bass below 50 Hz is moved towards mono. Silence is handled.
- In the browser: demo loads, a WAV loads and exports, repeat exports are identical, a reference can be added and removed, a bad file gives a clear message, the ZIP is valid, and the phone layout does not scroll sideways.
- Against FFmpeg's EBU R128 meter on four rendered signals, loudness agreed within about 0.05 LU. Peak readings were -1.1 to -1.2 dBTP.

## Known limitations

- **Not tuned by ear.** The tonal targets, tolerances and limits are starting estimates, checked on generated signals only. Compare against your own good mixes before trusting it.
- **Peaks after lossy encoding.** The -1 dBTP guarantee applies to the exported WAV. MP3 or AAC encoding can raise peaks again, and this has not been tested.
- **Speed.** A generated 4-minute track processed in about 10 seconds in Node on the build machine. Browser and device speed will vary, and every knob change reprocesses the whole file.
- **Memory.** Long files use a lot. Both versions are held in memory, so very long or high-sample-rate files may fail on phones.
- **Browser coverage.** Tested in Chromium only. Safari, Firefox and real phones are untested.
- **Compatibility.** Some files the browser cannot decode will need to be converted to WAV first.
- **Prototype scope.** There are no accounts, saved projects or presets.

## Roadmap ideas

- Listening tests with level-matched, blind A/B on a set of approved mixes, then retune.
- Loudness targets in LUFS for specific platforms.
- Reference matching of dynamics beyond the current compression adjustment.
- Mid/side and per-band meters.
- Streaming-codec peak simulation.
