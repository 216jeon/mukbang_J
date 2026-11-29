---
name: video-render-qc
description: Inspect a finished YouTube or Shorts render for file integrity, black/frozen frames, stream and duration problems, audio-video sync, aspect ratio, and caption clipping without changing the edit.
---

# Video Render QC

1. Probe duration, streams, dimensions, frame rate, codecs, and audio properties.
2. Compare with the intended format. For Shorts, check requested vertical format (normally 9:16); do not assume a target if none was specified.
3. Scan for decode errors, unexpected black intervals, prolonged frozen frames, missing streams, abrupt endings, and audio/video duration mismatch.
4. Sample frames across the full duration, including opening and ending. If image inspection is available, review black/frozen picture, accidental crops, clipped captions, and visible blur omissions. Metadata alone cannot confirm visual quality.
5. Check loudness/peaks and sync if available; distinguish this from dedicated audio QC.
6. Report pass, warning, or not checked with evidence and timestamps. Do not silently repair or rerender.

Black frames and repeated frames may be intentional; flag them for review. Do not change cuts, captions, blur, framing, or audio without a separate request. Do not claim a full visual review when only sparse samples were inspected.

Custom QC checklist informed by [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) (MIT). That project's broader toolkit is not copied or bundled here.
