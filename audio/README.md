# Audio — Episode 02

## `Video-02-voiceover.mp3`

| Field | Value |
|---|---|
| Content | Full spoken script: narration plus the dialogue of Sam, the Signal, the Spark and the Echo, performed by one narrator |
| Voice | Male narrator, single voice (`voice-01`), same speaker across all eight parts |
| Length | **10:47.1** |
| Format | MP3, mono, 44.1 kHz, 128 kbps CBR, 9.9 MB |
| Loudness | −18.5 LUFS integrated, −0.8 dBFS sample peak (no clipping; raise the gain to taste in the edit) |
| Generated | 28 November 2026 |
| Source | `Video-02-The-Hidden-Life-of-Thoughts-You-Ignore.md` — every NARRATION block, in order |
| Not included | The optional end-screen CTA. Appendix C says to use it only if the runtime needs the seconds |

**What is deliberately in the track:** the plainly delivered professional-support line at the end of Scene 09, and the three quoted character exchanges in Scene 07. The waiting-room receptionist is silent, as in the script.

**What is not in the track:** music, room tone, sound effects, and the silent beats. Those belong to the edit, along with roughly 79 seconds of visual-only time budgeted in the script's recording map. Ten minutes and forty-seven seconds of speech plus those holds gives a finished piece near 12:05.

## Assembly map

The voice track was generated in eight parts (single calls are capped at 1,500 characters) and spliced with 450 ms of silence between parts, 20 ms fades at every cut, and a 600 ms tail. Use this table when aligning picture or when re-cutting a single section.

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

Measured pace is about 152 words per minute across 1,641 words — close to the 150 words per minute the script's recording map assumes, so the per-scene timings there hold with little adjustment.

## How this was produced

1. Narration was extracted from the script's NARRATION blocks only, paragraph structure preserved.
2. Text was split at paragraph boundaries into eight parts, each under the 1,500-character limit, with no cut falling inside a sentence.
3. Each part was synthesised with the same male voice.
4. Parts were concatenated in Python with 450 ms gaps and 20 ms edge fades to prevent clicks, then loudness-normalised with FFmpeg's `loudnorm` (two-stage, −17.5 LUFS target, −2.5 dBTP) and encoded to MP3.

To regenerate after a script change, re-extract the NARRATION blocks, re-split them at paragraph boundaries, and repeat the same splice settings so the mapping above stays usable.

## Notes before publishing

- AI-generated narration. Follow the platform's synthetic-media disclosure rules if the voice is presented as a person.
- Check the pronunciations of “2:17”, “11:48”, “Maya” and the phrase “eleven forty-eight”; regenerate any part that misreads them.
- If a section is re-recorded later, match the same voice or the join will be audible.
- Keep the source script in the repository description or pinned comment if you plan to quote study findings.
