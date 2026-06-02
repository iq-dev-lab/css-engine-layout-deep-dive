# Grid 정렬 — 셀(트랙)과 콘텐츠를 분리해서 다루기

---

## 🎯 핵심 질문

- `justify-content` / `align-content`는 *트랙 전체*를 어떻게 다루는가?
- `justify-items` / `align-items`는 *셀 안 콘텐츠*를 어떻게 정렬하는가?
- `justify-self` / `align-self` / `place-self`는 언제 부모 설정을 덮는가?
- `place-content` / `place-items`는 어떤 단축 속성인가?
- "트랙은 컨테이너 안에 있고, 콘텐츠는 트랙 안에 있다"는 멘탈 모델의 의미는?

---

## 🔍 왜 이게 존재하는가

Grid는 *두 단계 정렬*이 필요합니다.

1. **트랙 전체**를 컨테이너 안에서 어디로 (남는 공간이 있을 때)
2. **각 콘텐츠**를 자기 cell(또는 area) 안에서 어디로

Flex는 1번에 해당하는 게 `justify-content`/`align-content`고, *콘텐츠는 stretch가 기본*. Grid는 두 단계가 명확히 분리됩니다.

---

## 😱 흔한 오해

### 오해 1: "`justify-content`는 콘텐츠 정렬"

Grid에서 `justify-content`는 *트랙(컬럼들) 전체*의 정렬입니다. 콘텐츠는 `justify-items`/`justify-self`.

### 오해 2: "`align-items`만 알면 충분"

Grid는 *두 축* 모두 명시적입니다. `justify-*`(인라인 방향)와 `align-*`(블록 방향)를 다 다뤄야 정확.

### 오해 3: "`stretch`가 기본이라 항상 채워진다"

자식에 *명시 width/height*가 있으면 stretch가 무력화됩니다.

---

## ✨ 올바른 이해

### 8가지 정렬 속성 분류

| 분류 | 인라인 축 | 블록 축 | 단축 |
|------|----------|---------|------|
| **컨테이너 (트랙 전체)** | `justify-content` | `align-content` | `place-content` |
| **컨테이너 (콘텐츠 안 셀)** | `justify-items` | `align-items` | `place-items` |
| **아이템별** | `justify-self` | `align-self` | `place-self` |

> *인라인 축* = 글이 흐르는 방향(LTR은 좌→우), *블록 축* = 줄이 쌓이는 방향(보통 위→아래)

### content vs items vs self의 멘탈 모델

```
┌── Grid Container ─────────────────────┐
│                                       │
│  ┌── 트랙 묶음 ──┐ ← justify/align-content (전체 위치)
│  │              │
│  │  ┌─cell──┐   │
│  │  │ ▣     │   │ ← justify/align-items (콘텐츠 위치, 모든 cell)
│  │  └───────┘   │ ← justify/align-self (이 cell만 덮어쓰기)
│  │              │
│  └──────────────┘
└───────────────────────────────────────┘
```

### 값 7가지

```
start / end / center
stretch                   (콘텐츠가 cell을 채움 — items/self의 기본)
space-between             (트랙 사이 — content에서만 의미)
space-around
space-evenly
baseline / first baseline / last baseline   (텍스트 정렬)
```

---

## 🔬 내부 동작 원리

### 트랙 정렬 (justify/align-content)

```
컨테이너 가용 공간 - Σ track size - gaps = 남는 공간

남는 공간이 > 0이면 트랙들을 묶어서 어디로 보낼지
  start: 시작에
  end: 끝에
  center: 가운데
  space-*: 사이 분배
```

남는 공간이 없으면(트랙이 fr로 채워졌으면) `justify-content`는 무의미.

### 콘텐츠 정렬 (items / self)

```
각 cell 내부에서 자식 위치
  stretch: cell 전체 크기로 자식 늘림 (자식 width/height 없을 때)
  start/center/end: 자식 자기 크기 유지하며 위치
```

### items vs self 우선순위

```
items → 컨테이너의 *기본값*을 모든 자식에 적용
self  → 개별 자식이 자기 것만 덮어씀
```

캐스케이드 같이 *self가 더 강함*.

---

## 💻 실험으로 확인하기

### 실험 1: justify-content (트랙 전체)

```html
<style>
  .grid {
    display: grid;
    grid-template-columns: 80px 80px 80px;
    grid-gap: 8px;
    width: 400px;
    border: 1px solid;
    height: 80px;
    margin: 4px 0;
  }
  .grid > div { background: lightblue; }
</style>

<!-- 트랙 합 = 256. 남는 공간 = 144 -->
<div class="grid" style="justify-content: start">  <div>A</div><div>B</div><div>C</div></div>
<div class="grid" style="justify-content: center"> <div>A</div><div>B</div><div>C</div></div>
<div class="grid" style="justify-content: end">    <div>A</div><div>B</div><div>C</div></div>
<div class="grid" style="justify-content: space-between"><div>A</div><div>B</div><div>C</div></div>
```

→ 트랙들이 통째로 이동.

### 실험 2: justify-items (cell 안 콘텐츠)

```html
<style>
  .grid {
    display: grid;
    grid-template-columns: 100px 100px;
    grid-template-rows: 60px 60px;
    gap: 8px;
    border: 1px solid;
  }
  .grid > div { background: lightblue; }
  .a { justify-items: stretch; align-items: stretch; }  /* 기본 */
  .b { justify-items: center; align-items: center; }    /* 가운데 */
  .c { justify-items: end; align-items: start; }
</style>

<div class="grid a"><div>A</div><div>B</div><div>C</div><div>D</div></div>
<div class="grid b"><div>A</div><div>B</div><div>C</div><div>D</div></div>
<div class="grid c"><div>A</div><div>B</div><div>C</div><div>D</div></div>
```

→ cell 안에서 콘텐츠 위치 변화.

### 실험 3: self가 items 덮어쓰기

```html
<style>
  .grid {
    display: grid;
    grid-template-columns: repeat(3, 100px);
    grid-template-rows: 80px;
    gap: 4px;
    justify-items: stretch;
    align-items: stretch;
  }
  .grid > div { background: lightblue; }
  .pin { justify-self: end; align-self: end; background: pink; }
</style>
<div class="grid">
  <div>A</div>
  <div class="pin">B</div>
  <div>C</div>
</div>
```

→ B만 우측 하단에.

### 실험 4: place-* 단축

```html
<style>
  .center {
    display: grid;
    place-items: center;     /* justify-items + align-items */
    height: 200px;
    border: 1px solid;
  }
  .center > div { background: lightblue; padding: 8px; }
</style>
<div class="center">
  <div>완벽한 가운데 정렬</div>
</div>
```

> Flex보다 더 간단한 *가운데 정렬 한 줄*.

---

## ⚡ 성능 임팩트

- 정렬 계산은 가볍습니다.
- `stretch`는 cell 크기 측정에 의존(콘텐츠 안 측정과는 다름).
- 자식에 명시 width/height가 있으면 stretch가 무력화되어 *더 가벼움*.

---

## 🤔 트레이드오프

| 패턴 | 적합 |
|------|------|
| `place-items: center` | 1줄 가운데 정렬 |
| `place-content: center` | 트랙 자체를 가운데로 (전체 묶음) |
| `align-items: baseline` | 텍스트 정렬 |
| 자식별 `place-self` | 예외 정렬 |
| `justify-content: space-between` | 카드 행 간격 균등 |

---

## 📌 핵심 정리

```
3 × 2 구조
            인라인        블록
content :  justify-content  align-content   ← 트랙 전체
items   :  justify-items    align-items     ← 모든 콘텐츠
self    :  justify-self     align-self      ← 한 아이템 덮어쓰기

단축
  place-content / place-items / place-self
  → "block-axis inline-axis" 순서

기본값
  content: 트랙이 fr로 채우면 의미 없음
  items: stretch (자식 크기 명시 없으면 cell 채움)
```

---

## 🤔 생각해볼 문제

**Q1.** `place-items: center`가 *왜* 그렇게 강력한가요?

> **해설**: 두 단계(*트랙 사이즈*와 *콘텐츠 정렬*)이 명확히 분리되어 있어 *한 줄로 셀 중앙*에 콘텐츠를 둘 수 있습니다. Flex의 `justify-content: center; align-items: center`보다 더 단축됨.

**Q2.** `justify-content: space-between`이 적용 안 되는 경우는?

> **해설**: 트랙이 *fr*로 컨테이너를 다 채우면 *남는 공간이 0*이라 space-between은 효과 없음. 명시 트랙 폭이 작아 *남는 공간*이 있을 때만 의미.

**Q3.** baseline 정렬을 grid에서 쓰면?

> **해설**: cell 안 텍스트의 *baseline을 행 단위로 정렬*. 폼 레이블/입력 행에 유용. `align-items: baseline` 또는 `align-self: baseline`.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-03_배치-lightgrey?style=flat-square)](./03-placement-line-area-span.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-05_반응형_Grid-brightgreen?style=flat-square)](./05-responsive-grid-autofit.md)

</div>
