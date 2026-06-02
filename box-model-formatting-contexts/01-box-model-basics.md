# 박스 모델 기초 — content / padding / border / margin과 box-sizing의 진실

---

## 🎯 핵심 질문

- 박스의 4개 영역(content / padding / border / margin)은 각각 어떤 *좌표*를 가리키는가?
- `box-sizing: content-box`와 `border-box`는 width 계산에서 정확히 무엇이 다른가?
- "시각적 박스"와 "레이아웃 박스"는 어떻게 다른가? (transform이 왜 레이아웃을 안 흔드는지)
- margin은 *왜* 박스의 영역이지만 *배경은 없는가*?
- replaced element(`<img>`)의 박스 모델은 일반 박스와 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

CSS의 모든 가시 요소는 *직사각형 박스*입니다. 이 박스가 어디부터 어디까지인지 정확히 정의돼야 다음 박스와의 *간격*, *정렬*, *충돌*을 풀 수 있습니다.

```
┌──────────────────────────────┐ ← margin edge
│ ┌──────────────────────────┐ │ ← border edge
│ │ ┌──────────────────────┐ │ │ ← padding edge
│ │ │                      │ │ │
│ │ │       content        │ │ │
│ │ │                      │ │ │ ← content edge
│ │ └──────────────────────┘ │ │
│ └──────────────────────────┘ │
└──────────────────────────────┘
```

이 4개 *edge*가 사이에 만드는 4개 *영역*이 박스 모델입니다.

---

## 😱 흔한 오해

### 오해 1: "`width: 200px`은 박스의 *바깥쪽* 크기다"

기본값인 `content-box`에서는 **content의 너비**만 200px입니다. padding과 border가 추가로 붙어 *바깥*은 더 커집니다.

```css
.box { width: 200px; padding: 20px; border: 5px solid; }
/* 시각적 너비 = 200 + 20*2 + 5*2 = 250px */
```

### 오해 2: "margin은 박스의 일부다"

margin은 **박스 모델의 영역**이지만 *박스 자체*는 padding edge까지로 보는 게 더 정확합니다. background, border-radius, click 영역은 모두 *border-box*에 속합니다. margin은 *간격*입니다.

### 오해 3: "transform이 박스 크기를 바꾼다"

`transform: scale(2)`는 *시각적* 크기를 바꾸지만 *레이아웃 박스*는 그대로입니다. 다른 요소는 원래 크기를 기준으로 배치됩니다. 이 분리가 Ch5-06(transform이 페인트 단계)의 핵심입니다.

### 오해 4: "border가 음수 margin으로 가려진다"

음수 margin은 *간격*을 줄이지만 다른 박스가 *위에 그려질 수* 있습니다. 가려지는 게 아니라 stacking 순서에 따라 위/아래가 결정됩니다.

---

## ✨ 올바른 이해

### 4 edge, 4 영역

| 영역 | 크기 결정 |
|------|----------|
| content | `width` / `height` (content-box일 때) |
| padding | `padding-*` (반드시 양수) |
| border | `border-*-width` (반드시 양수) |
| margin | `margin-*` (음수 허용) |

### `box-sizing` 두 모드

```
content-box (기본값)
  width = content
  실제 점유 = content + padding + border

border-box (모던 표준)
  width = content + padding + border
  실제 점유 = width (그대로)
```

`box-sizing: border-box`가 *시각 너비 = width* 이라 직관적이라 모던 디자인에서 거의 표준입니다. 보통 reset에 한 줄 박아둡니다.

```css
*, *::before, *::after { box-sizing: border-box; }
```

---

## 🔬 내부 동작 원리

### content-box width 계산

```
specified: width: 200px; padding: 20px; border: 5px solid;

used content width   = 200px
used padding width   = 20 + 20 = 40px
used border width    = 5 + 5 = 10px
used outer width     = 200 + 40 + 10 = 250px  ← 점유 공간

margin은 outer width *밖에* 추가됨 (점유는 안 하지만 간격은 만듦)
```

### border-box width 계산

```
specified: width: 200px; padding: 20px; border: 5px solid;

used outer width     = 200px  ← width 그대로
used border          = 10px
used padding         = 40px
used content width   = 200 - 10 - 40 = 150px
```

content가 음수가 될 만큼 padding+border가 크면, content는 0으로 클램프됩니다.

### percentage 기준

- `padding: 10%`, `margin: 10%` → **포함 블록의 *width***. (height 기준이 아닙니다)
- 그래서 정사각형을 만들 때 `padding-bottom: 100%` 트릭이 가능.
- 다만 modern CSS에서는 `aspect-ratio`로 깔끔하게 해결.

### 시각 박스 vs 레이아웃 박스

```
레이아웃 박스 (Layout box)
  - margin / border / padding / content edge로 정의
  - 다른 요소 배치 기준

시각 박스 (Visual box)
  - transform / filter / opacity 후 화면에 나타나는 모양
  - 다른 요소 배치에 영향 없음

→ transform: translate(100px) 해도 옆 요소는 안 밀림
```

### replaced element (`<img>`, `<video>`, `<iframe>`)

```
intrinsic size를 가짐 (이미지 자체 픽셀 크기)
width/height 미지정 시 intrinsic size 사용
object-fit / object-position으로 content area 안에서 배치
```

---

## 💻 실험으로 확인하기

### 실험 1: box-sizing 차이 직접 보기

```html
<style>
  .a, .b {
    width: 200px; padding: 20px; border: 5px solid red;
    background: lightblue; margin: 10px;
  }
  .a { box-sizing: content-box; }
  .b { box-sizing: border-box; }
</style>
<div class="a">content-box (250px wide visually)</div>
<div class="b">border-box (200px wide visually)</div>
```

DevTools > Elements > 박스 모델 다이어그램에서 각 edge가 다른 색으로 표시되는 걸 볼 수 있습니다.

### 실험 2: 시각 vs 레이아웃 분리

```html
<style>
  .a { width: 100px; height: 100px; background: red; }
  .b { width: 100px; height: 100px; background: blue; transform: scale(2); }
  .c { width: 100px; height: 100px; background: green; }
</style>
<div class="a"></div>
<div class="b"></div>  <!-- 시각적으로 200x200 이지만 레이아웃은 100x100 -->
<div class="c"></div>  <!-- 여전히 b 바로 아래 (밀려나지 않음) -->
```

→ `.b`는 시각적으로 `.c`를 덮지만 `.c`의 위치는 그대로.

### 실험 3: percentage padding 트릭

```html
<style>
  .ratio { width: 50%; padding-bottom: 50%; background: tomato; }
  /* width 50% → 부모의 50% */
  /* padding-bottom 50% → 부모 width의 50% */
  /* → 정사각형! */
</style>
<div class="ratio"></div>

<!-- 모던: aspect-ratio -->
<style>
  .modern { width: 50%; aspect-ratio: 1 / 1; background: skyblue; }
</style>
<div class="modern"></div>
```

---

## ⚡ 성능 임팩트

| 변경 | 비용 |
|------|------|
| `width` / `padding` / `border` 변경 | **reflow** (자기와 자손, 형제 영향 가능) |
| `margin` 변경 | reflow |
| `transform` / `opacity` / `filter` | reflow 없음 (페인트/합성만) |
| `box-sizing` 변경 | reflow |

→ 애니메이션은 *transform*과 *opacity*만으로. width/height/margin 애니메이션은 매 프레임 reflow를 일으킵니다.

---

## 🤔 트레이드오프

| 패턴 | 장점 | 단점 |
|------|------|------|
| 전역 `box-sizing: border-box` | 모든 박스가 직관적 너비 | UA 기본과 다름(legacy 호환 주의) |
| `box-sizing: content-box` 유지 | CSS 명세 기본 그대로 | width 계산 시 항상 padding/border 더해야 |
| margin 대신 padding으로 간격 | margin collapse 회피 | 의미가 다름(간격 vs 내부 여백) |
| gap 사용 (Flex/Grid) | margin collapse·음수 모두 회피 | Flex gap은 비교적 최근 지원 |

---

## 📌 핵심 정리

```
4 edge: margin → border → padding → content

content-box: width = content
border-box: width = content + padding + border

% 기반 padding/margin → 포함 블록의 *width* 기준
% 기반 height → 포함 블록의 height(부모 height auto면 무시)

레이아웃 박스 ≠ 시각 박스
  transform/opacity는 시각만 변경 → 옆 요소 영향 없음

reflow 트리거: width, height, padding, margin, border
페인트만: color, background, visibility
합성만: transform, opacity, filter
```

---

## 🤔 생각해볼 문제

**Q1.** `.modal { width: 100%; padding: 20px; }`이 가로 스크롤을 만듭니다. 원인과 해결책은?

> **해설**: `width: 100%`(content-box일 때)는 *content만* 100%이고 padding 40px가 더 붙어 viewport보다 커집니다. 해결: (a) `box-sizing: border-box`로 padding을 width 안에 포함시키거나, (b) `padding`을 외부 margin으로 옮기거나, (c) `width: auto`로 두고 가로 padding만.

**Q2.** `<img>`에 `width: 100%`만 주고 `height` 미지정. 이미지가 늦게 로드될 때 페이지가 깡충 뛰는 이유는?

> **해설**: 이미지의 intrinsic ratio를 모르는 동안 height 0으로 잡혀 있다가 로드 후 갑자기 높이가 생기면서 *layout shift*가 발생합니다. 해결: `aspect-ratio: 16/9` 또는 `width`/`height` 속성 동시 지정. Ch7-03(CLS)에서 자세히.

**Q3.** flex container 안 자식에 `width: 200px`을 줬는데 200px이 안 나옵니다. 왜?

> **해설**: Flex item의 `width`는 *hypothetical main size*이고, `flex-basis`나 사용 가능한 공간에 따라 줄어들 수 있습니다. `flex-shrink: 0`을 추가하거나 `min-width: 200px`로 강제. Ch3-02(공간 분배)에서 자세히.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-Ch1_Cascade_Layers-lightgrey?style=flat-square)](../css-cascade/05-cascade-layers.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-02_서식_컨텍스트_개념-brightgreen?style=flat-square)](./02-formatting-context-overview.md)

</div>
