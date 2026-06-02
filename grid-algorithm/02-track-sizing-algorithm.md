# 트랙 사이징 알고리즘 — base size → growth limit → fr 분배

---

## 🎯 핵심 질문

- `1fr 2fr`는 정확히 어떤 단계로 계산되는가?
- `auto`, `min-content`, `max-content`, `minmax()`는 각각 어떤 값을 만드는가?
- `fr` 단위가 *마지막 패스*에서 분배되는 이유와 그 동작은?
- `minmax(min-content, 1fr)`이 `1fr`과 다르게 동작하는 이유는?
- 컨테이너가 *indefinite size*일 때 트랙 사이징은 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

Flex처럼 한 번 분배로 안 끝납니다. Grid는 *2D 트랙*이라 행과 열을 각각 풀어야 하고, 트랙 사이징 함수도 여러 종류(고정/콘텐츠/fr)가 섞입니다. 명세는 이를 *3-pass* 알고리즘으로 정의합니다.

---

## 😱 흔한 오해

### 오해 1: "`1fr 1fr`은 항상 정확히 반반이다"

콘텐츠 최소 크기가 컨테이너의 50%보다 크면 *그 트랙이 더 넓어집니다*. 정확한 균등을 원하면 `minmax(0, 1fr)`.

### 오해 2: "`auto`는 콘텐츠 크기"

`auto`는 일반 트랙에서는 `minmax(auto, auto)`로 동작합니다. 사이징은 *max-content*에 가깝되 fr 트랙과 함께면 *남는 공간을 fr이 가져가고 auto는 콘텐츠 기반*.

### 오해 3: "`fr`은 비율이다"

비율이지만 *남는 공간의 비율*입니다. 트랙 *전체의 비율*이 아니라 *분배 가능한 공간*만 fr 비율로 나눔.

---

## ✨ 올바른 이해

### 트랙 사이징 함수 종류

| 함수 | 의미 |
|------|------|
| `<length>` (예: 200px) | 고정 |
| `<percentage>` | 컨테이너 대비 % |
| `auto` | 콘텐츠 기반(상황에 따라 grow) |
| `min-content` | 콘텐츠의 *최소 폭*(단어 단위) |
| `max-content` | 콘텐츠의 *최대 폭*(줄바꿈 없이) |
| `fit-content(<length>)` | `min(max-content, max(min-content, length))` |
| `minmax(<min>, <max>)` | 최소/최대 사이 |
| `<flex>` (1fr, 2fr) | 분배 가능한 공간을 fr 비율로 |

### 3-pass 알고리즘 (단순화)

```
Pass 1: 각 트랙의 base size 결정
  - 고정 길이 → 그 값
  - 콘텐츠 기반(auto, min-content 등) → 콘텐츠 측정
  - fr → 일단 0

Pass 2: growth limit 결정
  - 고정 길이 → 같은 값
  - 콘텐츠 기반 → max-content
  - fr → infinity (제한 없음)

Pass 3: 남은 공간 분배
  - 컨테이너 가용 공간 - Σ base size
  - 첫째로: growth limit까지 자라야 할 트랙들 키움
  - 둘째로: fr 트랙들이 남은 공간을 비율로 가져감
```

### `1fr` vs `minmax(0, 1fr)` 차이

```css
/* 균등 분배 — 콘텐츠 최소 크기가 트랙 폭보다 크면 트랙이 더 넓어짐 */
grid-template-columns: 1fr 1fr 1fr;

/* 강제 균등 — 콘텐츠가 잘리거나 overflow되더라도 항상 1/3씩 */
grid-template-columns: minmax(0, 1fr) minmax(0, 1fr) minmax(0, 1fr);
```

`1fr`은 implicit `minmax(auto, 1fr)`. min이 `auto`라 콘텐츠 최소 폭을 보호합니다. `minmax(0, 1fr)`은 min을 0으로 해제해 *콘텐츠 기반 확장*을 방지.

### indefinite size 컨테이너

```
컨테이너 width가 auto/콘텐츠 기반일 때
  fr 트랙은 0(또는 콘텐츠 기반)이 됨
  → 컨테이너가 콘텐츠로 자란 후 fr 분배가 자명해짐
```

부모가 fixed가 아니면 fr이 의도와 달리 동작할 수 있음 → *그 때는 부모에 명시 width 또는 max-width* 필요.

---

## 🔬 내부 동작 원리

### 예제 1: `1fr 2fr`, 컨테이너 600px

```
Pass 1: base size = 0, 0  (fr 트랙은 0에서 시작)
Pass 2: growth limit = ∞, ∞
Pass 3: 남은 공간 = 600
        fr 비율 1:2 = 3개 fr 단위
        분배: 200, 400
결과: 200, 400
```

### 예제 2: `auto 1fr`, auto 트랙 콘텐츠 = 100px, 컨테이너 600px

```
Pass 1: base = 100 (콘텐츠), 0
Pass 2: growth = max-content (예: 150), ∞
Pass 3: 남은 = 600 - 100 = 500
        auto 트랙은 growth limit까지 자랄지 정책에 따라(보통 안 자라거나 일부)
        fr 트랙이 남은 500 가져감
결과: 100, 500 (또는 auto가 약간 더 자란 후 fr가 나머지)
```

### 예제 3: `1fr 1fr` + 한쪽 콘텐츠가 길어 250px 필요, 컨테이너 400px

```
implicit minmax(auto, 1fr) 적용
Pass 1: auto min 적용 → 콘텐츠 min = 250, 50
Pass 2: 각자 ∞
Pass 3: 남은 = 400 - 300 = 100
        fr 1:1 분배 → +50, +50
결과: 300, 100  ← 1:1이 아님!

minmax(0, 1fr)로 강제 균등하면
Pass 1: base = 0, 0
Pass 3: 남은 = 400, 1:1 → 200, 200
결과: 200, 200 (콘텐츠는 overflow)
```

---

## 💻 실험으로 확인하기

### 실험 1: 콘텐츠가 균등을 깨는 경우

```html
<style>
  .a, .b {
    display: grid;
    grid-template-columns: 1fr 1fr;
    width: 400px;
    border: 1px solid;
    margin: 4px 0;
  }
  .b { grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); }
  .a > div, .b > div { background: lightblue; padding: 4px; }
</style>

<!-- 균등 깨짐 -->
<div class="a">
  <div>antidisestablishmentarianism</div>
  <div>short</div>
</div>

<!-- 강제 균등(콘텐츠 잘림 가능) -->
<div class="b">
  <div style="overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">antidisestablishmentarianism</div>
  <div>short</div>
</div>
```

### 실험 2: minmax로 안전선

```html
<style>
  .grid {
    display: grid;
    grid-template-columns: minmax(150px, 300px) 1fr minmax(80px, 120px);
    gap: 8px;
    border: 1px solid;
  }
</style>
<div class="grid">
  <div>Side</div>
  <div>Main</div>
  <div>Action</div>
</div>
```

→ 컨테이너 폭에 따라 사이드는 150~300, 액션은 80~120, 메인이 나머지.

### 실험 3: repeat()와 minmax

```html
<style>
  .grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 8px;
  }
</style>
<div class="grid">
  <div>A</div><div>B</div><div>C</div>
</div>
```

### 실험 4: auto 트랙

```html
<style>
  .grid {
    display: grid;
    grid-template-columns: auto 1fr auto;
    gap: 8px;
    border: 1px solid;
  }
  .grid > div { background: lightblue; padding: 4px; }
</style>
<div class="grid">
  <div>Label</div>
  <div>Content</div>
  <div>Action</div>
</div>
```

→ Label과 Action은 콘텐츠 크기, Content가 남은 공간 다 가져감.

---

## ⚡ 성능 임팩트

| 트랙 함수 | 비용 |
|----------|------|
| `<length>` | 무측정, 가장 빠름 |
| `fr` | 측정 X, 분배만 |
| `auto` / `min-content` / `max-content` | 콘텐츠 측정 필요 |
| `fit-content(<length>)` | 측정 필요 |
| `minmax(auto, 1fr)` | min이 auto면 측정 |
| `minmax(0, 1fr)` | 측정 없음 |

→ 대용량 리스트에는 `minmax(0, 1fr)`과 명시 길이가 측정 비용을 가장 줄임.

---

## 🤔 트레이드오프

| 패턴 | 적합 |
|------|------|
| `1fr 1fr 1fr` | 콘텐츠 균등 + 콘텐츠 보호 |
| `minmax(0, 1fr) ...` | 강제 균등 + 잘림 허용 |
| `auto 1fr auto` | 양 끝 콘텐츠 크기, 가운데 채움 |
| `minmax(min, max)` | 반응형 안전선 |
| `fit-content(200px)` | 콘텐츠 크기 + 상한 |

---

## 📌 핵심 정리

```
3-pass
  1. base size  (고정/콘텐츠/fr=0)
  2. growth limit  (max-content/∞)
  3. 남은 공간 fr 비율 분배

fr 분해
  fr = "남은 공간"의 비율
  암묵 minmax(auto, fr) → 콘텐츠 보호
  강제 균등하려면 minmax(0, fr)

auto / min-content / max-content
  콘텐츠 측정 → 성능 비싸짐 → 가능하면 명시 길이 또는 fr

indefinite container size에서는 fr이 0/콘텐츠 폴백
```

---

## 🤔 생각해볼 문제

**Q1.** `repeat(auto-fill, minmax(200px, 1fr))`는 어떻게 동작하나요?

> **해설**: 컨테이너 폭에 맞춰 *200px 이상의 트랙을 가능한 만큼* 만듭니다. 남는 공간은 fr로 분배. 미디어쿼리 없는 반응형의 대표 패턴(Ch4-05).

**Q2.** `subgrid` 트랙은 어떻게 사이징되나요?

> **해설**: subgrid는 *부모 트랙 사이즈를 따라감*. 자기 자체로 사이징을 다시 하지 않습니다. 이게 카드 내부 요소를 카드 간 일관 정렬시키는 핵심(Ch4-06).

**Q3.** Grid 컨테이너의 width가 `auto`(인디피니트)일 때 `fr` 트랙은 어떻게 되나요?

> **해설**: 분배할 *남은 공간*이 정의 안 되어 fr 트랙은 사실상 0 또는 콘텐츠 폴백. 컨테이너를 *수치적으로* 결정 가능하게 해야 fr이 의미 있어집니다(부모에 width 등).

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-01_Grid_컨테이너_구조-lightgrey?style=flat-square)](./01-grid-container-structure.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-03_배치-brightgreen?style=flat-square)](./03-placement-line-area-span.md)

</div>
