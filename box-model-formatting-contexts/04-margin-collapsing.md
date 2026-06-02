# Margin Collapsing — 인접·부모자식·빈 박스 3가지 병합 규칙

---

## 🎯 핵심 질문

- margin collapse는 *언제* 발생하고 *언제* 발생하지 않는가?
- 인접 형제 / 부모-자식 / 빈 박스 3가지 시나리오의 규칙은 각각?
- 양수+양수, 양수+음수, 음수+음수일 때 결과 margin은?
- collapse를 *차단*하는 모든 방법(padding, border, BFC, Flex/Grid)
- 가로(left/right) margin은 왜 collapse하지 않는가?

---

## 🔍 왜 이게 존재하는가

### 의도: 인쇄 시대의 *간격 일관성*

```
<h2>제목</h2>
<p>본문</p>
```

`h2`의 `margin-bottom: 24px`와 `p`의 `margin-top: 16px`를 *둘 다* 더하면 40px이 됩니다. 하지만 인쇄/타이포그래피 관점에서는 "큰 쪽"인 24px만 적용되는 게 자연스럽습니다. 그래서 CSS는 *블록 흐름의 수직 간격*에서 인접 margin을 *큰 값으로 흡수*합니다.

이게 margin collapse입니다 — *피처지 버그가 아닙니다*. 다만 실무에서는 자주 함정이 되어 혼란을 일으킵니다.

---

## 😱 흔한 오해

### 오해 1: "margin은 항상 더해진다"

세로(top/bottom)는 collapse, 가로(left/right)는 *항상 더해집니다*.

```css
.a { margin-right: 20px; }
.b { margin-left: 30px; }
/* 사이 간격 = 50px */
```

### 오해 2: "padding이나 border가 없으면 collapse 안 한다"

거꾸로입니다. **padding/border가 있으면 collapse가 *차단*됩니다**. 부모-자식 collapse가 가장 헷갈리는 이유.

### 오해 3: "음수 margin은 collapse 대상이 아니다"

음수도 collapse합니다. 다만 부호 조합에 따라 규칙이 다릅니다.

---

## ✨ 올바른 이해

### 3가지 시나리오

```
1. 인접 형제 (block) margin
   .a { margin-bottom: 24px }
   .b { margin-top: 16px }
   → 사이 간격 = max(24, 16) = 24px

2. 부모-자식 margin
   .parent (margin-top 0, padding 0, border 0)
     .child { margin-top: 30px }
   → child의 margin-top이 parent 밖으로 "새어 나감"
   → parent가 30px 내려옴 (parent의 top margin이 30 collapse)

3. 빈 박스의 자기 margin
   .empty { margin-top: 20px; margin-bottom: 30px; height: 0 }
   → 두 margin이 자기 안에서 collapse → 30px
```

### 부호 조합 공식

```
두 margin a, b 가 collapse할 때:
  둘 다 양수      → max(a, b)
  둘 다 음수      → min(a, b)  (가장 음수)
  하나 양수 하나 음수 → a + b   (그냥 더함, 음수가 양수를 깎음)
```

### Collapse가 *차단*되는 조건

```
✗ 가로 margin (left/right)        → 절대 collapse 안 함
✗ flex/grid item 사이              → FC가 다름
✗ 부모-자식 사이에 padding/border    → 사이가 분리됨
✗ 부모가 새 BFC (overflow != visible, flow-root 등)
✗ 자식이 out of flow (absolute/fixed/float)
✗ 자식이 inline-block 같은 inline-level
```

---

## 🔬 내부 동작 원리

### 인접 형제 (adjoining siblings)

```
┌── A ─────────────┐
│                  │
│ margin-bottom: 24
└──────────────────┘
   ↕ collapse here → max(24, 16) = 24
┌── B ─────────────┐
│ margin-top: 16   │
│                  │
└──────────────────┘
```

### 부모-자식 ("새어나가는" margin)

```
┌── parent (margin-top 0, padding 0, border 0) ─┐
│ ↕ child의 margin-top이 parent의 margin-top과
│   같은 위치에서 collapse → parent 위로 "새어남"
│   ┌── child (margin-top: 30) ──┐
│   │                              │
│   └──────────────────────────────┘
└──────────────────────────────────┘

parent 박스의 상단 = 자기 top 위치 - 30
→ 시각적으로 parent가 통째로 30 내려옴
```

부모의 *background*나 *border*가 보이지 않다가, padding을 1px만 줘도 갑자기 위치가 바뀌는 *유령 같은 버그*의 원흉입니다.

### 빈 박스

```
.empty { margin-top: 20; margin-bottom: 30; height: 0; padding: 0; border: 0 }

→ 두 margin이 자기 박스 내부에서 만나 collapse
→ 결과: 자기 외부에서는 30px의 단일 margin만 보임
```

### 차단되는 이유의 직관

부모와 자식 사이에 *물리적 분리물*(padding이나 border 픽셀)이 있으면 두 margin이 "만나지 못해" collapse 못 함. 새 BFC도 같은 원리 — *경계로 격리*되어 만나지 못 함.

---

## 💻 실험으로 확인하기

### 실험 1: 인접 형제

```html
<style>
  body { background: lightgrey; }
  .a, .b { background: white; padding: 8px; }
  .a { margin-bottom: 30px; }
  .b { margin-top: 50px; }
</style>
<div class="a">A</div>
<div class="b">B</div>
```

→ 사이 간격은 *80px이 아니라 50px* (max).

### 실험 2: 부모-자식 새어나감

```html
<style>
  body { margin: 0; background: lightgrey; }
  .parent { background: pink; }      /* margin/padding/border 없음 */
  .child { margin-top: 40px; background: white; }
</style>
<div class="parent">
  <div class="child">child</div>
</div>
```

분홍 배경(parent)이 *어디부터* 시작하는지 보세요. 보통 기대는 화면 맨 위부터지만, 실제로는 *40px 아래부터* 시작합니다(부모가 통째로 내려옴).

**차단 실험:**
```css
.parent { padding-top: 1px; }   /* 또는 border-top, overflow: hidden, display: flow-root */
```
→ 분홍 배경이 맨 위부터 시작.

### 실험 3: 음수 margin

```html
<style>
  .a { margin-bottom: 40px; }
  .b { margin-top: -10px; }
</style>
<div class="a">A</div>
<div class="b">B</div>
```

→ 사이 간격 = 40 + (-10) = 30px. 일부가 위로 당겨짐.

### 실험 4: Flex 안에서

```html
<style>
  .flex { display: flex; flex-direction: column; gap: 0; background: lightgrey; }
  .flex > div { background: white; }
  .x { margin-bottom: 30px; }
  .y { margin-top: 50px; }
</style>
<div class="flex">
  <div class="x">X</div>
  <div class="y">Y</div>
</div>
```

→ 사이 간격 = *80px* (collapse 없음). Flex item은 BFC 규칙을 따르지 않습니다.

---

## ⚡ 성능 임팩트

margin collapse는 *계산 자체는* 비싸지 않습니다. 다만 *예측 불가능성*이 *디자인 시스템의 일관성을 깨뜨립니다*. 실제 성능 비용은:

- 부모가 갑자기 collapse로 위치 바뀜 → 자식 절대 위치 의존 계산 변동
- 디자인 시스템이 *간격 토큰*을 컴포넌트별로 잘 안 맞춤 → 디자이너↔개발자 마찰

→ 현대 디자인 시스템은 *vertical-rhythm*을 `flex`/`grid` + `gap`으로 관리해 collapse 자체를 회피하는 추세.

---

## 🤔 트레이드오프

| 접근 | 장점 | 단점 |
|------|------|------|
| collapse 활용 (전통) | 타이포그래피 자연스러움 | 부모-자식 새어나감 예측 어려움 |
| `display: flow-root`로 차단 | 명시적 | 모든 컨테이너에 추가 |
| Flex + `gap` | collapse 자동 회피 | margin 토큰 → gap 토큰 변환 필요 |
| `> * + *` selector ("lobotomized owl") | 인접 사이만 간격 | 첫/마지막 처리 별도 |

---

## 📌 핵심 정리

```
세로 margin만 collapse (가로는 절대 안 함)

3가지 시나리오
  1. 인접 형제      → max(a, b) (둘 다 양수)
  2. 부모-자식      → 부모로 "새어나감" (padding/border/BFC가 차단)
  3. 빈 박스        → 자기 안에서 합쳐짐

부호 공식
  양+양 → max
  음+음 → min (가장 음수)
  양+음 → a + b

차단법
  ✓ padding-top/bottom != 0
  ✓ border-top/bottom != 0
  ✓ overflow != visible (새 BFC)
  ✓ display: flow-root
  ✓ Flex/Grid item

모던: gap + flex/grid로 collapse 회피
```

---

## 🤔 생각해볼 문제

**Q1.** `<body>`의 첫 자식 `<h1>`에 `margin-top: 30px`을 줬는데 `<body>` 전체가 30px 내려옵니다. 원인은?

> **해설**: 부모-자식 collapse. `<body>`에 padding/border가 없어서 `<h1>`의 margin-top이 `<body>` 밖으로 새어나갑니다. 해결: `body { padding-top: 1px; }` 또는 `body { display: flow-root; }` 또는 첫 자식의 `margin-top: 0`.

**Q2.** Flex 컨테이너 자식 사이 간격을 margin으로 줬는데 첫/마지막 자식 바깥 간격이 의도와 다릅니다.

> **해설**: Flex item은 collapse 안 해서 첫/마지막 margin이 *컨테이너 안 가장자리*에 그대로 적용됩니다. `gap`을 쓰면 자식 *사이*에만 간격을 두므로 양 끝 처리가 깔끔합니다.

**Q3.** "lobotomized owl" 셀렉터 `* + *`는 무엇을 해결하나요?

> **해설**: 인접한 두 자식 사이에만 간격을 부여(`* + * { margin-top: 1em }`). 첫 자식에는 margin-top이 없고 그 뒤로만 간격. collapse를 *활용*하는 게 아니라 *회피*하는 패턴. 모던에서는 `gap`이 더 깨끗하게 대체.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-03_BFC-lightgrey?style=flat-square)](./03-block-formatting-context.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-05_IFC-brightgreen?style=flat-square)](./05-inline-formatting-context.md)

</div>
