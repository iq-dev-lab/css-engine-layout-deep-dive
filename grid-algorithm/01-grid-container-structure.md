# Grid 컨테이너 구조 — 명시적/암시적 트랙과 line·track·area·cell

---

## 🎯 핵심 질문

- Grid의 4가지 구성 요소(line / track / area / cell)는 정확히 무엇을 가리키는가?
- 명시적 트랙(`grid-template-*`)과 암시적 트랙(`grid-auto-*`)의 차이는 무엇인가?
- Grid 컨테이너 안에서 자식의 `display` 처리는 Flex와 어떻게 다른가?
- `grid` vs `inline-grid`는 어떻게 다른가?
- 자식이 `position: absolute`이면 grid 셀에 어떻게 참여하는가?

---

## 🔍 왜 이게 존재하는가

Flex는 1차원 분배입니다. *행과 열을 동시에 다루는 2차원 배치*는 따로 모델이 필요합니다. Grid는:
- 명시적 *트랙 정의*(가로/세로 칸 비율)
- 이름 기반 영역(`grid-template-areas`)
- 자동 배치(`grid-auto-flow`)
- 셀과 콘텐츠를 분리한 *셀별* 정렬

을 제공합니다.

---

## 😱 흔한 오해

### 오해 1: "Grid 셀은 자동으로 콘텐츠 크기에 맞춰진다"

`fr`이면 비율, `auto`면 콘텐츠 기반, `minmax(min-content, 1fr)`면 둘의 절충. 동작은 *트랙 사이징 알고리즘*에 따라 다르고 Ch4-02에서 상세.

### 오해 2: "`grid-template-areas`는 시각적 표현일 뿐"

영역 이름은 *실제 placement에 사용*됩니다. `.header { grid-area: header }`로 명시적 배치 가능. *시맨틱 마크업 순서와 시각 순서를 분리*할 수 있는 강력한 도구.

### 오해 3: "Grid 자식이 셀 안에서 자동 가운데 정렬된다"

기본값은 *stretch*. cell을 채웁니다. 가운데 정렬은 `justify-items: center` / `align-items: center` 또는 자식별 `justify-self` / `align-self`.

---

## ✨ 올바른 이해

### 4가지 구성 요소

```
Grid Line: 트랙 사이의 *경계선*. 컬럼 라인 1, 2, 3, ... / 로우 라인 1, 2, 3, ...
Grid Track: 두 인접 라인 사이의 *공간* (열 또는 행)
Grid Cell: 한 컬럼 트랙 × 한 로우 트랙이 만든 *최소 단위 박스*
Grid Area: 인접한 여러 cell을 묶은 *직사각형 영역*
```

```
┌───┬───┬───┐
│ A │ B │ C │  ← 셀
├───┼───┼───┤
│ D │ E │ F │
├───┼───┼───┤
│ G │ H │ I │
└───┴───┴───┘

A+B = 가로 영역, A+D = 세로 영역
```

### `grid` vs `inline-grid`

```css
.a { display: grid; }         /* 컨테이너 자체는 block-level */
.b { display: inline-grid; }  /* 컨테이너 자체는 inline-level */
```

내부 규칙은 같습니다. 부모 흐름에서의 *자기 박스 종류*만 다름.

### 명시적 vs 암시적 트랙

```css
.grid {
  display: grid;
  grid-template-columns: 200px 1fr 100px;   /* 명시적 컬럼 3개 */
  grid-template-rows: 50px 1fr;              /* 명시적 로우 2개 */
  
  /* 자식 수가 명시적 트랙을 넘으면 *암시적*으로 자동 생성 */
  grid-auto-rows: auto;                       /* 추가 행의 크기 */
  grid-auto-flow: row;                        /* 새 행을 추가하며 채움 */
}
```

자식 개수가 늘면 *암시적 트랙*이 자동 생성됩니다.

---

## 🔬 내부 동작 원리

### Grid 컨테이너 생성 시

```
1. grid-template-rows / grid-template-columns 파싱
   → 명시적 트랙 리스트
2. grid-template-areas 파싱 → 명시적 cell 좌표와 area 이름
3. 자식 순회
   - 명시 placement(grid-row, grid-column, grid-area)이 있으면 그 자리에
   - 없으면 grid-auto-flow에 따라 빈 cell 찾아 배치
4. 자식 수가 명시 트랙을 넘으면 grid-auto-* 으로 암시 트랙 생성
5. 트랙 사이징 알고리즘 실행 (Ch4-02)
6. 각 자식의 cell 좌표 확정 → 정렬 적용
```

### `position: absolute`인 자식

```
out of flow이지만 *grid placement는 살아있음*
  grid-area로 cell 지정 → 그 cell이 *컨테이닝 블록*이 됨
  명시 안 하면 padding box(전체 컨테이너)가 컨테이닝 블록
```

이게 강력한 패턴: 셀을 *positioned 컨테이너*로 활용해 그 안에 *bullet*이나 *오버레이*를 겹쳐 두는.

### 자식의 display blockification

Flex와 마찬가지로 grid item은 *blockify*되어 inline/inline-block 구분이 없어짐.

---

## 💻 실험으로 확인하기

### 실험 1: 기본 명시적 트랙

```html
<style>
  .grid {
    display: grid;
    grid-template-columns: 200px 1fr 100px;
    grid-template-rows: 50px 1fr;
    gap: 8px;
    border: 1px solid;
    padding: 8px;
    height: 200px;
  }
  .grid > div { background: lightblue; padding: 4px; }
</style>
<div class="grid">
  <div>A</div><div>B</div><div>C</div>
  <div>D</div><div>E</div><div>F</div>
</div>
```

DevTools > Elements > Layout > "Grid overlay"를 켜면 라인 번호와 트랙 경계가 시각화됩니다.

### 실험 2: 암시적 트랙

```html
<style>
  .grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-auto-rows: 60px;        /* 추가 행은 60px */
    gap: 8px;
  }
  .grid > div { background: lightblue; padding: 4px; }
</style>
<div class="grid">
  <div>1</div><div>2</div><div>3</div>
  <div>4</div><div>5</div><div>6</div>  <!-- 4번째 행 자동 생성 -->
  <div>7</div>                            <!-- 5번째 행 자동 생성 -->
</div>
```

### 실험 3: grid-template-areas

```html
<style>
  .layout {
    display: grid;
    grid-template-columns: 200px 1fr;
    grid-template-rows: 60px 1fr 40px;
    grid-template-areas:
      "header  header"
      "sidebar main"
      "footer  footer";
    gap: 8px;
    height: 400px;
  }
  .header  { grid-area: header;  background: pink; }
  .sidebar { grid-area: sidebar; background: lightyellow; }
  .main    { grid-area: main;    background: lightblue; }
  .footer  { grid-area: footer;  background: lightgreen; }
</style>
<div class="layout">
  <header class="header">Header</header>
  <aside class="sidebar">Sidebar</aside>
  <main class="main">Main</main>
  <footer class="footer">Footer</footer>
</div>
```

→ DOM 순서를 *시각 순서로부터 독립적으로* 둘 수 있음.

### 실험 4: absolute 자식

```html
<style>
  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    grid-template-rows: 100px 100px;
    gap: 8px;
    border: 1px solid;
    position: relative;
  }
  .grid > div { background: lightblue; }
  .overlay {
    grid-area: 1 / 2 / 2 / 3;   /* row 1, col 2 셀에 */
    position: absolute;
    top: 4px; right: 4px;
    background: red; color: white; padding: 2px 6px;
  }
</style>
<div class="grid">
  <div>A</div><div>B</div>
  <div>C</div><div>D</div>
  <div class="overlay">NEW</div>  <!-- B 셀 우측 상단에 -->
</div>
```

---

## ⚡ 성능 임팩트

- Grid 트랙 계산은 Flex 분배보다 더 비싸기 쉽습니다(2D 트랙 사이징, Ch4-02).
- `auto` 트랙은 *콘텐츠 측정*을 요구. 명시 길이(`px`, `fr`)가 더 가벼움.
- `grid-template-areas`는 *문자열 파싱 비용*이 미미하게 추가되지만 가독성 이득이 큼.

---

## 🤔 트레이드오프

| 선택 | 적합 |
|------|------|
| 명시적 트랙(`grid-template-columns`) | 정확한 레이아웃 |
| 암시적 트랙(`grid-auto-rows`) | 동적 콘텐츠 행 |
| areas | 시맨틱-시각 분리, 디자인 명확 |
| auto-fit/auto-fill | 반응형(Ch4-05) |
| Flexbox vs Grid | 1D면 Flex, 2D면 Grid |

---

## 📌 핵심 정리

```
구성 요소
  Line: 경계선
  Track: 라인 사이 공간(열/행)
  Cell: 트랙 교차점 최소 박스
  Area: 인접 셀의 사각형 묶음

명시적 트랙 = grid-template-rows/columns/areas
암시적 트랙 = grid-auto-rows/columns + grid-auto-flow

자식 배치
  명시 placement 우선 → 자동 배치 알고리즘
  position: absolute는 grid-area로 cell 지정 가능
```

---

## 🤔 생각해볼 문제

**Q1.** `grid-template-areas`에 `"a . b"`처럼 점이 있으면 무엇을 의미하나요?

> **해설**: 빈 셀(아무 영역에도 속하지 않음). 점 하나가 1셀이 아니라 *연속된 점들도 한 명칭*으로 묶이므로 `"a . . b"`는 가운데에 2칸짜리 빈 영역. 명시적으로 *spacer cell*을 만들 때 유용.

**Q2.** `grid-auto-flow: dense`는 어떤 동작인가요?

> **해설**: 빈 cell을 *적극적으로 채우려* 시도. 보통(`row`/`column`)은 위에서 아래로 순차 배치하다 빈 곳을 *건너뜀*. dense는 *뒷 아이템*이라도 빈 곳에 끼워넣음. 시각 순서가 DOM 순서와 달라질 수 있어 접근성 주의.

**Q3.** Grid 컨테이너 자체가 fit-content를 따르게 하려면?

> **해설**: `display: inline-grid`로 두면 컨테이너 자체가 *콘텐츠 크기*에 맞춰집니다(inline-level). 또는 `width: max-content`/`fit-content`로 명시.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-Ch3_흔한_함정-lightgrey?style=flat-square)](../flexbox-algorithm/05-common-pitfalls.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-02_트랙_사이징-brightgreen?style=flat-square)](./02-track-sizing-algorithm.md)

</div>
