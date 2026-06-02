# Container Queries — 부모 크기 기반 컴포넌트 반응형

---

## 🎯 핵심 질문

- 미디어쿼리와 컨테이너 쿼리는 *근본적으로 무엇이 다른가*?
- `container-type: inline-size`는 왜 *containment*가 필요한가?
- `@container` 안에서 단위 `cqw / cqh / cqi / cqb`는 무엇을 가리키나?
- 컨테이너 쿼리는 *어떤 시점에* 재평가되는가? (스크롤? 리사이즈? 부모 변경?)
- 같은 컴포넌트를 *카드 뷰*와 *리스트 뷰*에 다르게 표시하려면?

---

## 🔍 왜 이게 존재하는가

```
미디어쿼리:
  뷰포트 폭에 따라 분기
  → 같은 컴포넌트가 사이드바와 본문에 있으면 *같은 폭 분기 안에서도* 다르게 보여야 함
  → 미디어쿼리만으론 표현 어려움

Container Queries:
  컴포넌트 *자기 부모 크기*에 따라 분기
  → 같은 코드로 어디에 두든 *그 자리 폭에 맞춰* 자동 적응
```

---

## 😱 흔한 오해

### 오해 1: "Container Query는 미디어쿼리의 진화"

대체가 아니라 *보완*. 뷰포트 레벨(레이아웃 큰 그림)은 미디어쿼리, 컴포넌트 레벨은 CQ.

### 오해 2: "아무 요소나 컨테이너로 등록 가능"

`container-type`을 명시한 요소만 컨테이너. *조용한 부모*는 무시되고 더 위로 거슬러 올라감.

### 오해 3: "Container Query는 비싸다"

브라우저는 containment 기반으로 *영향 범위를 격리*해 효율적으로 처리. 일반적인 컴포넌트 수십 개에서는 인지 가능한 비용 없음.

---

## ✨ 올바른 이해

### 기본 사용

```css
/* 1) 컨테이너 등록 */
.card {
  container-type: inline-size;
  container-name: card;  /* 선택, 이름으로 참조 */
}

/* 2) 쿼리 */
@container card (min-width: 400px) {
  .card-inner { display: grid; grid-template-columns: 1fr 2fr; }
}

@container card (max-width: 399px) {
  .card-inner { display: block; }
}

/* 이름 없이도 가능 — 가장 가까운 컨테이너 사용 */
@container (min-width: 400px) {
  ...
}
```

### container-type 3가지

| 값 | 의미 |
|----|------|
| `normal` (기본) | 컨테이너 아님 |
| `inline-size` | inline(보통 가로) 차원 쿼리 가능. *그 방향만 containment* |
| `size` | 양 방향 쿼리 가능. *전체 containment 필요* — 컨테이너 안 변경이 외부에 영향 안 주므로 *높이가 자식 콘텐츠로 결정될 수 없음* |

대부분 `inline-size`로 충분. `size`는 자기 콘텐츠로 *자식의 높이를 결정해서는 안 되는* 상황에서만.

### 컨테이너 쿼리 단위

```
cqw : 컨테이너 inline-size의 1%
cqh : 컨테이너 block-size의 1%
cqi : 컨테이너 inline-size의 1% (cqw와 같음)
cqb : 컨테이너 block-size의 1% (cqh와 같음)
cqmin / cqmax : 둘 중 작/큰 값
```

```css
.card h3 {
  font-size: clamp(1rem, 4cqi, 2rem);   /* 컨테이너 폭에 비례 */
}
```

→ 컴포넌트 *자기 폭*에 비례하는 폰트 크기. 어디에 두든 *비례 유지*.

### 어떤 쿼리 종류가 가능한가

```
@container (min-width: 400px) { ... }
@container (max-width: 600px) { ... }
@container (orientation: portrait) { ... }   /* 종횡비 */
@container (aspect-ratio > 16/9) { ... }
@container style(--theme: dark) { ... }     /* style query (실험적) */
```

---

## 🔬 내부 동작 원리

### containment 요구사항

```
container-type: inline-size
  → 컨테이너의 inline 방향(가로)으로 *layout containment*
  → 자식 변경이 부모의 *가로*에 영향 못 줌
  → 그래야 부모 폭이 *자식과 독립적*으로 결정 가능
  → 자식 폭이 부모 폭 기준으로 의미를 가짐
```

container-type 없이는 *순환 의존*이 발생할 수 있어 명세상 허용 안 됨.

### 재평가 시점

```
컨테이너의 inline-size가 변경될 때
  → 그 컨테이너에 *어울리는* @container 규칙들이 재계산
  → 격리되어 *다른 컨테이너에는 영향 없음*

스크롤 자체는 *영향 없음* (스크롤은 사이즈 변경이 아님)
뷰포트 리사이즈가 컨테이너 사이즈를 변화시키면 → 재평가
```

### 미디어쿼리와의 처리 차이

```
미디어쿼리: 전역 뷰포트 변화 → 모든 페이지 스타일 재평가
컨테이너 쿼리: 해당 컨테이너만 → 격리 → 더 효율적
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 카드, 다른 폭

```html
<style>
  .card {
    container-type: inline-size;
    border: 1px solid; padding: 16px;
    background: white; border-radius: 8px;
  }
  .card-inner { display: block; }
  
  @container (min-width: 360px) {
    .card-inner { display: grid; grid-template-columns: auto 1fr; gap: 12px; }
  }
  
  .grid {
    display: grid;
    grid-template-columns: 300px 1fr;
    gap: 16px;
  }
</style>

<div class="grid">
  <div class="card">
    <div class="card-inner">
      <img src="https://via.placeholder.com/80" alt="">
      <div><h3>Narrow</h3><p>작은 컨테이너 → 세로</p></div>
    </div>
  </div>
  
  <div class="card">
    <div class="card-inner">
      <img src="https://via.placeholder.com/80" alt="">
      <div><h3>Wide</h3><p>큰 컨테이너 → 가로</p></div>
    </div>
  </div>
</div>
```

→ 같은 .card 코드인데 *자기 자리 폭*에 따라 다른 레이아웃.

### 실험 2: cqi 단위로 비례 타이포

```html
<style>
  .scaled {
    container-type: inline-size;
    border: 1px dashed;
    padding: 16px;
    margin: 8px;
  }
  .scaled h1 {
    font-size: clamp(1rem, 6cqi, 3rem);
  }
</style>

<div class="scaled" style="width: 200px"><h1>Title</h1></div>
<div class="scaled" style="width: 500px"><h1>Title</h1></div>
<div class="scaled" style="width: 800px"><h1>Title</h1></div>
```

→ 컨테이너 폭에 따라 *연속적으로 비례*. 미디어쿼리는 *구간별 도약*만 가능.

### 실험 3: container-name으로 다중 컨테이너

```html
<style>
  .layout { container: layout / inline-size; }
  .card { container: card / inline-size; }
  
  @container layout (min-width: 800px) { /* 큰 레이아웃 분기 */ }
  @container card (min-width: 400px) { /* 카드 자체 분기 */ }
</style>
```

→ 카드가 layout 쿼리를 안 받음(이름 지정).

---

## ⚡ 성능 임팩트

| 패턴 | 비용 |
|------|------|
| Container 등록 (containment) | 격리 효과로 *부분 무효화* — 오히려 가벼움 |
| @container 쿼리 평가 | 컨테이너 사이즈 변할 때만 |
| `cqi` 단위 사용 | 비례 계산 (가벼움) |
| 깊은 중첩 컨테이너 | 부모 사이즈 결정 후 자식 평가 (순차) |

→ 일반적으로 *미디어쿼리보다 효율적*. 컴포넌트 수 100개 단위에서도 부담 없음.

---

## 🤔 트레이드오프

| 패턴 | 적합 |
|------|------|
| 뷰포트 레벨 그릇 | 미디어쿼리 (큰 그림) |
| 컴포넌트 레벨 분기 | Container Query |
| 비례 타이포 | cqi + clamp |
| 디자인 시스템 적응형 컴포넌트 | CQ + container-name |

브라우저 지원: 2022 후반부터 모든 evergreen. 폴백은 `@supports (container-type: inline-size)`.

---

## 📌 핵심 정리

```
미디어쿼리 = 뷰포트 기반 (페이지 전체)
컨테이너 쿼리 = 컨테이너 기반 (컴포넌트)

container-type
  inline-size: 가로 차원 쿼리 (가장 흔함)
  size: 양 차원 (containment 강함)

@container (min-width: ...) { ... }
@container name (...) { ... }

cqi / cqb 단위로 컨테이너 비례 길이
clamp + cqi → 유동적 타이포

격리되어 *효율적*. 미디어쿼리보다 가벼울 수 있음.
```

---

## 🤔 생각해볼 문제

**Q1.** Container Query와 `auto-fit + minmax` 반응형(Ch4-05) 중 어떤 걸 언제 쓰나요?

> **해설**: auto-fit은 *컬럼 수 자동 결정*에 좋고, CQ는 *컴포넌트 내부 스타일 분기*에 좋음. 둘은 *보완*. 카드 리스트 자체는 auto-fit, 각 카드 *내부 레이아웃*은 CQ.

**Q2.** `container-type: size`가 자식 height에 영향을 주는 이유는?

> **해설**: `size`는 양 방향 containment. 자식이 부모 height를 *결정할 수 없음*(circular dependency 방지). 그래서 부모는 *명시 height* 필요, 없으면 0 또는 콘텐츠 무관 fallback.

**Q3.** CQ가 안 먹는 흔한 원인은?

> **해설**: (a) 부모에 `container-type` 명시 없음 → 가장 가까운 컨테이너가 의도 밖. (b) `container-name`을 잘못 명시. (c) 폴리필 없이 옛 브라우저 — `@supports`로 폴백.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-01_단위와_논리_속성-lightgrey?style=flat-square)](./01-units-logical-properties.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-03_모던_함수-brightgreen?style=flat-square)](./03-modern-functions.md)

</div>
