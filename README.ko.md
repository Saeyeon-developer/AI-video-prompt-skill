# AI 영상 제작 통합 스킬 공간

> [!IMPORTANT]
> 이제 바이트댄스(seed 모델), 알리바바(Wan 모델) 등등의 대형 기업들이 제공하는 모델은 출시와 함께 프롬프트 작성 스킬을 공식적으로 제공해주고 있습니다. 앞으로는 새로운 모델이 출시될 때마다 공식으로 제공되는 스킬을 사용하시길 권장합니다.

> [English README](README.md) is the maintained version. This Korean guide may lag behind it.

**GPT Image 2.6 업데이트.** [정지 이미지 스킬](gpt-image-prompt/SKILL.md)에 GPT Image 2.6 프롬프트 가이드를 반영했습니다. Flare와 Sunburst는 OpenAI API에서 지정할 수 있습니다.

영상 제작에 필요한 모델별 영상 프롬프트, 보조 이미지 작업과 로컬 영상 메타데이터 정리를 제공하는 통합 스킬 모음입니다. Git clone 또는 ZIP으로 받은 파일만으로 지침을 사용할 수 있습니다. 실행 도구는 아래의 작업별 요구사항에 따라 별도로 준비합니다.

**AI가 처음 읽을 문서:** [AGENTS.md](AGENTS.md). **어떤 스킬을 쓸지 판단할 진입점:** [ai-video-production](ai-video-production/SKILL.md). 전체 분류와 사용 조건은 [스킬 목록](ai-video-production/references/skill-catalog.md)이 기준입니다.

## 구성

| 단계 | 스킬 | 주요 용도 |
|---|---|---|
| 작업 선택·단계 연결 | [ai-video-production](ai-video-production/SKILL.md) | 영상 프롬프트, 이미지 에셋, 메타데이터 정리 작업을 구분하고 필요한 스킬 선택 |
| 메타데이터 정리 | [video-scrub](video-scrub/SKILL.md) | 로컬 MP4·MOV의 식별 메타데이터 정리와 잔여 정보 검사. 다른 스킬 없이 독립 사용하며 코덱·HDR·자막 제한 확인 |
| 영상 프롬프트 | [sd25-pe](sd25-pe/SKILL.md) | Seedance 2.5의 장면·참조·프리비즈·편집·연장 프롬프트 |
| 영상 프롬프트 | [h3-prompt-writing](h3-prompt-writing/SKILL.md) | MiniMax H3의 텍스트·키프레임·전체 참조 모드와 전용 필드·태그 |
| 영상 프롬프트 | [happywan-pe-en](happywan-pe-en/SKILL.md) | HappyWan(Wan 4.0) 공식 스킬. T2V·다중 참조·키프레임·그리드·화이트박스·오디오 구동·편집·연장·사이 채우기·리믹스 프롬프트 |
| 영상 프롬프트 | [kling-4-prompting](kling-4-prompting/SKILL.md) | Kling 4.5 Preview·4.0·4.0 Flash 모델 선택, 텍스트·첫/끝 프레임·참조·키프레임·대사·자막·기존 영상 편집 프롬프트와 문제 수정 |
| 영상 프롬프트 | [veo3-prompt-writing](veo3-prompt-writing/SKILL.md) | Google Veo 3.1의 텍스트·이미지·첫/끝 프레임·피사체 참조·연장 프롬프트, 대사·음향·타임스탬프 연출과 문제 수정 |
| **정지 이미지** | [gpt-image-prompt](gpt-image-prompt/SKILL.md) | ChatGPT 웹·Codex용 이미지 생성·편집 프롬프트와 GPT Image 2.6 API 설정. 제품 시트·배경·키프레임 준비 |

모든 스킬은 요청 언어와 관계없이 최종 프롬프트를 영어로 작성합니다. 단, 대사와 화면·이미지에 보일 문구는 영어로 번역하지 않고 실제로 들리거나 보일 언어(예: 한국어 대사는 한국어) 그대로 씁니다.

`gpt-image-prompt`는 **동영상 생성 스킬이 아닙니다.** 영상 제작에 쓰일 이미지를 준비할 수 있지만, 이미지를 움직이는 영상으로 만드는 프롬프트는 해당 영상 모델의 스킬을 사용합니다.

## 새 환경에서 시작하기

1. 저장소를 clone하거나 ZIP을 풀고 폴더 구조를 유지합니다. 위 8개 스킬 폴더가 배포 단위입니다. `SKILL.md`만 복사하지 말고 각 폴더 안의 `references/`, `scripts/`, `assets/`, `agents/`도 있는 그대로 유지합니다.
2. 이 폴더를 AI 작업 공간으로 열고 `AGENTS.md`를 읽도록 요청합니다. 다른 작업 공간에서는 **실제 다운로드 위치**의 `AGENTS.md` 경로를 알려줍니다. 예: “`<다운로드한 폴더>/AGENTS.md`를 읽고 첨부 광고의 컷과 대사를 분석해 주세요.” 꺾쇠 부분은 실제 경로로 바꿉니다.
3. 모델이 정해진 프롬프트 요청은 해당 `SKILL.md`로 바로 들어갑니다. 여러 단계를 연결하거나 스킬 선택이 필요하면 `ai-video-production`에서 시작합니다.
4. 아래 표에서 필요한 도구만 준비합니다. 스킬 파일을 다운로드해도 Python, FFmpeg, Node.js가 자동 설치되지는 않습니다.

**Claude Code**는 스킬 폴더를 `~/.claude/skills/`(개인) 또는 프로젝트의 `.claude/skills/` 아래에 **나란히** 두면 발견합니다. 사본을 만들면 갱신이 어긋나므로 Windows에서는 폴더 연결(junction)을 권장합니다. 저장소 루트의 `CLAUDE.md`는 `AGENTS.md`를 불러옵니다. 호출은 `/ai-video-production`처럼 `/<스킬 이름>`이거나 요청 내용에 따른 자동 선택입니다.

```powershell
$repo = 'C:/path/to/video-skill'
$dest = Join-Path $HOME '.claude/skills'
New-Item -ItemType Directory -Force $dest | Out-Null
foreach ($s in 'ai-video-production','sd25-pe','h3-prompt-writing','happywan-pe-en','kling-4-prompting','veo3-prompt-writing','gpt-image-prompt','video-scrub') {
  New-Item -ItemType Junction -Path (Join-Path $dest $s) -Target (Join-Path $repo $s)
}
```

Claude Code는 이미지는 읽지만 영상 재생과 음성 청취는 하지 못합니다. 영상은 FFmpeg로 프레임을 추출해 이미지로 읽고, 음성은 전사본이 없으면 미확인으로 다룹니다. 각 스킬의 `agents/openai.yaml`은 Codex용 메타데이터이며 Claude Code는 무시합니다.

Codex 자동 발견을 사용하려면 8개 스킬 폴더를 프로젝트의 `.agents/skills/` 또는 개인 `~/.agents/skills/` 아래에 **나란히** 복사합니다. 통합 모음 전체를 하나의 스킬 폴더로 중첩하지 않습니다. 설치 후 구조는 다음과 같습니다. [공식 스킬 발견 경로 안내](https://learn.chatgpt.com/docs/build-skills)

```text
.agents/skills/
├── ai-video-production/SKILL.md
├── sd25-pe/SKILL.md
├── h3-prompt-writing/SKILL.md
├── happywan-pe-en/SKILL.md
├── kling-4-prompting/SKILL.md
├── veo3-prompt-writing/SKILL.md
├── gpt-image-prompt/SKILL.md
└── video-scrub/SKILL.md
```

위 트리는 진입점만 표시하며 각 폴더의 보조 파일도 함께 복사해야 합니다. 루트 `README.md`와 `AGENTS.md`는 모음의 사용·관리 안내이므로 대상 프로젝트의 기존 `AGENTS.md`를 덮어쓸 필요가 없습니다. 일부 스킬만 설치할 수도 있지만 라우터만 복사하면 다른 스킬의 기능이 포함되지 않습니다. Seedance 2.5 프롬프트만 쓸 때는 `sd25-pe`만 설치해도 됩니다.

다른 AI 환경에서는 해당 호스트의 스킬 등록 방법을 따르거나 실제 `SKILL.md` 경로를 지정합니다. 상대 링크는 해당 문서 위치를 기준으로 해석합니다. 관리본을 갱신해도 다른 위치의 복사본은 자동 갱신되지 않으므로, 같은 이름의 사본이 중복되지 않게 관리합니다.

**이전 버전에서 올라오는 경우:** `video-ad-analyzer`와 `blender-previs-to-video`는 2026년 12월에 삭제했습니다. 최신 모델은 참고 영상을 직접 관찰할 수 있기 때문입니다. 설치해 두었다면 스킬 폴더에서 해당 연결이나 사본을 지웁니다. 삭제된 폴더로 연결된 링크는 더 이상 동작하지 않으며, 원본은 Git 기록에 남아 있습니다.

## 작업별 실행 도구

| 작업 | 필요한 환경 | 준비·확인 방법 |
|---|---|---|
| 라우팅·모델별 텍스트 프롬프트 | Markdown을 읽는 AI | 생성 SDK·API 키·Python 불필요. 참조 미디어 해석은 호스트의 관찰 기능 필요 |
| 영상 직접 관찰 | 호스트의 영상·이미지·음성 관찰 기능 | 접근 가능한 원본을 제공. 음성 확인이 안 되면 시각 분석을 진행하고 음향은 미확인으로 기록 |
| 영상을 재생하지 못하는 AI를 위한 프레임·오디오 추출 | PATH의 `ffmpeg`·`ffprobe` | `ffmpeg -version`으로 확인 |
| 이미지 설정 검사 | Python 3.11+ 표준 라이브러리 | `gpt-image-prompt/scripts/check_settings.py`의 `--help` 확인 |
| 로컬 영상 메타데이터 정리·검증 | Node.js 18+, PATH의 FFmpeg·ffprobe | `video-scrub`만 독립 사용 가능. npm 패키지·Python·API 키 불필요. [코덱·HDR·자막 및 검증 한계](video-scrub/references/limitations.md) 확인 |

로컬 도구는 저장소 루트에서 다음과 같이 확인할 수 있습니다. 이는 도움말 확인이며 설치나 모델 다운로드를 실행하지 않습니다.

```text
python --version
ffmpeg -version
ffprobe -version
python gpt-image-prompt/scripts/check_settings.py --help
```

## 배포 파일과 외부 자료

`Base*` 원본 자료와 `AUDIT*` 검수 기록은 **Git 배포에 포함되지 않으며 스킬 실행·설치에도 필요하지 않습니다.**

각 스킬의 `references/`는 필요한 단계에서 읽는 작업 지침입니다. 영상·`.blend`·전사·생성 결과는 작업 프로젝트에 두고, 가상환경·모델 캐시는 공용 또는 프로젝트별 외부 위치에서 관리합니다. 개인 환경 설정과 비공개 프로젝트 기록은 저장소에 포함하지 않습니다.

## 스킬 관리

새 스킬을 추가할 때는 [스킬 목록](ai-video-production/references/skill-catalog.md)에 정확한 이름, 용도, 출력 매체와 사용 조건을 먼저 반영합니다. 모델의 상세 문법은 해당 스킬에서 관리하고 통합 안내에 중복 복사하지 않습니다.

## 실행과 출처

다섯 영상 모델 스킬은 프롬프트를 작성하며 생성 서비스나 API를 직접 운영하지 않습니다. 실제 생성·업로드는 사용자의 해당 요청과 이용 가능한 실행 도구에 따릅니다. 이미지 스킬 역시 프롬프트만 요청한 경우 이미지를 생성하지 않습니다.

각 모델 스킬의 `references/sources.md`는 참고 자료와 자체 작성 지침을 구분합니다. 알리바바의 공식 HappyWan 스킬인 `happywan-pe-en`을 제외하면 공급사의 공식 배포판이 아니며, 어느 스킬도 생성 품질을 보증하지 않습니다. 이 저장소는 `happywan-pe-en/SKILL.md`를 제외하고 [Apache License 2.0](LICENSE)을 따르며, `references/sources.md`에 인용된 공급사 가이드와 외부 자료는 각자의 조건을 따릅니다.

`happywan-pe-en`은 [happywan.cn](https://www.happywan.cn/)에 공개된 알리바바(Alibaba)의 공식 HappyWan 프롬프트 스킬에서 자동 업데이트 지시만 제거하고 포함한 것입니다. 이 저장소의 Apache-2.0 라이선스가 적용되지 않으며, 권리는 알리바바에 있고 HappyWan 이용 조건을 따릅니다. 자세한 내용은 [NOTICE](happywan-pe-en/NOTICE)를 참고합니다.

`kling-4-prompting`은 [aedev-tools/kling-4-prompting-skill](https://github.com/aedev-tools/kling-4-prompting-skill)을 바탕으로 하며 이 저장소에서는 Apache-2.0으로 배포합니다. 독립 배포를 위해 스킬 폴더에 라이선스 사본을 두고, 원본의 MIT 저작권·허가 고지는 [NOTICE](kling-4-prompting/NOTICE)에 보존합니다. [출처 문서](kling-4-prompting/references/sources.md)에 원본 리비전과 변경 범위를 기록했으며, 독립 사용 시에도 라이선스·고지와 보조 파일을 함께 유지합니다.

`video-scrub`은 [eternityspring/reelbench-skills](https://github.com/eternityspring/reelbench-skills)의 Apache-2.0 자료를 편입했습니다. [출처 문서](video-scrub/references/sources.md)에 원본 리비전과 변경 범위를 기록했으며 독립 배포를 위해 스킬 폴더에도 라이선스를 포함합니다. 식별 메타데이터 정리는 완전한 익명화나 워터마크 제거를 보장하지 않습니다.

`veo3-prompt-writing`은 Google의 [genmedia-video-editor](https://github.com/GoogleCloudPlatform/genmedia-creative-studio/tree/main/experiments/mcp-genmedia/skills/genmedia-video-editor)의 Veo 생성 지침을 Apache-2.0으로 각색하고 공식 프롬프팅 가이드를 반영했습니다. 생성 서버에 의존하지 않는 프롬프트 작성 스킬이며, [출처 문서](veo3-prompt-writing/references/sources.md)에 원본 리비전·공식 문서·자료 간 차이와 변경 범위를 기록했습니다. 독립 배포 시 라이선스·고지·보조 파일을 함께 유지합니다.
