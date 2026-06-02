# Grid 배치 — line · area · span · auto-placement

---

## 🎯 핵심 질문

- `grid-row: 2 / 4` / `grid-column: 1 / span 2` / `grid-area: header` 세 방식의 우선순위는?
- 음수 라인 번호(`grid-column: -1 / -2`)는 어떻게 해석되는가?
- `grid-auto-flow`의 row/column/dense는 어떤 알고리즘으로 빈 cell을 채우는가?
- 명시 placement된 아이템과 자동 배치되는 아이템이 섞이면 순서가 어떻게 되는가?
- 같은 cell에 두 아이템이 겹치면 *stacking 순서*는 어떻게 결정되는가?

---

## 🔍 왜 이게 존재하는가

자식 N개를 *어디에* 둘 것인지 결정해야 합니다. 명시(`grid-area`)와 자동 배치(`grid-auto-flow`) 두 가지 경로가 공존합니다.

---

## 😱 흔한 오해

### 오해 1: "라인 번호는 1부터 시작하지만 셀 번호와 같다"

라인은 *경계선*이라 한 트랙은 *두 라인*(시작과 끝)을 가집니다. 3-컬럼 그리드는 라인 1, 2, 3, 4가 있고 *트랙*은 3개.

### 오해 2: "`span 2`는 트랙 2개를 차지한다"

맞습니다. `grid-column: 1 / span 2`는 라인 1에서 시작해 2 트랙을 차지(라인 3에서 끝).

### 오해 3: "자동 배치는 DOM 순서대로 빈 cell에 채운다"

`grid-auto-flow: dense`이면 *순서가 깨질 수 있음*. 그리고 *명시 placement된 아이템은 자기 자리에 먼저 가고*, 나머지가 자동 배치 풀에서 배치됨.

---

## ✨ 올바른 이해

### 배치 표기법

```css
/* 라인 번호로 */
.a { grid-row: 1 / 3; grid-column: 2 / 4; }

/* span 키워드 */
.b { grid-column: 1 / span 2; }            /* 라인 1에서 2칸 */
.c { grid-column: span 2 / -1; }           /* 끝에서 2칸 */

/* 단축형 grid-area: row-start / col-start / row-end / col-end */
.d { grid-area: 1 / 1 / 3 / 2; }

/* 영역 이름 */
.e { grid-area: header; }

/* 라인에 이름 부여 가능 */
.grid {
  grid-template-columns: [main-start] 1fr [main-end];
}
.f { grid-column: main-start / main-end; }
```

### 음수 라인 번호

```
양수: 1, 2, 3, ... (시작 라인부터)
음수: -1, -2, -3, ... (끝 라인부터)

5-컬럼 그리드:
  라인 양수: 1, 2, 3, 4, 5, 6
  라인 음수: -6, -5, -4, -3, -2, -1

grid-column: 1 / -1  → 첫 라인에서 마지막 라인까지 = 전체 행
```

### auto-placement 알고리즘 (단순화)

```
grid-auto-flow: row (기본):
  1. 명시 placement 아이템을 먼저 자기 자리에 둠
  2. 남은 아이템을 DOM 순서대로:
     - cursor를 (1,1)에 두고 시작
     - 첫 빈 cell을 찾아 배치
     - cursor를 그 다음 cell로
     - 같은 행에서 못 찾으면 다음 행으로

dense:
  - cursor를 항상 (1,1)부터 재탐색
  - 빈 cell을 *최대한 채움*
  - DOM 순서가 시각 순서와 어긋날 수 있음

column / column dense:
  - 행 대신 열을 따라 진행
```

---

## 🔬 내부 동작 원리

### 명시 + 자동 혼합

```html
<div class="grid">
  <div>1</div>
  <div style="grid-column: 3 / 4; grid-row: 2 / 3">explicit</div>
  <div>3</div>
  <div>4</div>
</div>

<style>
  .grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 4px; }
  .grid > div { background: lightblue; }
</style>
```

처리:
1. `explicit`이 (row 2, col 3)에 자리잡음
2. 다른 아이템들이 DOM 순서대로 (1,1), (1,2), (1,3) 빈 자리에 → 자동으로 row 1 채움
3. 4번 아이템은 (2,1)에 배치

### dense 알고리즘

```
items: A(span 2), B, C, D(span 2), E

row (sparse):
  A:  (1,1)-(1,2)
  B:  (1,3)
  C:  (2,1)
  D:  (2,2)-(2,3)
  E:  (3,1)

row dense:
  A:  (1,1)-(1,2)
  B:  (1,3)
  C:  (2,1)      ← cursor 재탐색
  D:  (2,2)-(2,3)
  E:  (3,1)
  → 이 경우는 같지만, 빈 공간이 있을 때 차이가 두드러짐
```

### stacking — 같은 cell에 여러 아이템

```
같은 area에 명시적으로 여러 자식을 두면 겹침
stack 순서: 일반 stacking 규칙 (DOM 순서, z-index)
```

이게 *오버레이 패턴*의 기반.

---

## 💻 실험으로 확인하기

### 실험 1: 라인 번호와 span

```html
<style>
  .grid {
    display: grid;
    grid-template-columns: repeat(4, 60px);
    grid-template-rows: repeat(3, 60px);
    gap: 4px;
    border: 1px solid;
  }
  .grid > div { background: lightblue; padding: 4px; text-align: center; }
  .a { grid-column: 1 / 3; background: pink; }
  .b { grid-column: 3 / span 2; background: lightyellow; }
  .c { grid-row: 2 / 4; grid-column: 1 / 2; background: lightgreen; }
  .d { grid-column: -3 / -1; }     /* 끝에서 2번째 라인부터 끝까지 */
</style>
<div class="grid">
  <div class="a">A</div>
  <div class="b">B</div>
  <div class="c">C</div>
  <div>X</div><div>Y</div><div class="d">D</div>
</div>
```

### 실험 2: dense vs sparse

```html
<style>
  .grid {
    display: grid;
    grid-template-columns: repeat(4, 60px);
    grid-auto-rows: 60px;
    gap: 4px;
    border: 1px solid;
    margin-bottom: 8px;
  }
  .grid > div { background: lightblue; padding: 4px; text-align: center; }
  .big { grid-column: span 2; background: pink; }
</style>

<!-- sparse: 빈 cell이 생김 -->
<div class="grid">
  <div>1</div>
  <div class="big">2 (span 2)</div>
  <div>3</div>
  <div>4</div>
  <div class="big">5 (span 2)</div>
  <div>6</div>
</div>

<!-- dense: 빈 cell이 채워짐 -->
<div class="grid" style="grid-auto-flow: row dense">
  <div>1</div>
  <div class="big">2 (span 2)</div>
  <div>3</div>
  <div>4</div>
  <div class="big">5 (span 2)</div>
  <div>6</div>
</div>
```

### 실험 3: 같은 cell에 겹치기

```html
<style>
  .stack { display: grid; grid-template-columns: 1fr; grid-template-rows: 200px; }
  .stack > * { grid-area: 1 / 1; }    /* 모두 같은 cell */
  .bg { background: linear-gradient(45deg, pink, lightblue); }
  .overlay { background: rgba(0,0,0,0.4); color: white; display: grid; place-items: center; }
</style>
<div class="stack">
  <img class="bg" alt="">
  <div class="overlay">Hero Title</div>
</div>
```

---

## ⚡ 성능 임팩트

- placement 자체는 가볍습니다.
- `dense`는 빈 cell 재탐색으로 약간 더 비싸지만 *수십 아이템 수준*에서는 무의미.
- 명시 placement는 측정/배치를 단순화해 성능에 도움.

---

## 🤔 트레이드오프

| 패턴 | 적합 |
|------|------|
| 라인 번호 명시 | 정확한 픽셀 단위 레이아웃 |
| 영역 이름 (`grid-area: header`) | 시맨틱-시각 분리, 디자인 명확 |
| 자동 배치 | 아이템 수 가변 |
| `dense` | 갤러리·메이슨리 유사 |
| 같은 cell 스택 | 히어로 오버레이, 비율 박스 안 콘텐츠 |

---

## 📌 핵심 정리

```
배치 방법
  라인 번호: grid-row: 1 / 3
  span:      grid-column: 1 / span 2
  영역 이름:  grid-area: header

음수 라인 = 끝부터 카운트, -1이 마지막

자동 배치
  명시 → 자동 순서로 처리
  sparse: 빈 cell이 생길 수 있음
  dense: 빈 cell 적극 채움 (DOM 순서 어긋남 주의)

같은 cell 여러 자식 = 겹침 → 스택 순서 (DOM, z-index)
```

---

## 🤔 생각해볼 문제

**Q1.** `grid-column: 1 / -1`이 항상 전체 행 폭을 차지하나요?

> **해설**: 명시 트랙 범위 내에서는 yes. 하지만 *암시 트랙*이 있으면 `-1`은 *명시 마지막 라인*까지만이고 암시 영역은 안 잡힙니다. 명시 + 암시가 섞이면 *명시적으로 마지막 라인 번호*를 쓰거나 `grid-column: 1 / span 9999` 같은 트릭을 쓰기도.

**Q2.** dense 사용 시 접근성 측면 주의점은?

> **해설**: DOM 순서(읽기 순서, 탭 순서)와 시각 순서가 어긋날 수 있어 *스크린리더 사용자*에게 혼란. 시각만 가지런하고 의미 흐름이 깨질 수 있어 *DOM 순서가 의미 있는 콘텐츠*에는 권장 X. 갤러리처럼 *순서 의미 없는* 케이스에 적합.

**Q3.** `grid-area: header / sidebar` 같은 표기는 가능한가요?

> **해설**: 영역 이름은 *하나의 직사각형 영역*만 가리킵니다. 여러 영역을 합쳐 가리킬 수는 없습니다(서로 인접해도). 그게 필요하면 *영역을 처음부터 합쳐서* `grid-template-areas`에 정의하거나, 라인 번호로 직접 지정.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-02_트랙_사이징-lightgrey?style=flat-square)](./02-track-sizing-algorithm.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-04_정렬-brightgreen?style=flat-square)](./04-grid-alignment.md)

</div>
