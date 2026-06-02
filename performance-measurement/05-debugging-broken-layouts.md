# 종합 — 깨지는 레이아웃을 알고리즘으로 진단

---

## 🎯 핵심 질문

- "왜 가운데 정렬이 안 되는가" 의 *진단 순서*는?
- "왜 안 늘어나는가" / "왜 안 줄어드는가" 의 진단 체크리스트?
- "왜 z-index가 안 먹는가" 의 *조상 추적* 절차?
- 알고리즘으로 *역추적*하는 사고법 — 결과부터 원인까지
- 디자인 시스템 내 *재발 방지* 컨벤션은?

---

## 🔍 왜 이게 존재하는가

```
"이상하다"에서 "이건 ___ 알고리즘 때문이다"로 가는 사고법
→ 추측·시행착오 대신 *원리에서 출발*
→ 같은 문제가 다른 모습으로 나타나도 즉시 진단
```

전 챕터(Ch1~7)에서 *조각조각* 다룬 알고리즘을 *진단 흐름*으로 합치는 마지막 장.

---

## 😱 흔한 오해

### 오해 1: "시행착오로 고치는 게 빠르다"

작은 문제는 그럴 수 있지만, *같은 함정이 반복*되면 누적 시간이 폭증. 원리로 진단하면 *처음 한 번*에 끝.

### 오해 2: "DevTools 안 보고 코드만 봐도 된다"

코드는 *작성 의도*, DevTools는 *실제 결과*. 둘 사이의 *간격*이 함정의 정체. 항상 measured value 확인.

### 오해 3: "함정마다 별개의 해법이 있다"

대부분의 함정이 *5~6개의 알고리즘*(캐스케이드, BFC, Flex 분배, Grid 사이징, Stacking Context, render pipeline)으로 환원됨. 원리를 알면 *함정 종류와 무관하게* 진단 가능.

---

## ✨ 올바른 이해

### 시나리오 1: 가운데 정렬이 안 됨

```
1. 어떤 종류? (가로 / 세로 / 둘 다)
2. 부모의 display는? (block / flex / grid)
3. 자식의 width/height는 명시? 또는 콘텐츠 기반?

결정 트리:
  flex 컨테이너:
    □ justify-content / align-items 둘 다 설정?
    □ flex-direction에 따라 main/cross 축이 바뀜
    □ 자식 flex: 1이면 *공간을 다 먹어* justify 무의미
  grid 컨테이너:
    □ place-items: center 한 줄로 가능
    □ 트랙이 fr로 채우면 justify-content 무의미
  block 컨테이너 + 자식 block:
    □ margin-inline: auto + width 명시
    □ 세로 가운데는 flex/grid로 변환
  absolute 자식:
    □ inset: 0 + margin: auto (width/height 명시)
    □ top: 50%; left: 50%; translate: -50% -50%; (모던)
```

### 시나리오 2: 안 늘어남 / 안 줄어듦

```
Flex item:
  □ flex-grow: 0이면 안 늘어남 → flex: 1
  □ flex-shrink: 0이면 안 줄어듦
  □ min-width: auto (기본)가 콘텐츠 최소 보호 → min-width: 0
  □ basis가 auto면 콘텐츠 기반 → basis: 0으로 균등

Grid item:
  □ 트랙이 fr / fixed / auto 어느 것?
  □ minmax(auto, 1fr) 함정 → minmax(0, 1fr)
  □ 컨테이너 size가 indefinite → fr 0 폴백

일반 block:
  □ width: 100%가 부모 width 참조
  □ height: 100%면 부모 height auto에서 무시
```

### 시나리오 3: z-index가 안 먹음

```
1. 갇혀 있는 stacking context 찾기 (Ch5-04, Ch5-05)
2. DevTools > Computed에서 "stacking" 검색
3. 조상 트리에서 *암묵 SC* 트리거 찾기
   - opacity < 1, transform, filter, will-change
   - position + z-index, isolation: isolate

4. 해법:
   a. 격리 해제 (트리거 속성 제거)
   b. 동일 stacking context로 끌어올림
   c. Top Layer (<dialog> showModal())
```

### 시나리오 4: 박스가 부모를 뚫음

```
□ Flex item + min-width: auto → min-width: 0
□ <img> intrinsic > 부모 → max-width: 100%
□ <pre> 긴 코드 → white-space: pre-wrap, overflow: auto
□ 긴 단어 → word-break, overflow-wrap
□ box-sizing: content-box + padding → border-box
```

### 시나리오 5: margin이 의도와 다름

```
□ 부모-자식 collapse — padding/border/BFC로 차단 (Ch2-04)
□ 인접 형제 collapse — 큰 쪽이 적용
□ Flex/Grid item 간 — collapse 안 함, gap 사용
□ 음수 margin — 의도?
```

---

## 🔬 내부 동작 원리

### 사고법: 결과에서 원인으로

```
"이 박스의 width가 200이 아니다"
  ↓
이 박스는 어떤 FC 안에 있나? (Ch2-02)
  ↓
부모가 Flex면 → flex-grow/shrink/basis (Ch3-02)
부모가 Grid면 → 트랙 사이징 (Ch4-02)
일반 block이면 → width 명시인지 % 인지 (Ch2-01)
  ↓
DevTools Computed로 used value 확인 (Ch7-04)
  ↓
의도와 다르면 어느 알고리즘 단계가 다른지 추적
```

### 함정 → 원인 알고리즘 매핑

```
가운데 안 됨        → FC 종류, 자식 flex, 트랙 분배
안 줄어듦           → min-width: auto, shrink 0, minmax(auto, fr)
부모 뚫음           → min-width: auto, box-sizing
z-index 안 먹음     → stacking context 갇힘
margin 이상         → collapse, BFC, FC 종류
reflow 폭주          → 강제 동기 layout (offsetWidth 루프)
시프트(CLS)         → 이미지 size, 폰트 swap, 동적 콘텐츠
페인트 과다         → 큰 합성 레이어, 매 프레임 paint
```

---

## 💻 실험으로 확인하기

### 진단 도구 활용 요약

```
1. Elements > Computed
   → "실제 used value 확인"

2. Elements > Layout (Grid/Flex 오버레이)
   → "트랙·라인·축 시각화"

3. Elements > 박스 모델 다이어그램
   → "margin/padding/border 픽셀 단위"

4. Rendering > Paint flashing
   → "어디서 페인트?"

5. Rendering > Layout Shift Regions
   → "어디서 점프?"

6. Rendering > Layer borders
   → "어떤 요소가 합성 레이어?"

7. Performance 녹화
   → "어디서 시간 보냄?"
```

### 진단 실험 — "가운데 정렬 안 됨"

```html
<style>
  .a {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
  }
  .a > div { background: lightblue; padding: 20px; }
</style>
<div class="a">
  <div>가운데?</div>
</div>
```

DevTools에서:
1. Layout 패널 > Flex 오버레이 → main/cross 축 시각화
2. height: 100vh의 used value 확인
3. 자식 정렬 위치 측정

---

## ⚡ 성능 임팩트

```
디자인 시스템 컨벤션 (재발 방지)

.component-root {
  box-sizing: border-box;     /* 박스 모델 안전 */
  min-width: 0;               /* Flex 함정 회피 */
  min-height: 0;
  isolation: isolate;          /* 컴포넌트 격리 */
  position: relative;          /* 자식 absolute CB */
  display: flow-root;          /* collapse·BFC 격리 */
  contain: content;            /* 성능 격리 */
}
```

이렇게 두면 *수십 가지 함정이 사전 차단됨*. 디자인 시스템의 *루트 컴포넌트*에 박아두면:
- 카드 단위 격리 → invalidation 범위 축소
- Flex 함정 일관 회피 → 콘텐츠 변화에 강함
- z-index 안전 격리 → 모달·툴팁 안정

성능 이득: 무효화 범위가 *컴포넌트 안으로 제한*되어 페이지 전체 reflow가 *부분 reflow*로 축소.

---

## 🤔 트레이드오프

| 진단 접근 | 장점 | 단점 |
|----------|------|------|
| 시행착오 | 빠른 초기 시도 | 누적 시간 폭증, 같은 함정 반복 |
| 알고리즘 진단 | 한 번에 끝, 응용력 | 학습 곡선 |
| 컨벤션 박아두기 | 함정 사전 차단 | 컨벤션 학습·합의 비용 |
| DevTools 의존 | 정확 | 도구 닫고는 오리지널 코드 추측 |

→ 셋을 *섞어서*. 컨벤션으로 함정 *예방*, DevTools로 *측정*, 알고리즘으로 *진단*.

---

## 📌 핵심 정리

```
진단 사고법
  1. 어떤 FC 안인가 → 알고리즘 결정
  2. 어떤 단계가 의도와 다른가
  3. DevTools로 used value 확인
  4. 원인 알고리즘에 맞는 해결

대표 함정 → 원인
  가운데 안 됨        → 컨테이너 type / 축 / 자식 flex 1
  안 줄어듦           → min-width: auto / shrink 0
  부모 뚫음           → min-width: auto / box-sizing
  z-index 안 먹음     → 부모 SC에 갇힘
  margin 이상         → collapse, BFC, FC

재발 방지 컨벤션
  컴포넌트 루트에 min-width: 0; isolation: isolate;
  position: relative; display: flow-root; contain: content;
```

---

## 🤔 생각해볼 문제

**Q1.** 사용자가 "이 배경이 안 보여요"라고 합니다. 진단 순서는?

> **해설**: (a) DOM에 박스가 존재하는가? `display: none`/`visibility: hidden`/`opacity: 0` 체크. (b) 박스 크기는 0이 아닌가? width/height 확인. (c) 다른 요소가 *위에 덮음*? z-index, stacking context 확인. (d) 부모 `overflow: hidden`으로 잘림? (e) background-image 경로 404?

**Q2.** "왜 카드 행이 균등하지 않은가" 진단은?

> **해설**: 부모가 grid라면 트랙이 fr인지 확인 → `1fr 1fr 1fr`은 콘텐츠 보호로 균등 안 될 수 있음(Ch4-02) → `minmax(0, 1fr)`로 해결. 또는 부모가 flex고 자식이 `flex: 1`이면 콘텐츠 길이가 영향 → `flex: 1 1 0`이라 균등해야 함.

**Q3.** *알고리즘으로 진단*하는 사고법이 학습 곡선이 큰 이유와, 극복법?

> **해설**: 시각/결과에 익숙해진 사고를 *원인 트리*로 옮기는 데 시간 걸림. 극복: (a) 함정 발견 시 *왜* 그런지 *알고리즘으로 설명*해보기. (b) 디자인 시스템 토큰·컨벤션으로 *학습한 함정*을 코드에 박아두기. (c) 팀 *진단 체크리스트* 공유.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-04_DevTools_활용-lightgrey?style=flat-square)](./04-devtools-layout-computed.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![🏁 완주](https://img.shields.io/badge/🏁_완주-README로_돌아가기-yellow?style=flat-square)](../README.md)

</div>
