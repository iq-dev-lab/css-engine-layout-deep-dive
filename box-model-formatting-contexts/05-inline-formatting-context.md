# 인라인 서식 컨텍스트(IFC) — line box, baseline, vertical-align의 실체

---

## 🎯 핵심 질문

- "line box"는 *언제* 만들어지고 *얼마나 높은가*?
- baseline / x-height / cap-height는 어떤 좌표를 가리키는가?
- `line-height: 1.5`는 정확히 어디부터 어디까지의 1.5배인가?
- `<img>`를 인라인으로 넣으면 *밑에 미세한 공간*이 생기는 이유는?
- `vertical-align`은 무엇 기준으로 정렬하는가?

---

## 🔍 왜 이게 존재하는가

```html
<p>Hello <strong>world</strong> with <img src="..."> icons</p>
```

이 한 줄에는 다음이 섞여 있습니다:
- 텍스트 런(Hello, with, icons)
- 강조 텍스트(world)
- 인라인 이미지

브라우저는 이들을 *한 줄 안에서 좌→우*로 배치하고, 너비가 부족하면 *line box를 새로 만들어* 줄바꿈합니다. 이게 IFC입니다.

---

## 😱 흔한 오해

### 오해 1: "line-height는 글자 높이다"

line-height는 *line box의 높이*에 영향을 주는 값이지 글자 자체 높이가 아닙니다. 글자 높이는 폰트의 *em-box*(대략 font-size에 가까운 값)로 결정.

### 오해 2: "`<img>` 밑 공간은 margin이다"

margin이 아닙니다. 이미지는 *baseline*에 정렬되는데, baseline 아래에 *descender* 공간이 있어 그게 나타납니다. 해결: `display: block` 또는 `vertical-align: bottom` / `middle`.

### 오해 3: "`vertical-align: middle`은 정확히 가운데"

폰트의 *x-height의 절반* 지점에 정렬됩니다. 보통 "글자 가운데"는 *cap-height의 절반*이라 살짝 다릅니다. 픽셀 단위 가운데 정렬이 필요하면 Flex `align-items: center`나 Grid가 정확.

---

## ✨ 올바른 이해

### line box

```
하나의 paragraph 안:
  inline-level 박스들을 좌→우로 배치하다가
  컨테이너 width 한계에 도달하면 줄바꿈
  → 각 줄이 line box

line box의 높이 = 그 줄 안의 모든 inline-level 박스 중 가장 큰 *허용 높이*
```

```css
p {
  font-size: 16px;
  line-height: 1.5;   /* line box 최소 높이 = 16 × 1.5 = 24px */
}
```

### 폰트 메트릭 좌표계

```
Top of line box
  |
  | leading-half (위 여유)
  |
  ↑ ascender (상부 영역, 'l', 'k', 'b' 위)
  ↑ cap-height (대문자 'H' 높이)
  ↑ x-height (소문자 'x' 높이)
  ─ baseline ★  ← 핵심 기준선
  ↓ descender (하부 영역, 'p', 'g', 'y' 꼬리)
  |
  | leading-half (아래 여유)
  |
Bottom of line box
```

### vertical-align의 기준

| 값 | 의미 |
|----|------|
| `baseline` | 부모 baseline에 자기 baseline 정렬 (기본값) |
| `top` | line box 상단에 자기 상단 |
| `bottom` | line box 하단에 자기 하단 |
| `middle` | 부모 baseline + x-height/2 지점에 자기 중앙 |
| `text-top` / `text-bottom` | 부모의 *폰트 메트릭* 상/하단 |
| `super` / `sub` | 위/아래 첨자 위치 |
| 길이/퍼센트 | baseline에서 offset |

---

## 🔬 내부 동작 원리

### line box 높이 결정

```
1. 컨테이너의 line-height에서 *strut*(보이지 않는 기준 박스) 생성
2. 줄 안 모든 inline-level 박스의 *허용 높이*(content area + half-leading)을 측정
3. baseline 정렬로 박스들을 줄에 배치
4. 최종 line box 높이 = 모든 박스의 위쪽 끝 ~ 아래쪽 끝 범위
```

### 줄바꿈 알고리즘

```
컨테이너 폭 W를 알고 있다고 가정:
  current_x = 0
  for inline box in stream:
    box_width = measure(box)
    if current_x + box_width > W:
      현재 line box 종료, 새 line box 시작
      current_x = box_width
    else:
      box.x = current_x
      current_x += box_width
  마지막 줄 종료
```

`white-space: nowrap` 같은 속성은 *줄바꿈을 막아* 컨테이너를 뚫고 나가게 합니다.

### `<img>` 밑 공간 원리

```
<img>는 inline-level + replaced
기본 vertical-align: baseline
→ 이미지 하단이 baseline에 맞춰짐
→ baseline 아래에 descender 공간이 남음
→ 그게 이미지 밑 공백처럼 보임
```

해결:
```css
img { display: block; }              /* 인라인 흐름에서 빠짐 */
img { vertical-align: bottom; }      /* line box 하단 정렬 */
img { vertical-align: middle; }      /* 중간 정렬 */
```

---

## 💻 실험으로 확인하기

### 실험 1: line-height 변화

```html
<style>
  p { font-size: 16px; background: lightblue; }
  .a { line-height: 1; }
  .b { line-height: 1.5; }
  .c { line-height: 3; }
</style>
<p class="a">짧은 line-height 1.0</p>
<p class="b">권장 line-height 1.5</p>
<p class="c">크게 띄움 3.0</p>
```

→ line box 높이만 달라지고 글자 자체 크기는 같음.

### 실험 2: 이미지 밑 공백

```html
<style>
  .box { border: 2px solid red; background: yellow; }
  img { width: 100px; height: 50px; }
</style>
<div class="box">
  <img src="https://via.placeholder.com/100x50">
</div>
```

→ 이미지 아래에 yellow 영역이 *살짝* 보임.

```html
<style>
  img.fix { display: block; }
  /* 또는 img.fix { vertical-align: bottom; } */
</style>
<div class="box">
  <img class="fix" src="https://via.placeholder.com/100x50">
</div>
```

→ 공백 사라짐.

### 실험 3: vertical-align 차이

```html
<style>
  span { display: inline-block; width: 30px; height: 30px; background: lightblue; }
  .a { vertical-align: baseline; }
  .b { vertical-align: top; }
  .c { vertical-align: middle; }
  .d { vertical-align: bottom; }
</style>
<p style="font-size: 24px;">
  Text <span class="a">B</span> <span class="b">T</span> <span class="c">M</span> <span class="d">Bot</span>
</p>
```

→ 각 박스가 다른 위치에 정렬.

---

## ⚡ 성능 임팩트

- **폰트 메트릭 측정**: 폰트가 로드되지 않은 상태에서는 *fallback*으로 측정하고, 폰트 로드 후 *재측정*. 이때 *layout shift*가 발생할 수 있음(CLS — Ch7-03).
- `line-height`는 *unitless*가 권장: `line-height: 1.5`처럼. 단위 있는 값(`24px`)은 *고정 픽셀로 계산되어 상속*되어 깊은 트리에서 의도와 다른 결과.
- `text-rendering: optimizeLegibility` 같은 속성은 *kerning/ligature 처리*로 비싸짐.

---

## 🤔 트레이드오프

| 패턴 | 적합 |
|------|------|
| `<img>` 인라인 + baseline | 텍스트 안 아이콘 (`emoji` 같은) |
| `<img>` block | 카드/히어로 같은 *독립* 시각 요소 |
| Flex로 텍스트+아이콘 정렬 | 픽셀 정확한 정렬이 필요할 때 |
| inline-block 그리드 흉내 | 옛 코드 호환만, 권장 X (gap 트릭) |

---

## 📌 핵심 정리

```
IFC = 인라인 콘텐츠가 line box 줄로 배치되는 환경

line box 높이 = 줄 안 박스들의 허용 높이 중 max
  ↳ strut으로 컨테이너 line-height가 최소 높이 보장

폰트 메트릭
  baseline ★ 가장 중요한 기준
  cap-height, x-height, ascender, descender

vertical-align
  기본 baseline → <img> 밑 공백의 원인
  block화나 vertical-align: bottom으로 해결

line-height
  unitless로 (1.5)
  단위 있으면 자식이 상속받아 의도와 어긋남
```

---

## 🤔 생각해볼 문제

**Q1.** Flex container 안 인라인 텍스트는 IFC인가요?

> **해설**: Flex *item*은 BFC/IFC 일반 규칙에서 빠지지만, item *안*에서 텍스트는 다시 IFC로 다뤄집니다. 즉 *컨테이너 레벨*은 Flex FC, 내부는 IFC로 중첩됩니다.

**Q2.** `letter-spacing`을 늘렸더니 텍스트 끝이 잘립니다. 왜?

> **해설**: 마지막 글자의 *우측* letter-spacing 폭이 *content edge* 밖으로 나가서 일부 디스플레이에서 잘릴 수 있습니다. `padding-right`을 1글자분 더 주거나 `letter-spacing`을 부모 컨테이너 너비에서 함께 보정.

**Q3.** `line-height: 1.5em` (단위 포함)으로 부모에 줬더니 자식 글자 크기와 안 맞습니다.

> **해설**: 단위 있는 line-height는 *부모의 font-size로 계산된 픽셀값으로 상속*. 자식 font-size가 더 크면 자식 글자가 line box를 뚫고 나가거나 좁아 보임. `line-height: 1.5`처럼 unitless로 두면 *자식의 자기 font-size를 곱*해서 자연스러움.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-04_Margin_Collapsing-lightgrey?style=flat-square)](./04-margin-collapsing.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-Ch3_Flex_컨테이너-brightgreen?style=flat-square)](../flexbox-algorithm/01-flex-container-items.md)

</div>
