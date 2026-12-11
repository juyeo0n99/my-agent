# my-agent · World Unfiltered 뉴스 캡션 에이전트 🌍

인스타그램 카드뉴스 계정 **World Unfiltered**(@world__unfiltered_)의 운영을 돕는 Claude Code 에이전트예요.
미국인이 좋아할 **외국의 독특하고 자극적인 뉴스**(한국 뉴스 제외)를 찾아 **주제 4개를 고르고**, 바로 붙여 넣을 수 있는 **영어 인스타 캡션 4개**를 만들어요.

> 계정 한 줄 소개: *The world news your feed won't show you* 👀

---

## 무엇을 해주나요?

1. **뉴스 찾기**: `/ego`(ego-browser)로 **아래 4곳에서만** 주제를 찾아요.
   - Reddit: r/worldnews, r/nottheonion, r/UpliftingNews, r/interestingasfuck 등
   - Google News: World 섹션
   - Reuters: World
   - BBC: World
2. **주제 4개 고르기**: 모은 후보를 **주제 유형 4가지**로 나눠 하나씩 골라요. 유형은 미국에서 인기 있는 인스타 계정 3곳을 참고해 만들었어요. 이 계정들에서 주제를 가져오지는 않아요.

   | 유형 | 참고 계정 |
   |---|---|
   | 🕵️ 오싹·미스터리 | creepy.fact |
   | 🌍 세계 비교·놀라운 사실 | ultimatefactsmedia |
   | 🔥 바이럴·엔터·동물 | pubity |
   | 🤯 황당·반전 사건 | 세 계정 공통 |

   뉴스는 모두 **영어판·미국판** 사이트에서 찾고, 한국 언론사와 한국에서 일어난 일은 빼요.
3. **사실 확인**: 각 주제를 **독립된 언론사 2곳 이상**에서 확인해요. 통신사 기사를 옮겨 실은 건 1곳으로 쳐요. Reddit은 화제성만 보고 출처로 쓰지 않아요.
4. **캡션 4개 쓰기**: 호기심이 생기고 끝까지 읽고 싶은 영어 캡션을 이모지와 함께 써요.
5. **파일로 저장**: `output/YYYY-MM-DD/captions.md`에 주제, 출처 링크, 캡션, 해시태그, 카드 제목 아이디어를 함께 저장해요.
6. **🌐 번역 보기 버튼**: 캡션마다 버튼이 붙어 있어요. GitHub나 미리보기에서 누르면 **한국어 번역과 영어 원문이 함께** 펼쳐져요.

## 사용법

이 폴더에서 Claude Code를 열고 **`/news`**를 입력하면 돼요.

```
/news
```

`/news`는 **world-unfiltered** 에이전트를 실행해요. 에이전트가 뉴스를 찾고, 캡션을 쓰고, 파일로 저장한 뒤 결과를 확인해서 알려 줘요.
말로 요청해도 돼요: `오늘 뉴스 4개 찾아서 캡션 만들어줘`

요청을 덧붙이는 예시:

```
/news 미스터리 쪽으로만 4개 골라줘
/news 동물 이야기 2개 넣어줘
캡션 2번을 더 짧게 바꿔줘
이번 주에 이미 쓴 주제는 빼고 찾아줘
```

## 결과물 예시

`output/2026-12-11/captions.md` 안에는 주제마다 이런 내용이 들어가요.

```
## 1. Mystery drones over a U.S. air base
- 유형: 🕵️ 오싹·미스터리 · 나라: 영국
- 출처: The Guardian, Financial Times (링크)
- 카드 제목 후보: MYSTERY DRONES SWARMED A U.S. BASE… AND VANISHED

### Caption
Mystery drones swarmed a U.S. air base... and nobody caught them 👀🚨

Imagine you're one of 7,000 people working at RAF Lakenheath ...
(이하 본문)

#worldunfiltered #worldnews #mysterydrones #ufo #uknews

<details>
<summary>🌐 번역 보기 (한국어 · English)</summary>

🇰🇷 한국어
정체불명의 드론 떼가 미군 기지 상공에 나타났는데… 아무도 잡지 못했어요 👀🚨
(이하 번역)

🇺🇸 English
Mystery drones swarmed a U.S. air base... and nobody caught them 👀🚨
(이하 원문)

</details>
```

GitHub에서는 아래처럼 보여요. 직접 눌러 보세요 👇

<details>
<summary>🌐 번역 보기 (한국어 · English)</summary>

**🇰🇷 한국어**

정체불명의 드론 떼가 미군 기지 상공에 나타났는데… 아무도 잡지 못했어요 👀🚨

**🇺🇸 English**

Mystery drones swarmed a U.S. air base... and nobody caught them 👀🚨

</details>

## 캡션 스타일 한눈에 보기

| 부분 | 내용 |
|---|---|
| 첫 줄(후킹) | 결말을 숨긴 한 문장 + 이모지 2개. 예: `...and nobody caught them 👀🚨` |
| 상황 몰입 | "Imagine you're..."처럼 독자를 현장에 데려가요 |
| 짧은 문장 | 한 문단 1~2문장, 쉬운 단어, 숫자로 구체적으로 |
| 반전 | `And it gets stranger 👇` 뒤에 🔹 글머리표 3개 |
| 덤 정보 | `Fun (and kind of creepy) fact:` 같은 한 줄 |
| 질문 | 마지막에 열린 질문으로 댓글 유도 |
| 마무리 | 댓글·스와이프·팔로우 유도, 출처, 필요하면 "Illustration only" 표기 |
| 해시태그 | 최대 5개 (계정 태그 1 + 큰 분야 1 + 주제 2 + 지역 1) |

자세한 규칙은 [CLAUDE.md](CLAUDE.md)에 있어요.

## 폴더 구조

```
my-agent/
├── README.md      ← 이 파일 (사람이 읽는 설명)
├── CLAUDE.md      ← 에이전트가 따르는 작업 규칙
├── .claude/
│   ├── agents/
│   │   └── world-unfiltered.md   ← 뉴스 에디터 에이전트
│   └── skills/
│       └── news/SKILL.md         ← /news 명령
└── output/        ← 날짜별 결과물 (실행하면 생겨요)
    └── YYYY-MM-DD/
        └── captions.md
```

## 필요한 것

- [Claude Code](https://claude.com/claude-code)
- `ego-browser` 스킬 (`/ego`로 뉴스 사이트를 열어요)

## 주의할 점

- 기사 문장을 그대로 베끼지 않고 **직접 요약해서** 써요.
- 확인되지 않은 소문이나 음모론을 사실처럼 쓰지 않아요. 의혹은 "suspected", "nobody knows yet"처럼 의혹이라고 밝혀요.
- 카드 이미지는 기사 사진을 쓰지 않고 새로 만들어요. 실제 사진이 아니면 캡션에 `🎨 Illustration only, not a real photo`를 넣어요.
