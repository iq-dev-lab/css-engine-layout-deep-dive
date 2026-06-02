# 모던 함수 — :has() · clamp() · aspect-ratio · gap

---

## 🎯 핵심 질문

- `:has()`는 어떻게 "부모 선택자"가 되며, 캐스케이드 성능에 어떤 영향을 주는가?
- `clamp(min, preferred, max)`는 *언제 어떤 값*을 계산하는가?
- `aspect-ratio`는 *어떻게* 이미지 로딩 전에 공간을 예약하는가?
- gap의 등장으로 사라진 *마진 트릭들*은?
- `min()`, `max()`는 미디어쿼리를 *어떻게 대체*할 수 있는가?

---

## 🔍 왜 이게 존재하는가

옛 CSS의 표현력 한계로 *JS hack*이나 *마진 트릭*에 의존하던 패턴들이 모던 함수들로 깔끔히 대체됩니다.

---

## 😱 흔한 오해

### 오해 1: "`:has()`는 비싸서 쓰면 안 된다"

옛날 의견. 현재 브라우저는 `:has()` 매칭을 *최적화*해 일반 사용에서 인지 가능한 비용 없음. 다만 *극단적*(모든 div마다 :has(...))은 회피.

### 오해 2: "`clamp()`는 미디어쿼리 대용"

부분적으로. *연속적 비례*는 clamp가 좋고, *구간별 도약*은 미디어쿼리가 자연스러움.

### 오해 3: "`aspect-ratio`는 padding-bottom 트릭과 같다"

결과는 비슷하지만 *문법이 단순*하고 *콘텐츠가 비율을 깨도록 자라는 동작*이 더 자연스러움.

---

## ✨ 올바른 이해

### `:has()` — 부모 선택자

```css
/* 자식에 .featured가 있는 .card */
.card:has(.featured) { border: 2px solid gold; }

/* 빈 ul */
ul:has(li:nth-child(2)) { /* 2개 이상 항목 있는 ul */ }

/* 다음 형제 기반 (~ 결합자와 함께) */
label:has(+ input:invalid) { color: red; }

/* 자손 비교 */
article:has(h1, h2) { padding: 16px; }
```

```
특이성: :has(인자) → 인자 중 최대
:not(), :is()와 같은 규칙
```

### `clamp(min, preferred, max)`

```css
font-size: clamp(1rem, 4vw + 1rem, 3rem);
```

- 뷰포트 작을 때: `min`
- 뷰포트 크면서 preferred가 max 미만: `preferred`
- 너무 크면: `max`

```css
width: clamp(200px, 50%, 600px);
padding: clamp(8px, 2vw, 24px);
```

미디어쿼리 *수 개를 한 줄로* 대체. 단점은 *디버깅 어려움*(특정 값 조건 추적).

### `aspect-ratio`

```css
.thumbnail {
  width: 100%;
  aspect-ratio: 16 / 9;     /* height 자동 = width × 9/16 */
}

.square { aspect-ratio: 1; }   /* 정사각형 */
.banner { aspect-ratio: 3; }   /* 3:1 */
```

```
이미지 로딩 전에 *공간 예약* → CLS(Ch7-03) 방지
콘텐츠가 비율을 깨면? 콘텐츠 따라 자라거나 잘림(min-height: auto 영향)
```

옛 트릭: `padding-bottom: 56.25%` (16/9) + absolute 자식 → `aspect-ratio`가 *훨씬 깔끔*.

### `gap` — 마진 트릭의 종말

```css
/* 옛 방법 */
.grid > * { margin: 8px; }
.grid { margin: -8px; }     /* 컨테이너 가장자리 음수로 상쇄 */

/* 모던 */
.grid { display: flex; gap: 16px; }
.grid { display: grid; gap: 16px; }
.grid { display: block; }     /* gap은 flex/grid에서만, 옛 block은 미적용. CSS gap-for-block-flow가 표준화 진행 중 */
```

→ "lobotomized owl"(`* + *`)과 음수 마진 hack 모두 *불필요*.

### `min()` / `max()` — 단위 혼합

```css
width: min(100%, 600px);   /* 둘 중 *작은 값* */
font-size: max(1rem, 1.5vw); /* 둘 중 *큰 값* */
```

여러 단위를 *조건 없이 같은 자리에서 비교*. 미디어쿼리 분기보다 *부드러움*.

---

## 🔬 내부 동작 원리

### `:has()` 최적화

```
브라우저는 right-to-left 매칭이지만 :has()는 *내부에서 정방향* 검사
변경 추적:
  자식이 추가/제거되면 부모의 :has() 매칭 재평가
  → 변경 범위가 트리 위로 살짝 번질 수 있음
  → 일반 케이스에선 큰 차이 없음
```

### `clamp()` 계산

```
clamp(MIN, PREFERRED, MAX)
  = max(MIN, min(PREFERRED, MAX))
  = "MIN과 MAX 사이로 PREFERRED를 클램프"
```

`PREFERRED`에 *뷰포트 단위*나 *컨테이너 단위*를 넣으면 *연속적 적응*.

### `aspect-ratio` 사이징

```
1) 명시 width 있고 height auto: height = width × ratio_invert
2) 명시 height 있고 width auto: width = height × ratio
3) 양쪽 auto: intrinsic + ratio 보정
4) 콘텐츠가 더 크면: min-height 영향으로 자람 (or overflow)
```

---

## 💻 실험으로 확인하기

### 실험 1: :has() 부모 분기

```html
<style>
  .card { padding: 16px; border: 1px solid; margin: 4px 0; }
  .card:has(.warning) { border-color: red; background: #fee; }
  .card:has(img) { display: grid; grid-template-columns: auto 1fr; gap: 12px; }
</style>

<div class="card"><h3>일반</h3><p>본문</p></div>
<div class="card"><h3>경고</h3><p class="warning">! 경고</p></div>
<div class="card"><img src="https://via.placeholder.com/60"><div><h3>이미지</h3></div></div>
```

→ 한 클래스 .card로 *3가지 다른 모양*.

### 실험 2: clamp 유동 타이포

```html
<style>
  body { font-size: clamp(14px, 1vw + 0.5rem, 20px); }
  h1 { font-size: clamp(1.5rem, 5vw, 3rem); }
</style>

<h1>유동적 제목</h1>
<p>창 폭을 바꾸며 글자 크기가 부드럽게 변하는지 확인하세요.</p>
```

### 실험 3: aspect-ratio로 CLS 방지

```html
<style>
  .img-wrap {
    width: 100%;
    aspect-ratio: 16/9;
    background: lightgrey;     /* 로딩 중 placeholder */
  }
  .img-wrap img { width: 100%; height: 100%; object-fit: cover; display: block; }
</style>

<div class="img-wrap">
  <img src="https://via.placeholder.com/1600x900" alt="">
</div>
```

→ 이미지가 늦게 로드돼도 *자리 차지가 변하지 않음*.

### 실험 4: gap 한 줄

```html
<style>
  .stack { display: flex; flex-direction: column; gap: 16px; }
  .row { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; }
</style>

<div class="stack">
  <div>A</div><div>B</div><div>C</div>
</div>
<div class="row">
  <div>X</div><div>Y</div><div>Z</div>
</div>
```

→ 마진/네거티브 마진 트릭 없이 일관된 간격.

### 실험 5: min()으로 모바일 안전

```html
<style>
  .container {
    width: min(100% - 32px, 1200px);   /* 1200 이하면 100%-32px, 이상이면 1200 */
    margin-inline: auto;
  }
</style>

<div class="container">콘텐츠</div>
```

→ 양 옆 16px 여백 보장하면서 1200px 최대 폭. 미디어쿼리 0줄.

---

## ⚡ 성능 임팩트

| 함수 | 비용 |
|------|------|
| `:has()` | 옛날엔 비쌌으나 *현대 브라우저는 최적화됨*. 일반 사용 OK |
| `clamp()` | 매 변경마다 가벼운 비교 |
| `aspect-ratio` | 사이징 한 줄, 매우 가벼움 |
| `gap` | margin 합산보다 *간단* |
| `min()` / `max()` | 가벼움 |

→ 거의 모두 *옛 hack보다 가볍거나 같음*.

---

## 🤔 트레이드오프

| 패턴 | 적합 | 단점 |
|------|------|------|
| `:has()` | 부모 분기, 자식 의존 스타일 | *극단적* 사용 시 평가 비용 |
| `clamp()` | 유동 타이포·패딩 | 디버깅 어려움 |
| `aspect-ratio` | 이미지·비디오 비율 | 콘텐츠가 비율 깨면 동작 미묘 |
| `gap` | 모든 새 코드 | 옛 코드 호환 시 fallback 필요 |
| `min()`/`max()` | 단위 혼합 안전선 | 가독성 약간 떨어짐 |

---

## 📌 핵심 정리

```
:has(...)   → 부모 선택자. 자식 조건에 따라 부모 스타일
clamp(MIN, PREF, MAX) → 사이 값 강제. 미디어쿼리 다수 대체
aspect-ratio: W / H   → 박스 비율 + CLS 방지
gap                   → margin 트릭 종말
min(a, b) / max(a, b) → 단위 혼합 안전선

모두 모던 브라우저 지원 (2022~2023+)
"옛 hack을 모르는 게 좋다"는 신호 — 깨끗한 길로
```

---

## 🤔 생각해볼 문제

**Q1.** `:has()`로 *체크박스 체크 시 부모 카드 스타일링*을 하려면?

> **해설**: `.card:has(input:checked) { background: lightblue; }`. 옛 방식은 JS로 부모에 class 토글이 필요했음. 이제 CSS만으로 가능.

**Q2.** clamp의 *PREFERRED 값*에 음수 단위를 섞을 수 있나요?

> **해설**: 가능. `clamp(1rem, 0.5rem + 2vw, 2rem)`처럼 *덧셈/뺄셈*도 됨. `calc()`가 자동 적용된 효과. 단 결과가 음수가 되지 않도록 주의.

**Q3.** aspect-ratio와 `<img>`의 `width`/`height` 속성은 어떻게 협력하나요?

> **해설**: HTML width/height 속성이 있으면 브라우저가 *intrinsic ratio*를 *로딩 전에* 알아 *aspect-ratio 자동 적용*. 별도 CSS aspect-ratio 없이도 자리 예약. 모던 권장: `<img width="1600" height="900" src="...">` + CSS `width: 100%; height: auto;`.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-02_Container_Queries-lightgrey?style=flat-square)](./02-container-queries.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-04_본질적_반응형-brightgreen?style=flat-square)](./04-intrinsic-responsive-design.md)

</div>
