# Subgrid — 중첩 그리드가 부모 트랙을 공유

---

## 🎯 핵심 질문

- `subgrid`는 *어떤 사이즈 결정 단계*에서 부모 트랙을 따라가는가?
- 카드 내부 요소(제목, 본문, 액션)를 *카드 간 정렬*하려면 왜 subgrid가 필요한가?
- subgrid가 행과 열 *동시*에 가능한가? 한쪽만 가능한가?
- subgrid가 미지원 환경에서 폴백 전략은?
- subgrid와 `display: contents`의 결과 차이는?

---

## 🔍 왜 이게 존재하는가

### 문제: 카드 내부 요소가 카드별로 어긋남

```html
<div class="cards">
  <article>
    <h3>제목 짧음</h3>
    <p>본문</p>
    <button>액션</button>
  </article>
  <article>
    <h3>제목이 두 줄로 늘어남<br>두 번째 줄</h3>
    <p>긴 본문<br>여러 줄</p>
    <button>액션</button>
  </article>
</div>
```

카드 내부의 `<h3>` 높이가 카드마다 달라 `<p>`나 `<button>`의 *세로 위치*가 어긋납니다. CSS만으로는 *카드 간*에서 동일 행을 맞추기 어렵습니다.

### 해결: 부모 그리드의 트랙을 자식이 *공유*

```css
.cards { display: grid; }                              /* 카드 전체 */
.cards article { display: grid; grid-template-rows: subgrid; }
/* article의 행은 부모 행과 같음 → 자식 요소가 부모 트랙에 정렬 */
```

---

## 😱 흔한 오해

### 오해 1: "subgrid는 새 트랙을 만든다"

만들지 *않습니다*. 부모 트랙을 *상속*합니다. 그래서 자기 자식 요소들이 부모 트랙 라인에 정렬됩니다.

### 오해 2: "`grid-template-columns: subgrid`가 부모 컬럼을 *전부* 가져온다"

부모 트랙 중 자기가 차지하는 *cell 범위*에 해당하는 트랙만 가져옵니다. `grid-column: 2 / 5`면 부모 컬럼 2~5만.

### 오해 3: "subgrid는 행과 열 동시 적용"

각각 별개. `grid-template-rows: subgrid`와 `grid-template-columns: subgrid`를 *둘 다 명시*해야 둘 다 적용.

---

## ✨ 올바른 이해

### 문법

```css
.parent {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  grid-template-rows: auto auto auto;
}

.child {
  grid-column: 1 / 4;          /* 부모의 컬럼 1~4 차지 */
  display: grid;
  grid-template-columns: subgrid;   /* 자기 컬럼이 부모 컬럼 1~3을 그대로 */
  grid-template-rows: subgrid;      /* (선택) 행도 */
}
```

### 카드 정렬 패턴

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  grid-template-rows: auto 1fr auto;   /* 제목 / 본문 / 액션 */
  gap: 16px;
}

.card {
  display: grid;
  grid-row: span 3;
  grid-template-rows: subgrid;          /* 카드의 행이 부모 행과 일치 */
}
```

→ 모든 카드의 제목/본문/액션이 *세로 라인을 공유*. 카드별 콘텐츠 길이 달라도 액션 버튼이 같은 줄에 정렬.

---

## 🔬 내부 동작 원리

### 트랙 사이징 단계에서

```
1. 부모 그리드의 트랙 사이징 진행
   - 자식 cell의 콘텐츠 측정 시 *subgrid 자식 안의 콘텐츠도* 고려
   - 즉 카드 안의 제목이 부모 제목 행의 max-content에 영향

2. subgrid 자식은 자기 트랙을 결정하지 않음
   - 부모 트랙 라인을 *상속*

3. subgrid 자식 안의 자식들은 부모 트랙 라인을 사용해 배치
```

### `display: contents`와의 차이

```
display: contents
  → 자기 박스를 *제거*하고 자식들을 부모 FC에 노출
  → 시맨틱은 유지, 박스 트리는 평탄화
  → 단점: 카드 *경계*(배경, 보더)가 없어짐

subgrid
  → 자기 박스는 유지 (배경/보더 그대로)
  → 부모 그리드의 트랙 정의만 상속
  → 카드 시각적 그룹화 + 내부 정렬 둘 다
```

### 미지원 환경

```
@supports (grid-template-rows: subgrid) {
  .card { grid-template-rows: subgrid; }
}
/* 폴백: 일반 grid 또는 flexbox */
```

브라우저 지원: Firefox 71+, Safari 16+, Chrome 117+. *2023년 후반부터 모든 evergreen 지원*.

---

## 💻 실험으로 확인하기

### 실험 1: 카드 행 정렬 (subgrid 없음 vs 있음)

```html
<style>
  .cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: auto 1fr auto;
    gap: 16px;
    margin-bottom: 24px;
  }
  .card {
    background: lightblue; padding: 16px; border-radius: 8px;
  }
  .card-aligned {
    grid-row: span 3;
    display: grid;
    grid-template-rows: subgrid;
    background: pink;
  }
</style>

<!-- 정렬 없음 -->
<div class="cards">
  <article class="card"><h3>Short</h3><p>x</p><button>Buy</button></article>
  <article class="card"><h3>Longer title 두 줄<br>가능</h3><p>긴<br>본문<br>3줄</p><button>Buy</button></article>
  <article class="card"><h3>Mid title</h3><p>중간 본문</p><button>Buy</button></article>
</div>

<!-- subgrid로 정렬 -->
<div class="cards">
  <article class="card-aligned"><h3>Short</h3><p>x</p><button>Buy</button></article>
  <article class="card-aligned"><h3>Longer title 두 줄<br>가능</h3><p>긴<br>본문<br>3줄</p><button>Buy</button></article>
  <article class="card-aligned"><h3>Mid title</h3><p>중간 본문</p><button>Buy</button></article>
</div>
```

→ 두 번째에서 모든 카드의 *제목/본문/액션이 같은 행*에 정렬.

### 실험 2: 컬럼 공유

```html
<style>
  .form {
    display: grid;
    grid-template-columns: 120px 1fr;
    gap: 8px;
  }
  .group {
    grid-column: 1 / 3;
    display: grid;
    grid-template-columns: subgrid;
    border: 1px solid; padding: 8px;
  }
  .form label { text-align: right; }
</style>

<div class="form">
  <label>Name</label><input>
  
  <div class="group">
    <label>Address</label><input>
    <label>City</label><input>
  </div>
  
  <label>Email</label><input>
</div>
```

→ group 안 라벨들도 *바깥 form의 컬럼*에 정확히 정렬.

---

## ⚡ 성능 임팩트

- subgrid는 *부모와 자식의 측정*이 *결합*되어 약간 더 복잡.
- 그러나 대안인 *수동 폭/높이 조정* 또는 JS 측정에 비하면 *훨씬 가볍고 깨끗*.
- 일반적인 카드 수십~수백 개에서는 인지 가능한 비용 없음.

---

## 🤔 트레이드오프

| 접근 | 장점 | 단점 |
|------|------|------|
| subgrid | 시각/구조 모두 보존, 정렬 자동 | 비교적 신생, 브라우저 지원 확인 |
| `display: contents` | 평탄한 박스 트리 | 카드 자체 배경/보더 못 줌 |
| Flex로 카드 만들고 카드 *내부*에 별도 flex | 단순 | 카드 간 정렬은 추가 노력 |
| JS로 측정 후 폭/높이 동기화 | 모든 브라우저 | 비싸고 깨지기 쉬움 |

---

## 📌 핵심 정리

```
subgrid
  자식 그리드가 부모 트랙을 상속
  grid-template-rows: subgrid; / grid-template-columns: subgrid;
  
용도
  ✓ 카드 내부 요소를 카드 간 정렬 (제목/본문/액션 같은 줄)
  ✓ 폼 그룹을 외부 폼 라벨 컬럼에 정렬
  ✓ 시맨틱 그룹화 + 시각적 정렬 동시

display: contents와의 차이
  contents: 박스 제거(배경/보더 X), 트리 평탄화
  subgrid:  박스 유지(배경/보더 O), 트랙만 상속

지원: 2023+ 모든 evergreen
폴백: @supports로 분기
```

---

## 🤔 생각해볼 문제

**Q1.** subgrid 자식 안의 콘텐츠 측정이 *부모 트랙 사이즈*에 영향을 주나요?

> **해설**: 네. 명세상 subgrid 자식 *안*의 콘텐츠는 부모의 콘텐츠 측정(특히 max-content) 계산에 *기여*합니다. 그래서 카드 안 제목이 길어지면 *부모의 제목 행*이 그만큼 자람.

**Q2.** subgrid 자식의 gap은 부모를 따라가나요?

> **해설**: 명시하지 않으면 부모 gap을 *상속*. 명시(`gap: 0`)하면 자기 gap이 적용되지만, *트랙 위치는 부모 라인 기준*이라 의도와 어긋날 수 있어 보통 부모를 따라가는 게 깔끔.

**Q3.** subgrid 없이 같은 효과를 흉내내려면?

> **해설**: (a) `display: contents`로 자식 박스를 제거 — 카드 배경 등은 잃음. (b) JS로 *각 행 max height 계산 후 모든 카드 동기화* — 비쌈. (c) 콘텐츠 길이를 *디자인적으로 제한*해 자연스럽게 맞춤 — UX 트레이드오프. subgrid가 가장 깔끔한 길.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-05_반응형_Grid-lightgrey?style=flat-square)](./05-responsive-grid-autofit.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-Ch5_포지셔닝-brightgreen?style=flat-square)](../positioning-stacking/01-positioning-containing-block.md)

</div>
