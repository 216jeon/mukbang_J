# mukbang_J
# 나의 첫 AI 프로젝트

이 저장소는 ChatGPT와 GitHub 연결을 연습하기 위해 만들었습니다.

유튜브 먹방 제작은 기존 VLLO 편집을 유지하고, AI 스킬로 완성본 검수와 Shorts 한영 캡션을 보조합니다.

## 유튜브 작업 스킬

| 경로 | 용도 | 구분 |
|---|---|---|
| [mukbang-asmr-audio-polish](skills/mukbang-asmr-audio-polish/SKILL.md) | 롱폼 오디오 보정, 바삭·쫀득한 식감 보존 | 맞춤 제작 |
| [mukbang-audio-quality-check](skills/mukbang-audio-quality-check/SKILL.md) | 음량 편차, 피크, 클리핑, 끊김 검사 | 맞춤 제작 |
| [video-render-qc](skills/video-render-qc/SKILL.md) | 검은 화면, 프레임 멈춤, 싱크, 비율, 자막 잘림 등 검사 | 맞춤 제작 |
| [shorts-bilingual-captions](skills/shorts-bilingual-captions/SKILL.md) | 직접 쓴 한국어 유지, 자연스러운 짧은 영어, 한영 배치·검수 | 맞춤 제작 |

맞춤 스킬은 설치 가능한 독립 지침 파일입니다. FFmpeg나 VLLO를 대신하지 않습니다. 실제 측정·재생 도구에 따라 확인 범위를 보고해야 합니다.

## 후보 조사와 선택

GitHub 후보의 실제 스킬 파일을 확인하고 재사용 범위를 구분했습니다.

- **FFmpeg 실행 기반:** [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) — MIT. 미디어 작업과 측정·검증 흐름이 유용하지만 광범위한 자동화 도구라 복사하지 않았습니다. 먹방 오디오에는 식감 보존 기준을 맞춤 추가했습니다.
- **영어 번역 원칙:** [Jwander0820/subtitle-translator-skill](https://github.com/Jwander0820/subtitle-translator-skill) — MIT. 의미 보존, 자연스러운 영어, 용어 일관성, 구조·의미·재생 검수 원칙을 참고했습니다. 원본은 SRT/ASS 및 전사·파일 처리용이므로 복사하지 않았습니다.
- **세로형 캡션 참고:** [vargHQ/skills caption-styles](https://github.com/vargHQ/skills/tree/main/caption-styles) — MIT. 실제 SKILL.md는 단어 단위 타임스탬프와 애니메이션 중심이어서 설치 대상에서 제외하고 안전 영역·가독성 개념만 참고했습니다.
- **검토 후 제외:** [nemock/audio-cleanup-skill](https://github.com/nemock/audio-cleanup-skill). 일반 오디오 정리 방식은 먹는 소리 질감을 지키는 별도 기준이 필요해 채택하지 않았습니다.

## 설치

이 저장소를 Codex 프로젝트로 열어 프로젝트 스킬을 사용하거나, 다른 프로젝트에서 쓸 스킬 폴더를 그 프로젝트의 .agents/skills/ 아래에 복사합니다. 각 스킬은 폴더 안의 SKILL.md를 기준으로 인식됩니다.

```text
.agents/skills/
├── mukbang-asmr-audio-polish/SKILL.md
├── mukbang-audio-quality-check/SKILL.md
├── video-render-qc/SKILL.md
└── shorts-bilingual-captions/SKILL.md
```

## 사용 예시

- “이 롱폼 내보내기에서 먹는 소리를 선명하게 하되 바삭한 질감은 살려서 오디오를 점검해줘.”
- “완성한 먹방 영상의 음량 튐, 클리핑, 검은 화면과 싱크를 확인해줘.”
- “아래 한글 캡션은 그대로 두고 바로 밑에 짧고 자연스러운 영어를 만들어줘. 쇼츠 화면 배치도 검수해줘.”
