---
name: shorts-bilingual-captions
description: Turn user-authored Korean captions for food and mukbang Shorts into concise, natural conversational English and QC a Korean-over-English layout. Keep Korean unchanged; put smaller English immediately underneath.
---

# Shorts Bilingual Captions

## Input
The user's Korean captions are the source of truth. Do not transcribe audio, replace their wording, or invent dialogue. If no timing is supplied, return translated pairs without fabricated timecodes.

## Translation
- Preserve the Korean line exactly, including meaning and tone.
- Write concise, clean English that sounds natural in a global food video. Prefer idiomatic conversation over word-for-word syntax.
- Keep reactions warm but do not add hype, claims, or details absent from Korean.
- Shorten only when meaning remains intact. Keep food names consistent; when no standard English name exists, transliterate or use a brief natural description.
- For ambiguity that changes meaning, flag it outside the captions instead of inventing context.

## Layout
- Korean is primary. Put English immediately below in smaller type.
- Align both lines and use the same display interval. Prefer phrase-level captions over word-by-word animation.
- Keep the bilingual block inside the 9:16 lower safe area, clear of platform UI and key visuals. Check the actual platform template/video rather than relying only on fixed pixel offsets.
- Maintain contrast, readable line breaks, and spacing. Do not make English too small to read.
- For VLLO, provide copy-ready pairs and placement notes; do not claim to have edited the video.

## QC
Check that Korean is unchanged; English is accurate, concise, idiomatic; names and tone are consistent; English fits one line where practical; Korean is above smaller English; both share timing; the block is safe from UI, overlap, clipping, and low contrast.
Report text-only QC separately from on-video layout review. Caption text alone cannot prove visual placement or timing.

## References and adaptation
Custom skill informed by meaning-preserving, natural-translation, terminology, and separate structural/semantic/playback review principles in [Jwander0820/subtitle-translator-skill](https://github.com/Jwander0820/subtitle-translator-skill) (MIT). Its actual skill targets SRT/ASS, audio transcription, and file workflows; it is not copied.
For vertical safe-area and readability ideas, see [vargHQ/skills caption-styles](https://github.com/vargHQ/skills/tree/main/caption-styles) (MIT). Its actual skill requires word timestamps and focuses on animated captions, so it is a reference only. Candidate SKILL.md files were inspected.
