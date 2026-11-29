---
name: mukbang-asmr-audio-polish
description: Gently polish exported mukbang or food ASMR audio while preserving crunchy, chewy, crisp, and wet food textures. Use after VLLO editing when asked to improve eating sounds, reduce room noise, even out volume, or avoid peaks.
---

# Mukbang ASMR Audio Polish

## Goal
Improve an already edited export while keeping food sounds natural. Keep an untouched source and write a separate output.

## Workflow
1. Inspect audio stream, channels, duration, sample rate, loudness, and true peak using available media tools.
2. Listen to quiet, loud, crunchy, chewy, and room-tone sections where playback is available. Distinguish steady background noise from eating texture.
3. Make the smallest useful change: modest gain or gentle leveling; conservative limiting; very light noise reduction only after confirming it does not erase chew/crunch transients. Use EQ only for an identified issue.
4. Render to a new file, preserving video, sync, channel layout, and quality as practical.
5. Re-measure and listen to the same sections. Report changes, measurements, tradeoffs, and checks not performed. Measurements alone cannot prove texture preservation.

## Guardrails
- Chewing, crunch, crackle, slurp, and bite transients are desired content, not noise.
- Never blindly apply voice isolation, aggressive denoising, gating, de-essing, or heavy compression.
- Do not force a platform LUFS target unless requested. Do not overwrite the source or change picture edits.
- If noise overlaps food sounds, preserve texture and disclose remaining noise.

## Basis
Custom mukbang adaptation. Borrows measured-output, preserve-original, verify-after-render practices from [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) (MIT; its full skill requires its own scripts/references and is not copied). [Nemock audio-cleanup-skill](https://github.com/nemock/audio-cleanup-skill) was inspected but not selected because general cleanup needs food-texture-specific safeguards.
