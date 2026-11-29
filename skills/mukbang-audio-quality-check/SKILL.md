---
name: mukbang-audio-quality-check
description: Check a finished mukbang export for loudness variation, peaks, clipping, dropouts, and suspicious noise reduction while preserving natural eating sounds.
---

# Mukbang Audio Quality Check

1. Inspect stream, duration, channels, integrated loudness, loudness range where available, and true peak.
2. Scan for clipping, abrupt level changes, missing or very quiet sections, dropouts, unexpected silence, and obvious hum or handling noise.
3. Listen to loud and quiet passages and representative crunchy/chewy bites when playback is available. Check for lost texture or harsh/clipped transients.
4. Compare audio/video duration and sync when picture is present.
5. Return pass, warning, or not checked for each item, with timestamps where possible. Separate measurements from listening judgments.

A numeric warning prompts inspection; it is not an automatic failure. Natural food transients are not defects by themselves. Do not modify the file unless repair is requested. Never claim a listening or sync check that was not performed.

Custom review checklist informed by the verify-and-report workflow in [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) (MIT). It is a QC checklist, not an audio processor.
