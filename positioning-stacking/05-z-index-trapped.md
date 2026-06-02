# z-index 함정 — 스택 컨텍스트 안에 갇히기

---

## 🎯 핵심 질문

- z-index 9999가 *외부의* z-index 2에 지는 이유는?
- *형제 간 비교*와 *부모 context 간 비교*는 어떻게 다른가?
- 디버깅 시 *어디서 갇혔는지* 빠르게 찾는 방법은?
- `isolation: isolate`로 *고의로 갇히게* 해서 격리하는 패턴은?
- 모달/팝업이 항상 위에 오게 하는 모던 해법은?

---

## 🔍 왜 이게 존재하는가

```
부모 A (stacking context, z: 1)
  └ 자식 (z: 9999)
부모 B (z: 2)

→ 자식 9999가 B(2)보다 위? *아닙니다*.
   자식은 A 안에 갇혀 *A 전체*가 B와 비교 → A(1) < B(2) → 자식도 B 아래.
```

이게 *디자인 시스템의 z-index 경쟁이 작동하지 않는 정확한 이유*입니다.

---

## 😱 흔한 오해

### 오해 1: "z-index를 더 크게 주면 이긴다"

같은 context 안에서만 그렇습니다. 다른 context와는 *부모 context*가 결정.

### 오해 2: "모든 부모가 stacking context"

`opacity`, `transform`, `filter` 등이 *무심코* 만든 stacking context가 함정의 원인. 디자이너가 그림자 효과 한 줄을 추가하면 갑자기 z-index 동작이 바뀜.

### 오해 3: "z-index를 충분히 키우면 모달도 안전"

`z-index: 999999`도 *그 모달의 부모가 stacking context*면 그 *조상 context*의 z-index보다 못 이김. 숫자 경쟁이 아니라 *트리 구조*가 결정.

---

## ✨ 올바른 이해

### 비교 규칙

```
같은 stacking context 안:
  z-index 큰 쪽이 위
  같은 값이면 DOM 순서 (나중)

다른 stacking context 사이:
  *공통 조상 context* 안에서 *각자 속한 부모 context*의 z-index 비교
  → 자식의 z-index는 그 부모 context 안에서만 의미
```

### 함정 디버깅 절차

```
1. DevTools에서 *덮이는 요소* 선택
2. Computed > z-index와 stacking context 표시 확인
3. 조상 트리를 거슬러 *어디서 stacking context가 생겼는지* 찾기
   주요 의심 속성: opacity, transform, filter, will-change, isolation
4. 그 stacking context의 z-index와 *외부의* z-index 비교
5. 해결: 격리 해제, 또는 외부와 같은 context로 끌어올림, 또는 Top Layer 활용
```

### `isolation: isolate` 활용

```css
/* 카드 컴포넌트 루트 */
.card {
  position: relative;
  isolation: isolate;   /* 카드 안 z-index는 카드 안에서만 */
}

/* 카드 안 자유롭게 z-index 사용 */
.card .badge { position: absolute; z-index: 1; }
.card .overlay { position: absolute; z-index: 2; }
```

→ 다른 카드의 z-index와 *충돌 없음*. 디자인 시스템 안정성 ↑.

### Top Layer

```html
<dialog id="m"></dialog>
<script>
  document.getElementById('m').showModal();
</script>
```

`showModal()`은 dialog를 *Top Layer*에 추가. Top Layer는 모든 stacking context를 *무시*하고 화면 최상단. z-index 경쟁 불필요.

`popover` 속성도 같은 메커니즘:
```html
<button popovertarget="p">Open</button>
<div id="p" popover>Popover content</div>
```

---

## 🔬 내부 동작 원리

### 시나리오 1: 무심코 만든 SC

```html
<style>
  .a { position: relative; z-index: 1; transform: translate(0); }
  /* transform이 SC 생성 → 자식 z-index가 갇힘 */
  .a .deep { position: relative; z-index: 9999; }
  .b { position: relative; z-index: 2; }
</style>

<div class="a">
  <div class="deep">deep z: 9999</div>
</div>
<div class="b">B z: 2</div>
```

비교:
- a(z:1) vs b(z:2) → b 위
- deep(z:9999)은 a 안에 갇힘 → b도 위
- 결과: b가 deep을 *덮음*

### 시나리오 2: 옛 z-index war

```css
.modal-backdrop { z-index: 1000; }
.modal { z-index: 1001; }
.tooltip { z-index: 9999; }
.intercom-bubble { z-index: 2147483647; }    /* int 최댓값 */
```

이런 *숫자 경쟁*은 부서가 다르거나 third-party가 섞이면 *결정 안 남*. 모던 해법은 `<dialog>` + Top Layer로 *경쟁 자체 폐기*.

---

## 💻 실험으로 확인하기

### 실험 1: 갇힘 재현

```html
<style>
  .box { position: relative; padding: 16px; margin: 4px; }
  .a { background: lightblue; z-index: 1; opacity: 0.99; }    /* SC */
  .b { background: pink; z-index: 2; margin-top: -40px; }     /* 음수 margin으로 겹침 */
  .inner { position: absolute; top: 10px; left: 10px;
           background: red; color: white; padding: 4px; z-index: 9999; }
</style>

<div class="box a">
  A (z:1, opacity → SC)
  <div class="inner">inner z: 9999</div>
</div>
<div class="box b">B (z: 2)</div>
```

→ inner가 9999인데도 B에 가려짐.

### 실험 2: isolation: isolate로 격리

```html
<style>
  .card { position: relative; padding: 16px; margin: 4px; background: lightgrey; }
  .card1 { isolation: isolate; }
  .card2 { isolation: isolate; }
  .badge { position: absolute; top: 0; right: 0; z-index: 9999;
           background: red; color: white; padding: 2px 8px; }
  .overlay { position: absolute; inset: 0; z-index: 2;
             background: rgba(0,0,0,0.3); }
</style>

<div class="card card1">
  Card 1
  <div class="badge">NEW</div>
  <div class="overlay"></div>
</div>
<div class="card card2">
  Card 2
  <div class="badge">NEW</div>
</div>
```

→ card1과 card2 각자의 z-index가 *서로에게 영향 없음*. 안전한 격리.

### 실험 3: Top Layer

```html
<dialog id="m" style="border: 0; padding: 20px; border-radius: 8px;
                      box-shadow: 0 4px 20px rgba(0,0,0,0.3);">
  <p>Top Layer 모달</p>
  <form method="dialog"><button>Close</button></form>
</dialog>

<div style="position: relative; transform: translate(0); z-index: 1;">
  부모가 transform + z-index를 가져도
  <button onclick="document.getElementById('m').showModal()">Open</button>
  Top Layer는 모든 stacking context를 무시하고 위에 옴.
</div>
```

→ transform 부모 안에서도 모달이 *viewport 기준 가운데*.

---

## ⚡ 성능 임팩트

- 함정 자체의 성능 비용은 없지만, *무지로 인한 디버깅 시간*이 가장 큰 비용.
- `isolation: isolate`는 가벼움 — 격리 + 합성 가속.
- Top Layer는 *별도 합성 컨텍스트*로 *효율적인 모달 렌더링*.

---

## 🤔 트레이드오프

| 해법 | 적합 |
|------|------|
| `isolation: isolate` 컴포넌트 루트 | 디자인 시스템 격리 |
| 명시적 z-index 토큰 (`z-1: 10`, `z-modal: 1000`) | 팀 컨벤션 유지 |
| `<dialog>` + Top Layer | 모달 — *권장* |
| `popover` 속성 | 툴팁, 메뉴 — 모던 |

---

## 📌 핵심 정리

```
z-index 비교는 *같은 stacking context* 안에서만
다른 context 사이에서는 *부모 context의 z-index*가 결정

함정
  무심코 만든 SC (opacity/transform/filter)에 갇힘
  z-index 숫자 경쟁은 사실상 무의미

해법
  ✓ isolation: isolate으로 명시적 격리
  ✓ Top Layer(<dialog>, popover)로 경쟁 회피
  ✓ z-index 토큰화 + 디자인 시스템 컨벤션
```

---

## 🤔 생각해볼 문제

**Q1.** 디버깅 시 *어떤 요소가 어느 stacking context에 속하는지* 빠르게 보는 방법은?

> **해설**: Chrome DevTools > Elements > 요소 선택 후 Computed > 검색창에 "stacking" 입력 → 해당 요소가 SC를 만들면 표시. 또는 Sources의 *Layers* 패널 (실험적)에서 합성 레이어 시각화.

**Q2.** 라이브러리(third-party)의 컴포넌트가 우리 모달 위에 오는 경우 어떻게?

> **해설**: 우리 모달이 `<dialog>` + `showModal()`로 Top Layer면 라이브러리가 *어떤 z-index를 쓰든* 우리 모달이 위. 또는 라이브러리를 우리 stacking context 안으로 옮기되 우리 SC를 더 위에 두기.

**Q3.** *z-index: 0과 z-index: auto*의 차이는?

> **해설**: 둘 다 같은 시각 z 위치지만, `z-index: 0`은 *stacking context 생성*, `auto`는 *생성하지 않음*. 이게 *형제 요소의 SC 격리 여부*를 갈라 결과에 영향 줄 수 있음.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-04_Stacking_Context-lightgrey?style=flat-square)](./04-stacking-context-creation.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-06_transform_페인트-brightgreen?style=flat-square)](./06-transform-paint-composite.md)

</div>
