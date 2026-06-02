# 상속·initial·inherit·계산값 — specified → computed → used → actual의 4단계

---

## 🎯 핵심 질문

- inherit / initial / unset / revert / revert-layer 키워드는 각각 어떤 값으로 해석되는가?
- specified value, computed value, used value, actual value의 4단계는 왜 분리되어 있나?
- 어떤 속성이 *기본적으로 상속되고* 어떤 게 안 되는가? 그 기준은?
- `em`이 `rem`보다 헷갈리는 이유는 어느 단계에서 발생하는가?
- 상속되지 않는 속성(`border` 등)을 자식에게 강제 상속시키는 방법은?

---

## 🔍 왜 이게 존재하는가

### 문제: "값"은 단순한 문자열이 아니다

```css
.parent { font-size: 16px; }
.child  { font-size: 1.5em; padding: 10%; }
```

- `1.5em`은 *부모* 16px에 의존 → `1.5em = 24px`로 계산되어야 함
- `padding: 10%`는 *어디의* 10%인가? (블록의 padding은 *컨테이닝 블록의 width*의 10%)
- 자식의 `color`는 부모로부터 자동 상속될까? (yes)
- 자식의 `border`도 부모 것이 자동 상속될까? (no)

이 모든 결정을 **단계별 변환**으로 풀어냅니다.

### 값의 4단계 변환

```
1. specified value  — 작성자가 적은 값(또는 캐스케이드 후 적용된 키워드 값)
2. computed value   — 상대 단위를 풀고 inherit/initial 적용한 값
3. used value       — 레이아웃 후 픽셀로 확정된 값
4. actual value     — 디바이스 제약 적용(반올림 등) 후 실제 사용값
```

DevTools > Computed가 보여주는 건 *computed value*입니다. Layout 패널의 측정치는 *used value*에 가깝습니다.

---

## 😱 흔한 오해

### 오해 1: "`inherit`을 안 쓰면 상속이 안 된다"

`color`, `font-*`, `line-height`, `visibility` 등 **상속 가능한 속성**은 `inherit`을 안 써도 자동 상속됩니다. `inherit` 키워드는 *상속되지 않는* 속성을 *강제로 상속*시키거나, *내가 캐스케이드에서 이긴 값을 명시적으로 부모 값으로 되돌리고 싶을 때* 씁니다.

### 오해 2: "`initial`은 *내 부모의 값*으로 되돌린다"

아닙니다. `initial`은 **명세가 정의한 속성의 초기값**으로 되돌립니다. 예: `color: initial` → `canvastext`(보통 검정). 부모 색으로 가고 싶으면 `inherit`.

### 오해 3: "`em`은 부모 font-size 기준"

대부분 맞지만 **font-size 속성 자체에서의 `em`은 *부모의 font-size***, **그 외 속성에서의 `em`은 *자기 자신의 (이미 계산된) font-size***를 기준으로 합니다.

```css
.parent { font-size: 20px; }
.child  { 
  font-size: 1.5em;   /* 부모 기준 → 30px */
  padding: 1em;       /* 자기 자신의 30px 기준 → 30px */
}
```

### 오해 4: "computed value = 화면에 그려질 픽셀값"

아닙니다. computed value는 *레이아웃 전*입니다. `width: 50%`의 computed value는 그대로 `50%`고, used value가 픽셀입니다. (단, 명세상 `width`의 computed value는 *specified와 같음*이고, used가 실제 계산된 픽셀.)

---

## ✨ 올바른 이해

### 키워드 5종

| 키워드 | 의미 |
|--------|------|
| `inherit` | 부모의 *computed value*를 그대로 가져옴 |
| `initial` | 명세가 정의한 *property의 초기값* (예: `color: initial` → `canvastext`) |
| `unset` | 상속 가능 속성이면 `inherit`처럼, 아니면 `initial`처럼 |
| `revert` | 같은 origin(보통 author) 적용 *전*의 값(UA/user 스타일로 되돌리기) |
| `revert-layer` | 현재 `@layer` *밖*의 값으로 되돌리기 |

### 상속 vs 비상속 속성의 기준

- **상속됨**: 글자(`color`, `font-*`, `line-height`, `text-align`, `letter-spacing`, ...), `visibility`, `cursor`
- **상속 안 됨**: 박스(`margin`, `padding`, `border`, `width`, `height`, `display`, `position`, `background`, ...)

직관적으로 "**텍스트는 흐른다 → 부모를 따라간다**", "**박스는 자기만의 모양이 있다 → 부모와 무관**"으로 외우면 거의 맞습니다.

---

## 🔬 내부 동작 원리

### 4단계 값 변환

```
1. specified value
   - 캐스케이드에서 이긴 값
   - 또는 inherit/initial/unset 같은 *cascade-dependent* 키워드

2. computed value
   - 상대 단위(em, rem, %)를 가능한 만큼 풀이
   - inherit → 부모의 computed value 복사
   - initial → 명세 초기값
   - 결과: 상속용으로 사용 가능한 표준 형식
     (예: color → rgb(...), font-size → 24px, line-height → 1.5(unitless 유지))

3. used value
   - 레이아웃 후 확정된 값
   - width: 50% → "컨테이너가 800px이니까 400px"
   - height: auto → "자식들 합산 480px"

4. actual value
   - 디바이스 제약 적용
   - width: 100.7px → 디스플레이상 101px로 반올림
   - 1px 미만 border가 사라지는 일 등
```

### 상속 메커니즘

```
DOM 트리 순회
  각 노드 N마다
    캐스케이드 → specified value
    각 속성 P마다
      if specified == 'inherit' or P가 상속 가능 속성이면:
        computed(N, P) = computed(parent(N), P)  // 부모 컴퓨티드 가져옴
      else:
        computed(N, P) = resolve(specified)
```

루트(`<html>`)의 부모는 가상적인 "initial values"입니다.

### em vs rem vs %

| 단위 | 기준 |
|------|------|
| `em` (font-size에서) | **부모의** 계산된 font-size |
| `em` (font-size 외에서) | **자기 자신의** 계산된 font-size |
| `rem` | **루트 `<html>`의** font-size |
| `%` (font-size에서) | 부모의 font-size |
| `%` (width/padding에서) | **포함 블록의 width** |
| `%` (height에서) | 포함 블록의 height (단, 부모 height가 auto면 0으로 취급되거나 무시) |
| `vw/vh/dvh/svh/lvh` | 뷰포트(다양한 정의) |

---

## 💻 실험으로 확인하기

### 실험 1: computed value 확인

```html
<style>
  .a { font-size: 20px; }
  .b { font-size: 1.5em; padding: 1em 50%; }
</style>
<div class="a">A
  <div class="b" style="width: 200px;">B</div>
</div>
```

DevTools > Elements > `.b` 선택 → Computed 탭:
- `font-size`: `30px`  (1.5 × 20)
- `padding-top`/`bottom`: `30px`  (1em → 자기 font-size 30px)
- `padding-left`/`right`: `100px`  (50% → 컨테이너 200px의 50%)

### 실험 2: 상속 키워드

```html
<style>
  .parent { color: blue; border: 2px solid red; }
  .child-a { /* 아무 것도 안 함 */ }
  .child-b { color: inherit; border: inherit; }
  .child-c { color: initial; }
  .child-d { all: revert; }
</style>
<div class="parent">
  <div class="child-a">A</div>  <!-- color: blue (자동 상속), border 없음 -->
  <div class="child-b">B</div>  <!-- color: blue, border: 2px solid red (강제 상속) -->
  <div class="child-c">C</div>  <!-- color: canvastext (initial) -->
  <div class="child-d">D</div>  <!-- author 스타일 전부 되돌림 -->
</div>
```

### 실험 3: 명시적 상속 패턴

```css
/* 디자인 시스템에서 자주 보는 패턴 */
button {
  font: inherit;          /* 사용자 폰트 따라가기 */
  color: inherit;
  background: transparent;
  border: 0;
  padding: 0;
}
```

`font`는 단축 속성이라 한 줄로 `font-family`, `font-size`, `line-height`, `font-weight`까지 다 상속시킬 수 있어 편리합니다.

---

## ⚡ 성능 임팩트

| 상황 | 비용 |
|------|------|
| `font-size`를 `<html>`에 변경 | 모든 `rem` 사용처 재계산 |
| `color`를 root에 변경 | 상속받는 자손 전부 재계산 |
| `em` 중첩 (`.a > .b > .c`) | 깊을수록 변환 비용 증가 |
| `getComputedStyle()` | 보류 계산 강제 → reflow 가능 |

`em`을 깊게 중첩하는 디자인은 작은 root 변경이 *지수적으로 곱해지는* 효과를 만들 수 있습니다(예: 1.2em × 1.2em × 1.2em = 1.73em). 그래서 모던 디자인 시스템은 `rem`을 선호합니다.

---

## 🤔 트레이드오프

| 단위/패턴 | 장점 | 단점 |
|----------|------|------|
| `rem` 기반 | 예측 가능, 한 곳(`<html>`) 변경으로 전체 스케일 | 컴포넌트 격리 어려움 |
| `em` 기반 | 컴포넌트 내부 비율 보존 | 중첩 시 누적 |
| `px` 기반 | 정확 | 사용자 폰트 설정 무시 |
| `clamp(min, vw, max)` | 유동적 + 한계 보장 | 디버깅 어려움 |

**디자인 시스템 권장**: 루트 font-size에 `rem`을 묶어두고, 내부에서는 `em`으로 컴포넌트 비율(아이콘, 패딩) 유지.

---

## 📌 핵심 정리

```
값의 4단계
  specified → computed → used → actual

키워드 5종
  inherit / initial / unset / revert / revert-layer

상속 가능 = 텍스트류 (color, font-*, line-height)
상속 불가 = 박스류 (margin, padding, border, width)

em
  font-size에서 → 부모의 font-size
  그 외에서 → 자기 font-size
rem → <html>의 font-size
%(width) → 포함 블록 width
%(height) → 포함 블록 height (auto면 무시)
```

---

## 🤔 생각해볼 문제

**Q1.** `<button>`이 부모의 font-size를 자동으로 안 따라가는 이유는?

> **해설**: `<button>`, `<input>`, `<select>` 등 폼 요소는 UA 스타일에서 `font: -webkit-small-control` 같이 *명시적인 폰트*를 받습니다. 그래서 `font: inherit`을 명시해야 부모를 따라갑니다. `border: 0; background: transparent;`와 함께 reset에 자주 쓰는 이유입니다.

**Q2.** `height: 100%`로 자식 높이를 채우려는데 안 됩니다. 왜일까요?

> **해설**: 부모의 `height`가 `auto`(콘텐츠 기반)일 가능성이 큽니다. `%` height는 부모의 *명시된* height를 참조하는데, auto일 경우 0 또는 미정으로 취급되어 자식 100%도 0이 됩니다. 부모에 `height: 100vh` 같이 명시하거나, `display: flex; flex-direction: column`으로 부모를 flex 컨테이너 만들어 자식에 `flex: 1` 주는 패턴이 일반적입니다.

**Q3.** `all: unset`을 button에 적용했더니 클릭 가능성도 사라진 것 같습니다. 왜?

> **해설**: `all: unset`은 *상속 가능 속성은 상속*, *불가능 속성은 initial*. 그래서 `cursor: pointer`(UA 기본값)가 initial(`auto`)이 되고, focus 스타일 같은 UA 기본이 다 사라집니다. 실무에서는 `all: unset` 대신 필요한 것만 reset하거나, `:focus-visible` 등 접근성 스타일을 직접 다시 부여해야 합니다.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-03_특이성_계산법-lightgrey?style=flat-square)](./03-specificity-calculation.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-05_Cascade_Layers-brightgreen?style=flat-square)](./05-cascade-layers.md)

</div>
