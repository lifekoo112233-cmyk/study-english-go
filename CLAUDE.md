# 영어앱 (Daily News English · 뉴스영어)

> 공개 저장소에 올라가는 파일 — 개인 정보(이름·키·토큰)는 이 문서에 쓰지 않는다.

개인용 영어 듣기·학습 웹앱. 휴대폰(갤럭시, 크롬)과 윈도우 PC에서 같이 쓴다.
- 주소: https://lifekoo112233-cmyk.github.io/study-english-go/ (GitHub Pages, **공개 저장소**)
- 관련 저장소: `lifekoo112233-cmyk/news-data` (비공개, 📰 뉴스읽기 기사 — 그쪽 CLAUDE.md 참고)

## 파일
| 파일 | 내용 |
|---|---|
| `index.html` | 앱 전체(HTML+CSS+JS 한 파일, 약 130KB). 고칠 곳은 거의 다 여기 |
| `sw.js` | 오프라인 캐시(`CACHE = 'dne-shell-vN'`). 화면 파일 구조를 바꾸면 버전 올리기 |
| `manifest.json`, `icon-*.png` | 홈 화면 설치용 |
| `admin.html` | 예전 관리 페이지(지금은 안 씀) |
| `data/` | **앱이 자동으로 쓰는 동기화 데이터 — 손으로 고치지 말 것** |
| `audio/<voice>/<hash>.mp3·.opus` | AI 음성 파일(앱이 자동 업로드) |

### data/ (앱의 GitHub 동기화가 커밋함, 커밋 메시지 `sync …`)
- `data/lessons/YYYY-MM.json` — `{lessons:[{id,date,title,created,updated,sentences:[{en,ko,gr?,wd?}],tv?,newsId?}]}`
  - `tv: {voice, style}` = 이 학습의 AI 음성 목소리 기록(아래 참고)
- `data/vocab/YYYY-MM.json` — 단어장(`k` 소문자 키, `w`, `ko`, `note`, `known`, `del`, `alts`…)
- `data/deleted.json` — 삭제 표시(tombstone), `data/stats.json` — 기기별 날짜별 들은 문장 수
- 병합 규칙: 항목별 `updated`가 큰 쪽이 이김. 삭제는 `del`/deleted.json으로 전파

## 핵심 기능과 정해진 규칙
- **내 학습**: 직접 붙여넣은 기사(Step N). 문장별 재생·반복·구간반복·이어듣기·취침 타이머(15/30/60분)
- **📰 뉴스읽기 탭**: news-data 저장소의 CNN 기사를 토큰으로 읽음. "내 학습에 담기"로 복사 가능. 뉴스 탭 음성은 기본 **기기 음성(무료)**, 설정은 `dne_news_ai`로 내 학습과 따로 기억
- **단어 탭**: 누르면 뜻+발음, 단어장 자동 저장. **두 번 탁탁** 누르면 다른 뜻 후보로 순환(`alts`). ✂ 구간 해석으로 숙어 저장
- **📒 내 단어 표시**: 단어장 단어·숙어를 문장 위에 뜻으로 표시(변형 -s/-ed/-ing 인식), 📋 이 학습 단어 시트(✕로 단어장 삭제)
- **학습 기록**: 메인에 오늘 들은 문장 수·연속 학습일·최근 7일 막대(문장 하나 끝까지 들으면 1)
- **AI(OpenAI, 사용자 키)**: 단어 뜻·구간 해석·문법(「문」 버튼)·다른 뜻. 키는 기기 localStorage(`dne_ai`)에만 — 저장소에 절대 넣지 않음

### AI 음성 (OpenAI `gpt-4o-mini-tts`)
- 목소리 2개만 사용: **여성 `marin` / 남성 `cedar`**, 말투 기본 `news`(뉴스 앵커)
- 문장마다 한 번만 생성 → 기기 IndexedDB(`dne_audio`) + 저장소 `audio/`에 업로드 → 이후 무료 재생
- 파일 키: `voice/cyrb53(model|voice|style|text)`. **배속은 재생 속도만 바꿈(재생성 없음)** — 0.8×/0.5×는 소리가 다소 갈라지는 것을 알고 그대로 쓰기로 함
- **학습별 목소리 기억**: 처음 만든 목소리를 `lesson.tv`에 기록·동기화. 기록이 없으면 이 기기 음성 → 저장소 audio 목록 순으로 추측. 새 학습만 현재 기본 목소리 사용. 한 학습 안에서 목소리 섞지 않기
- 새 음성은 **opus** 저장(기본, 설정에서 mp3 선택 가능). 기존 mp3는 그대로 재생
- 단어 발음은 기본 기기 음성. 설정 "단어도 AI 음성"을 켜면 AI(저장소 업로드 안 함)
- 비용 감각: 기사 1개(10문장) ≈ 30원, 하루 1개면 월 ≈ 1,000원. 비용 문구를 바꿀 때 이 기준 유지
- 용량: mp3 문장당 ≈110KB. Pages 한도 1GB — 700MB 근처면 오래된 음성 정리 기능 검토

### 기기별 설정(localStorage, 동기화 안 됨)
`dne_cfg`(GitHub 토큰·저장소), `dne_ai`(OpenAI 키), `dne_voice`(AI/기기, 성별, 억양, wordAi, fmt), `dne_tts`(말투), `dne_mine`, `dne_wake`, `dne_dev`(기기 id) 등

## 작업 방법
- 수정 후 헤드리스 크로미움(Playwright)으로 화면·동작 확인. OpenAI·GitHub 호출은 가짜 응답으로 테스트(실제 키 없음)
- 실제 소리·화면 꺼짐 재생 등은 사용자가 폰에서 확인하도록 안내
- `data/`, `audio/`는 앱이 계속 커밋하므로 push 전에 반드시 최신으로 받기(충돌 주의)
- 레이아웃: 옵션 행은 `.opt` + 고정폭 라벨(76px) + `.chips` 균등 버튼

## 사용자 선호
- 한국어로, 쉬운 말로 설명. 질문에는 먼저 답하고, 작업은 "작업해줘"를 받고 진행하는 편
- 잘 쓰는 기능을 크게 바꾸는 것보다 하나씩 개선하는 것을 선호. 비용(OpenAI)에 민감 — 유료 기능은 예상 비용을 먼저 보여주기
