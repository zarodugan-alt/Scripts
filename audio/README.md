# Audio — Episode 02

Two complete takes of the same spoken script. Both cover all eleven scenes: narration plus the dialogue of Sam, the Signal, the Spark and the Echo, performed by a single narrator. Neither includes the optional end-screen CTA, and neither includes the professional-support line's absence — that line **is** in both, at the end of Scene 09.

## Take comparison

| | **B — young, comic** (current primary) | **A — warmer, older** (alternate) |
|---|---|---|
| File | `Video-02-voiceover.mp3` | `alternates/Video-02-voiceover-narrator-a.mp3` |
| Length | **12:27.9** | 10:47.1 |
| Pace | ~132 words per minute overall; ~151 wpm of actual speech with 94 s of paragraph pauses | ~152 words per minute |
| Loudness | −18.2 LUFS, peak −2.3 dBFS | −18.5 LUFS, peak −0.8 dBFS |
| Format | MP3, mono, 44.1 kHz, 128 kbps, 12 MB | MP3, mono, 44.1 kHz, 128 kbps, 9.9 MB |
| Fits the recording map? | 12:28 of speech + 79 s of holds ≈ **13:47** finished — inside the 12–14 window, at the slower end | 10:47 + 79 s ≈ **12:05** finished |
| Character | Younger, lighter delivery; the jokes land with a smile rather than a wink. Suits the stick-figure register. | Steadier and more documentary; the reflective passages sit slightly better. |

Deleting either file is safe; both are self-contained.

## Why the two takes differ in length

Same words, same eight-part split, same splice settings. The comic read simply leaves more air around paragraphs — 94 seconds of silence across the track, averaging under a second per paragraph. That air helps the jokes and slightly flattens the forward pull of the longer explanations.

If you want the comic voice at the older take's length, add a modest tempo lift at the edit stage rather than re-recording:

```
ffmpeg -i Video-02-voiceover.mp3 -filter:a "atempo=1.08" -c:a libmp3lame -b:a 128k -ac 1 out.mp3
```

That lands near 143 words per minute and 11:33 without changing pitch. Above about 1.12 the delivery starts to sound rushed.

## Assembly map — take B (current file)

Eight parts, spliced with 450 ms of silence, 20 ms fades at every cut and a 600 ms tail. Use this table to align picture or to re-cut one section.

| Part | In | Out | Covers |
|---|---|---|---|
| 01 | 00:00.00 | 01:40.47 | Scenes 01–02 |
| 02 | 01:40.92 | 03:20.75 | Scenes 03–04 |
| 03 | 03:21.20 | 05:07.22 | End of Scene 04, signals and sparks |
| 04 | 05:07.67 | 06:39.66 | Echoes, distraction, the red door |
| 05 | 06:40.11 | 07:57.16 | Scene 07, the midnight conversation |
| 06 | 07:57.61 | 08:56.84 | Scene 08, the thought beneath the thought |
| 07 | 08:57.29 | 10:44.27 | Scene 09, notice and name |
| 08 | 10:44.72 | 12:27.32 | Scene 09 close, Scenes 10–11 |

## Assembly map — take A (alternate)

| Part | In | Out | Covers |
|---|---|---|---|
| 01 | 00:00.00 | 01:24.46 | Scenes 01–02 |
| 02 | 01:24.91 | 02:49.31 | Scenes 03–04 |
| 03 | 02:49.76 | 04:22.12 | End of Scene 04, signals and sparks |
| 04 | 04:22.57 | 05:47.21 | Echoes, distraction, the red door |
| 05 | 05:47.66 | 06:51.35 | Scene 07, the midnight conversation |
| 06 | 06:51.80 | 07:42.80 | Scene 08, the thought beneath the thought |
| 07 | 07:43.25 | 09:14.96 | Scene 09, notice and name |
| 08 | 09:15.41 | 10:46.50 | Scene 09 close, Scenes 10–11 |

## How both were produced

1. Narration extracted from the script's NARRATION blocks only, paragraph structure preserved.
2. Text split at paragraph boundaries into eight parts, each under the 1,500-character call limit, with no cut inside a sentence.
3. Each part synthesised with one voice, the same voice for every part of that take.
4. Parts concatenated in Python with 450 ms gaps and 20 ms edge fades to prevent clicks, then loudness-normalised with FFmpeg's `loudnorm` (−17.5 LUFS target, −2.5 dBTP) and encoded to MP3 at 128 kbps mono.

To regenerate after a script change, re-extract the NARRATION blocks, re-split at paragraph boundaries, and repeat the same splice settings so the maps above stay usable.

## Notes before publishing

- AI-generated narration. Follow the platform's synthetic-media disclosure rules if the voice is presented as a person.
- Check pronunciations of “2:17”, “11:48”, “Maya” and “rather my point”; regenerate a single part if one misreads, using the map above to keep the join in the same place.
- If a section is re-recorded later, use the same voice or the join will be audible.
- Both takes are mono, so they will sit centred; add a touch of room reverb if you want them to sound less dry against hand-drawn backgrounds.
