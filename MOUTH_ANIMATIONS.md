# SayLume Mouth Animations

The app bundles 94 MiniMax-generated sprite sheets:

- 24 English front views: `MouthFront-*`
- 24 English 90-degree side cutaways: `MouthSide-*`
- 23 Mandarin front views: `MouthFrontMandarin-*`
- 23 Mandarin 90-degree side cutaways: `MouthSideMandarin-*`

Every sheet is an eight-frame, `320 x 190` montage assembled into a
`2560 x 190` PNG. Sound, word, sentence, mirror-practice and practice-detail
surfaces all resolve through `LocalMouthAnimationView` in `MouthAnimation.swift`.

## Generation

All source videos were generated locally in ComfyUI `0.39.0` with
MiniMax H3 Turbo:

- Model: `MiniMax-H3/minimax_h3_fl2va_pruned_w6a8.safetensors`
- Turbo LoRA: `MiniMax-H3/minimax_h3_turbo_v4_step600_ema.safetensors`
- Video VAE: `minimax_h3_video_vae_int8_convrot.safetensors`
- Audio VAE: `minimax_h3_audio_vae_fp32.safetensors`
- Output: 226 frames and one synchronized FLAC track per generated group

The frontal source is a realistic adult mouth macro-crop with the eyes outside
the frame. The side source is a fixed 90-degree profile cutaway with visible
teeth, tongue, palate and lips. Prompts require restrained, friendly,
anatomically accurate movement and prohibit exaggerated or uncanny motion.
Reproducible local generation scripts and prompt builders are included under
`Documentation/MouthGeneration`.

### English groups

- A: `moon, pie, boy, fish`
- B: `van, think, this, tea`
- C: `dog, no, lip, red`
- D front: `cat, go, sing, hat`
- D side: `cat, again, sing, hat`
- E: `sun, zoo, shoe, vision`
- F: `chair, judge, water, yes`

Each prompt requests four clear words with about 0.65 seconds of silence
between them. The strict build step requires exactly four separated audio
events, aborts instead of averaging timing when that check fails, and selects
the frames around the requested consonant. A local Whisper Small audit
confirmed that every expected target word appears in all 12 English source
groups. Side D uses the intervocalic `/g/` in `again`, avoiding an exaggerated
protruding-tongue result from the model.

Two side groups originally acquired unwanted on-screen captions. Side B was
regenerated with a no-text prompt. In side D, captions were isolated to the
empty background left of the face and removed with a mask-and-inpaint cleanup,
without altering the mouth, teeth or tongue.

### Mandarin groups

Mandarin uses exact pinyin initials rather than approximating `j/q/x` as
English `sh` or `z/c` as English `s`.

- Front 1: `b, p, m, f, d, t, n, l`
- Front 2: `g, k, h, j, q, x, zh, ch`
- Front 3: `sh, r, z, c, s, y, w`
- Side A: `b, p, m, f`
- Side B: `d, t, n, l`
- Side C: `g, k, h, j, q, x, zh, ch`
- Side D: `sh, r, z, c`
- Side E: `s, y, w`

The Mandarin prompts use the neutral-vowel carrier syllables `bō, pō, mō,
fō, dē, tē, nē, lē, gē, kē, hē, jī, qī, xī, zhī, chī, shī, rī, zī, cī,
sī, yī, wū`. The source voice, lips, jaw, tongue and teeth are generated
together. Every retained source group has an auditable speech-span count.

Some Mandarin retroflex/palatal generations protruded the tongue unnaturally
outside the lips. For `g, k, h, j, q, x, zh, ch`, the clean eight-sound
MiniMax group is retained. For `sh, r, z`, clean MiniMax mouth motion is
retained rather than using a visually unacceptable regenerated version.
No static drawing or SVG is substituted.

## Runtime routing

- English content uses the `MouthFront-*` and `MouthSide-*` assets.
- Chinese content uses the `MouthFrontMandarin-*` and `MouthSideMandarin-*`
  assets.
- `LanguageDatabase.json` v2 maps all 944 Chinese and English sounds, words and
  sentences to an available generated mouth symbol. No database entry is mapped
  to a missing asset.

Validation requires 94 distinct sprite sheets, all at `2560 x 190`, with no
duplicate hashes and no missing Mandarin or English focus assets.

## Provenance audit

The final v17 audit maps all 94 assets back through 21 MiniMax H3 source
groups. It checks every retained asset frame against every frame in its
declared raw group, excluding the decorative side background from the image
difference. All 94 assets passed with a worst mouth-region mean absolute
difference of `2.414` on an 8-bit image scale. The ComfyUI PNG metadata for
every source group references the MiniMax H3 UNET and MiniMax H3 Turbo LoRA.
There are no HTML, SVG, GIF, WebP, MP4 or MOV mouth assets in the project.

Machine-readable results are in
`Documentation/MiniMaxProvenanceAudit.json` (frame-by-frame source indices,
MAE and correlation) and `Documentation/AssetProvenanceAudit.json` (raw-group
metadata and match summary).

This Windows environment cannot run `xcodebuild`, sign the app, or verify
playback on a physical iPhone. Those checks still need Xcode on macOS.
