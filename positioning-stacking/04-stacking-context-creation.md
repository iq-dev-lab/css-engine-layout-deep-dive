# Stacking Context 생성 조건 — 13가지 트리거와 페인트 순서 트리

---

## 🎯 핵심 질문

- *stacking context*는 정확히 무엇이고, *그 안의 z-index*가 *외부에 영향을 못 주는* 이유는?
- 어떤 속성들이 stacking context를 *암묵적으로* 생성하는가? (13가지 정도)
- `opacity: 0.99`만으로도 stacking context가 생성되는 이유는?
- *root stacking context*는 어디고, 그 안의 페인트 순서는 어떻게 결정되는가?
- `isolation: isolate`를 명시적으로 사용하는 적절한 시점은?

---

## 🔍 왜 이게 존재하는가

```
2D 좌표(x, y)만으로는 *어느 박스가 위에 그려질지* 결정 안 됨.
→ z-축(depth) 개념 필요
→ 그러나 *서로 무관한 컴포넌트*가 z-index 경쟁하면 디자인 시스템 붕괴
→ "stacking context"로 *격리된 z-축 공간*을 명세화
```

---

## 😱 흔한 오해

### 오해 1: "z-index만 있으면 stacking context"

`z-index`는 `position`이 *static이 아닐 때*만 의미 있음. 그리고 *그 조합*이 stacking context를 만듭니다(`z-index: auto`는 만들지 않음).

### 오해 2: "stacking context는 명시적으로 만든 것만"

`opacity < 1`, `transform != none`, `filter != none` 등 *시각 효과 속성*도 stacking context를 만듭니다. 디자이너가 의도 없이 만든 stacking context가 흔합니다.

### 오해 3: "z-index가 클수록 항상 위"

*같은 stacking context 안*에서만 그렇습니다. 다른 context 사이에서는 *부모 context*의 z-index가 결정합니다.

---

## ✨ 올바른 이해

### Stacking Context 생성 트리거 13가지

```
1. <html>(root)                                        ← 자동
2. position != static + z-index != auto
3. position: fixed / sticky                           ← z-index 없어도
4. opacity < 1
5. mix-blend-mode != normal
6. transform != none
7. filter != none
8. backdrop-filter != none
9. perspective != none
10. will-change: transform / opacity / filter 등
11. isolation: isolate
12. contain: layout / paint / strict / content
13. -webkit-overflow-scrolling: touch (iOS 레거시)
+ Flex/Grid 자식의 z-index != auto
```

### 페인트 순서 (한 context 안)

```
명세상 7단계로 페인트:
  1. 배경과 보더 (요소 자체)
  2. 자식 stacking context (음수 z-index)
  3. 일반 in-flow block 자식
  4. 일반 in-flow inline 자식
  5. 자식 stacking context (z-index: 0 또는 auto, positioned)
  6. 자식 stacking context (양수 z-index)

→ 음수 z-index는 *부모 자체의 배경 위, 일반 자식 아래*
```

### 격리의 의미

```
한 stacking context 안의 z-index는 그 context 외부에 *영향 0*
다른 context와 비교될 땐 *부모 context의 z-index*만 비교
```

(자세한 함정은 Ch5-05)

---

## 🔬 내부 동작 원리

### 트리: stacking context 계층

```
root (html)
  ├ context A (z-index: 5)
  │   ├ context A.1 (z-index: 9999)
  │   └ context A.2 (z-index: 10)
  ├ context B (z-index: 10)
  └ context C (z-index: 3)

페인트 순서 (root 안):
  C(3) → A(5) → B(10)

A 안의 순서:
  A.2(10) → A.1(9999)

→ A.1의 9999는 A.2(10)와는 비교, B(10)와는 비교 안 함
   B(10)이 A(5)보다 위라서 *A.1 9999여도 B 아래*
```

### opacity < 1이 만드는 이유

```
opacity 적용을 위해 *해당 박스와 자식들을 통째로 렌더링 → 그 비트맵을 합성*
→ 자식들이 *독립된 합성 그룹*이 되어야 함
→ 그 그룹이 stacking context
```

`opacity: 0.99`만으로도 같은 효과가 일어남.

---

## 💻 실험으로 확인하기

### 실험 1: 13가지 트리거 직접 보기

DevTools > Layers 패널을 열어 *합성 레이어* 단위로 시각화 가능. stacking context가 만들어진 요소가 별도 레이어가 됨.

```html
<style>
  .ctx-opacity   { opacity: 0.99; }
  .ctx-transform { transform: translate(0); }
  .ctx-filter    { filter: blur(0); }
  .ctx-will      { will-change: transform; }
  .ctx-iso       { isolation: isolate; }
</style>
```

DevTools > Rendering 패널의 *Layer borders* 옵션으로 합성 레이어도 시각화 가능.

### 실험 2: opacity로 인한 z-index 함정

```html
<style>
  .box { position: relative; padding: 20px; }
  .a { background: lightblue; z-index: 1; opacity: 0.99; }   /* opacity로 SC 생성 */
  .b { background: pink; z-index: 2; }
  .a .inner { position: absolute; top: 10px; left: 10px;
              background: red; color: white; padding: 4px; z-index: 9999; }
</style>

<div class="box a">
  A (z-index: 1, opacity: 0.99 → stacking context)
  <div class="inner">inner z-index: 9999</div>
</div>
<div class="box b">B (z-index: 2)</div>
```

→ inner의 z-index 9999는 A 안에 갇힘. B(z: 2)가 A.inner를 *덮음*.

### 실험 3: isolation: isolate

```html
<style>
  .stage { position: relative; isolation: isolate; }
  /* z-index 없이도 stacking context를 명시적으로 만듦 */
  .a { position: absolute; z-index: 1; background: lightblue; }
  .b { position: absolute; z-index: 2; background: pink; }
</style>
<div class="stage">
  <div class="a">A</div>
  <div class="b">B</div>
</div>
```

→ a/b의 z-index는 stage 안에서만 경쟁. 외부에는 안 새어나감.

---

## ⚡ 성능 임팩트

- stacking context는 *그 자체로 합성 레이어*를 만들 수 있어 *합성 비용*과 *메모리* 증가.
- 다만 *transform/opacity 애니메이션*은 stacking context + 합성 레이어 덕에 *GPU 가속*되어 *오히려 부드러움*.
- `will-change`는 *미리 stacking context 준비* — 너무 많이 쓰면 메모리 폭증.

→ "필요할 때만 stacking context" 원칙. 디자인 시스템 컴포넌트의 *최상단*에 `isolation: isolate`을 두는 패턴이 *예측 가능성*에 도움.

---

## 🤔 트레이드오프

| 패턴 | 적합 |
|------|------|
| `isolation: isolate` | 컴포넌트 z-축 격리 (z-index 없이) |
| `position: relative; z-index: 0` | 명시적 stacking context (옛 패턴) |
| `<dialog>` + Top Layer | 모달 — stacking context 무시 |
| `will-change` | 곧 애니메이션될 요소 *미리* 합성 준비 |
| `contain: layout paint` | 강한 격리 + 측정 가속 (Ch6-05) |

---

## 📌 핵심 정리

```
Stacking Context 트리거 (대표)
  position + z-index, position: fixed/sticky
  opacity < 1, transform, filter, backdrop-filter
  will-change, isolation: isolate, contain: layout/paint
  Flex/Grid 자식의 z-index

페인트 순서 (한 context 안 7단계)
  자기 배경 → 음수 z child → 일반 block → inline →
  z:0/auto child → 양수 z child

z-index 비교
  같은 context 내에서만 → 외부 context 영향 0
  부모 context 끼리 비교가 우선

격리 명시: isolation: isolate (z-index 없이 SC 생성)
```

---

## 🤔 생각해볼 문제

**Q1.** 디자인 시스템 카드의 *그림자 z-index* 관리에 `isolation: isolate`이 유용한 이유는?

> **해설**: 카드 내부에서 hover 그림자나 강조 박지를 위해 z-index를 자유롭게 써도 *카드 밖 다른 컴포넌트와 충돌하지 않음*. 카드 루트에 `isolation: isolate` 한 줄로 *컴포넌트 z-축 우주를 격리*.

**Q2.** `opacity: 0`과 `opacity: 0.99`는 stacking context 측면에서 같은가요?

> **해설**: 둘 다 만듭니다. `opacity: 0`은 visibility: hidden과 비슷해 보이지만 *합성 그룹은 그대로 존재* → SC 생성. `display: none`만 박스 자체 제거.

**Q3.** Modal이 모든 것 위에 오게 하려면 z-index를 얼마로 줘야 하나요?

> **해설**: z-index 숫자 경쟁이 아니라 *Top Layer*가 정답. `<dialog>` element의 `showModal()`이 Top Layer에 추가 — 모든 stacking context를 *무시*하고 가장 위. 옛 방식의 z-index: 9999 경쟁이 사라짐.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-03_sticky-lightgrey?style=flat-square)](./03-sticky-positioning.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-05_z-index_함정-brightgreen?style=flat-square)](./05-z-index-trapped.md)

</div>
