# 반응형 Grid — auto-fit · auto-fill · minmax로 미디어쿼리 없는 반응형

---

## 🎯 핵심 질문

- `repeat(auto-fit, minmax(200px, 1fr))`은 어떤 알고리즘으로 트랙 수를 결정하는가?
- `auto-fit`과 `auto-fill`의 차이는 무엇이고, 시각적으로 어떤 결과 차이를 만드는가?
- 미디어쿼리 없는 반응형이 가능한 이유와 그 한계는?
- `min(100%, 200px)`처럼 `min()`/`max()`를 트랙 함수에 쓰면?
- 카드 자체 width가 200~400 사이로만 유지되게 하려면?

---

## 🔍 왜 이게 존재하는가

전통: 화면 폭에 따라 미디어쿼리로 *컬럼 수*를 분기.
모던: 컨테이너 폭에 따라 *알아서 적절한 컬럼 수를 결정*하게 만듦. `auto-fit/fill + minmax`가 그 표준.

---

## 😱 흔한 오해

### 오해 1: "`auto-fit`과 `auto-fill`은 같다"

다릅니다. *아이템이 적을 때* 동작이 다릅니다.

```
auto-fill: 빈 트랙도 유지 → 아이템이 적으면 좌측에 몰림 + 우측 공백
auto-fit:  빈 트랙을 0으로 접음 → 아이템이 늘어나 컨테이너 채움
```

### 오해 2: "`minmax(200px, 1fr)`은 항상 200~300px 사이"

상한은 `1fr`이라 *남는 공간을 가질 수 있는 만큼* 자랄 수 있습니다. 컨테이너 800px, 아이템 1개면 *800px까지* 자랍니다(auto-fit). 상한이 필요하면 `minmax(200px, 400px)`.

### 오해 3: "auto-fit이 무조건 더 좋다"

`auto-fill`이 적합한 경우(빈 자리 유지)도 있습니다 — 폼 그리드, 갤러리에 *드래그앤드롭 자리*가 필요한 UI 등.

---

## ✨ 올바른 이해

### `repeat(auto-fit, minmax(200px, 1fr))` 알고리즘

```
컨테이너 폭 = W, 트랙 최소 폭 = 200, gap = G

1. 가능한 컬럼 수 N = floor((W + G) / (200 + G))
2. 트랙 N개 생성, 각자 minmax(200, 1fr)
3. fr 분배: 트랙 폭 = (W - (N-1)*G) / N
4. auto-fit: 아이템 < N이면 *빈 트랙을 0으로 접음*
   auto-fill: *빈 트랙도 200으로 유지*
```

### 시각적 차이 (아이템 2개, 컨테이너 1000px, minmax(200, 1fr))

```
auto-fit:
  컬럼 = 5개 가능하지만 아이템이 2개라 3개를 *접음*
  남은 2개 트랙이 fr로 1000을 나눠 가짐
  → [    500    |    500    ]

auto-fill:
  컬럼 5개 모두 유지
  앞 2개에 아이템, 뒤 3개는 빈 트랙 200px씩
  → [200|200|200|200|200]
  → 아이템은 *좌측 2개 트랙*에만
```

### 상한이 필요할 때

```css
/* 너무 큰 화면에서 카드가 너무 커지는 걸 막기 */
grid-template-columns: repeat(auto-fit, minmax(200px, 400px));
```

단점: 컨테이너가 너무 크면 *우측에 빈 공간*이 남음(분배가 max에서 멈춤).

---

## 🔬 내부 동작 원리

### auto-fit과 auto-fill의 분기점

```
auto-fit:
  명시적으로 "빈 트랙은 *접어서* fr 분배에서 제외"
  결과: 아이템이 적어도 트랙들이 자라 균등 분포
  
auto-fill:
  명시적으로 "빈 트랙은 *유지*하고 fr 분배에 포함"
  결과: 빈 트랙도 자기 폭을 가짐
```

### 트랙 수 계산 공식

```
W = container_inline_size - container_padding - container_border
G = column-gap

N = max(1, floor((W + G) / (track_min + G)))
```

- container의 *inner size* 사용
- 트랙 최소 폭 + gap 단위로 나눔
- 최소 1트랙은 유지

### `min(100%, 200px)` 트릭

```css
/* 컨테이너가 200px보다 좁으면 컨테이너 폭으로, 아니면 200px */
grid-template-columns: repeat(auto-fit, minmax(min(100%, 200px), 1fr));
```

좁은 모바일에서 *과도하게 가로 스크롤되는 문제*를 막는 모던 패턴.

---

## 💻 실험으로 확인하기

### 실험 1: auto-fit vs auto-fill 비교

```html
<style>
  .grid {
    display: grid;
    gap: 8px;
    margin-bottom: 12px;
    border: 1px solid;
    padding: 8px;
  }
  .fit  { grid-template-columns: repeat(auto-fit,  minmax(120px, 1fr)); }
  .fill { grid-template-columns: repeat(auto-fill, minmax(120px, 1fr)); }
  .grid > div { background: lightblue; padding: 8px; text-align: center; }
</style>

<div class="grid fit">  <div>A</div><div>B</div></div>
<div class="grid fill"> <div>A</div><div>B</div></div>
```

→ 같은 2개 아이템인데 `fit`은 컨테이너를 *균등 분할*해 채우고, `fill`은 *왼쪽에만 200px씩*.

### 실험 2: 미디어쿼리 없는 카드 그리드

```html
<style>
  .cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 16px;
  }
  .card {
    background: lightblue;
    padding: 16px;
    border-radius: 8px;
  }
</style>
<div class="cards">
  <div class="card">Card 1</div>
  <div class="card">Card 2</div>
  <div class="card">Card 3</div>
  <div class="card">Card 4</div>
  <div class="card">Card 5</div>
  <div class="card">Card 6</div>
</div>
```

→ 브라우저 폭을 줄였다 늘렸다 해보면 컬럼 수가 *자동으로* 변함. 미디어쿼리 0줄.

### 실험 3: min() 트릭

```html
<style>
  .safe {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 200px), 1fr));
    gap: 8px;
  }
  .safe > div { background: lightblue; padding: 8px; }
</style>
<div class="safe">
  <div>A</div><div>B</div><div>C</div><div>D</div>
</div>
```

→ 컨테이너가 200px보다 좁아도 *가로 스크롤 없이* 한 컬럼으로 떨어짐.

### 실험 4: 상한 적용

```html
<style>
  .capped {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 400px));
    gap: 8px;
  }
  .capped > div { background: lightblue; padding: 8px; }
</style>
<div class="capped">
  <div>A</div><div>B</div>
</div>
```

→ 화면이 매우 넓어도 카드가 *최대 400px*. 그 너머는 우측 공백.

---

## ⚡ 성능 임팩트

- 트랙 수 계산은 O(1)에 가깝습니다(공식 한 줄).
- 미디어쿼리 없는 반응형은 *style invalidation 범위가 더 작음* (브레이크포인트 전환 시 한 번에 무효화 없음).
- *컨테이너 폭이 자주 바뀌는* 환경(스플릿 뷰 등)에서 미디어쿼리보다 부드러움.

---

## 🤔 트레이드오프

| 패턴 | 적합 |
|------|------|
| `auto-fit + minmax(N, 1fr)` | 카드 갤러리, 균등 분할 |
| `auto-fill + minmax(N, 1fr)` | 빈 자리 유지가 의미(폼, 드래그 영역) |
| `minmax(N, M)` 상한 적용 | 와이드 모니터에서 카드 거대화 방지 |
| `min(100%, N)` 트릭 | 모바일 안전성 |
| Container Queries (Ch6-02) | *컨테이너* 폭 기반 디테일한 분기 |

---

## 📌 핵심 정리

```
repeat(auto-fit | auto-fill, minmax(min, max))

auto-fit:  빈 트랙 접음 → 아이템들이 컨테이너 채움
auto-fill: 빈 트랙 유지 → 아이템은 좌측에, 우측 공백

상한 필요하면 minmax(min, max-length)
모바일 안전: minmax(min(100%, N), 1fr)

미디어쿼리 없는 반응형 → 컨테이너 폭만으로 컬럼 수 자동 결정
```

---

## 🤔 생각해볼 문제

**Q1.** `auto-fit + minmax(200px, 1fr)`에서 컨테이너가 100px이 되면?

> **해설**: 트랙 수 계산에서 N = max(1, floor((100 + G) / (200 + G))) = 1. 트랙 1개가 강제로 만들어지고, 최소 폭 200px이라 *컨테이너(100px) 보다 더 큰 트랙*이 되어 *가로 스크롤*이 생깁니다. → `min(100%, 200px)` 트릭으로 회피.

**Q2.** `auto-fill`로 폼 그리드를 짜야 하는 시나리오는?

> **해설**: 빈 *셀이 정렬 기준*이 되는 경우. 예: "이름/이메일/전화" 컬럼이 *항상 같은 위치*에 있어야 하고, 일부 행에 일부 입력이 없을 때. auto-fit이면 트랙이 접혀 *행마다 컬럼 폭이 달라짐*.

**Q3.** Container Queries(Ch6-02)와 auto-fit 반응형은 어떻게 다른가요?

> **해설**: auto-fit은 *컬럼 수 자동*이지만 *컴포넌트 내부의 스타일 분기*는 못 함. Container Queries는 *컨테이너 폭에 따라 스타일 자체*를 분기 가능. 카드 자체 레이아웃이 좁은 폭에서는 세로, 넓은 폭에서는 가로로 *완전히 바뀌어야* 한다면 CQ가 더 적합.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-04_정렬-lightgrey?style=flat-square)](./04-grid-alignment.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-06_Subgrid-brightgreen?style=flat-square)](./06-subgrid.md)

</div>
