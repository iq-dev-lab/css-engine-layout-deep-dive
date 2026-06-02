# 격리 — contain · content-visibility로 레이아웃 범위 제한

---

## 🎯 핵심 질문

- `contain`은 *브라우저에게 무엇을 약속*하는 것이며, 그 대가로 무엇을 얻는가?
- `contain: layout` / `paint` / `size` / `style` / `strict` / `content` 각각의 효과는?
- `content-visibility: auto`는 *오프스크린 콘텐츠 렌더링*을 어떻게 지연하는가?
- 가상화(virtualization) 라이브러리와 `content-visibility`의 차이는?
- `contain-intrinsic-size`는 *왜* 함께 써야 하는가?

---

## 🔍 왜 이게 존재하는가

```
브라우저는 *어디서 어디까지 변경 영향이 있을지* 모름
  → 보수적으로 *큰 범위*를 재계산
  → 큰 페이지에서 작은 변경이 큰 reflow 유발

contain:
  개발자가 "이 박스 안의 변경은 *밖으로 안 나간다*"고 명시
  → 브라우저가 *그 박스 안만* 재계산
  → 큰 성능 이득
```

---

## 😱 흔한 오해

### 오해 1: "`contain`은 무조건 빠르다"

contain은 *의미적 약속*. 잘못 쓰면 *시각적 버그*. 예: `contain: size`인데 자식이 부모 크기를 결정해야 한다면 모순.

### 오해 2: "`content-visibility: auto`는 가상 스크롤이다"

가상 스크롤은 *DOM 자체를 추가/제거*. content-visibility는 *DOM은 유지, 렌더링만 지연*. 더 가볍지만 *완전한 대체*는 아님.

### 오해 3: "`contain` 없이 콘텐츠 격리는 불가능"

BFC, Stacking Context, Flex/Grid 등 이미 *부분 격리*는 존재. contain은 *더 명시적이고 강한* 격리.

---

## ✨ 올바른 이해

### `contain` 값 6가지

| 값 | 의미 | 부작용 |
|----|------|--------|
| `layout` | 자식 layout이 외부에 영향 안 줌 | 새 BFC 생성, stacking context 가능 |
| `paint` | 자식 paint가 자기 박스 밖으로 안 나감 | clip(잘림), stacking context 생성 |
| `size` | 자식이 자기 크기를 결정 못 함 (외부에서 결정) | *명시 width/height 필요* |
| `style` | 자식의 counter/quote 효과가 외부에 안 나감 | 사소 |
| `strict` | layout + paint + size 다 | 강한 격리 |
| `content` | layout + paint + style (size 제외) | *자주 권장* |

```css
.card { contain: content; }   /* 자주 쓰는 안전한 격리 */
.section { contain: layout paint; }  /* 명시적으로 두 가지 */
```

### `content-visibility: auto`

```css
.section { content-visibility: auto; }
```

- 화면 밖에 있을 때 *렌더링 자체를 건너뜀*
- 들어오면 *그때 렌더링*
- 스크롤 점프 방지를 위해 *예약 공간* 필요
  ```css
  .section {
    content-visibility: auto;
    contain-intrinsic-size: auto 500px;   /* 예약 높이 */
  }
  ```

### `contain-intrinsic-size`

```
content-visibility: auto로 렌더링 안 한 영역의 *예상 크기*
없으면 → 영역 높이 0으로 잡혀 스크롤바와 콘텐츠 위치 점프

contain-intrinsic-size: 500px;
  → 영역이 화면 밖일 때 height: 500px로 가정
  → 렌더링 시 실제 크기로 갱신
```

`auto 500px`: 한 번 측정된 실제 크기를 *기억*해서 다음 가짐(2022+).

---

## 🔬 내부 동작 원리

### `contain: layout`이 약속하는 것

```
이 박스 안의 자식이 변경되어도
  부모의 width/height에 영향 없음
  형제의 위치에 영향 없음

→ 브라우저는 *이 박스 안만* 재계산
→ 그 외 페이지는 그대로 유지
```

### `contain: paint`가 약속하는 것

```
자식의 페인트가 자기 박스 밖으로 *클리핑됨*
  → 외부와 *완전 합성 격리*
  → stacking context 자동 생성
  → 합성 레이어 후보
```

### `content-visibility: auto` 알고리즘

```
브라우저:
  IntersectionObserver-like 메커니즘으로 박스가 *viewport 근처인지* 추적
  
박스가 멀리 있음:
  레이아웃: contain-intrinsic-size 기반
  paint: 건너뜀
  자식 트리: 거의 무시

박스가 가까이 옴:
  자식 트리 normal layout/paint
```

→ *수천 개의 카드* 같은 페이지에서 *극적인 성능 개선*.

---

## 💻 실험으로 확인하기

### 실험 1: `contain: content` 효과

```html
<style>
  .item { padding: 8px; border-bottom: 1px solid #eee; }
  .isolated { contain: content; }
</style>

<div class="isolated">
  <h2>섹션 A</h2>
  <div class="item">아이템 1</div>
  <div class="item">아이템 2</div>
</div>
```

DevTools > Performance 녹화 후 `.item` 동적 변경 시 *재계산 범위*가 .isolated 안으로 제한됨.

### 실험 2: content-visibility로 긴 페이지

```html
<style>
  .section {
    content-visibility: auto;
    contain-intrinsic-size: 600px;   /* 예약 */
  }
  .section img { width: 100%; }
</style>

<div class="section">섹션 1 ...</div>
<div class="section">섹션 2 ...</div>
<div class="section">섹션 3 ...</div>
<!-- 100개 ... -->
```

DevTools > Performance 패널의 *Rendering* 비교: 초기 로드 페인트 시간이 *극적으로* 줄어듦.

### 실험 3: contain-intrinsic-size 없는 함정

```html
<style>
  .item {
    content-visibility: auto;
    /* contain-intrinsic-size 없음 */
  }
</style>

<div class="item">실제 콘텐츠 200px</div>
<div class="item">...</div>
```

→ 화면 밖 항목들이 *높이 0*으로 잡혀 스크롤바 위치가 *불안정*. 스크롤 시 점프.

해결: `contain-intrinsic-size: 200px` 명시.

### 실험 4: contain: size 모순

```html
<style>
  .auto-height {
    contain: size;
    /* width, height 명시 안 함 */
  }
</style>

<div class="auto-height">콘텐츠가 부모 크기를 결정해야 할 텐데...</div>
```

→ size containment는 *콘텐츠 측정 불가*. 명시 width/height 없으면 크기 0. → 명시 width/height 반드시 함께.

---

## ⚡ 성능 임팩트

| 패턴 | 효과 |
|------|------|
| `contain: content`를 카드에 적용 | 카드 안 변경의 외부 영향 제거 |
| `content-visibility: auto`를 긴 페이지 섹션에 | 초기 페인트 *10배+ 향상* 가능 |
| `contain-intrinsic-size` 함께 | 스크롤 안정성 |
| `contain: layout paint`를 사이드바에 | 본문 변경이 사이드바 무관 |

→ 모던 대형 사이트의 *Core Web Vitals* 개선 핵심 도구.

---

## 🤔 트레이드오프

| 도구 | 장점 | 단점 |
|------|------|------|
| `contain: content` | 안전한 격리 | size containment 없어 일부 효과 미적용 |
| `contain: strict` | 강한 격리 | 명시 사이즈 필요, 잘못 쓰면 깨짐 |
| `content-visibility: auto` | 초기 페인트 가속 | intrinsic-size 안 주면 스크롤 점프 |
| 가상화 라이브러리 | DOM 제거로 메모리도 절약 | 구현 복잡, 라이브러리 의존 |

---

## 📌 핵심 정리

```
contain
  layout : 자식 layout 외부 영향 차단
  paint  : 자식 paint 박스 밖으로 안 나감 (clip + SC)
  size   : 자식이 자기 크기 결정 못 함 (명시 size 필요)
  style  : counter/quote 격리
  strict : layout + paint + size
  content: layout + paint + style (size 제외, 가장 자주 쓰임)

content-visibility: auto
  화면 밖 요소 렌더링 지연
  반드시 contain-intrinsic-size로 예약 공간

Core Web Vitals 개선 핵심 도구
```

---

## 🤔 생각해볼 문제

**Q1.** `contain: content`가 카드에 안전한 이유는?

> **해설**: layout + paint + style 격리지만 *size는 격리 안 함*. 카드가 *자기 콘텐츠로 자라는* 자연스러운 동작을 유지하면서 내부 변경만 격리. 카드 안 hover/animation이 외부 layout/paint에 영향 안 줘 *전 페이지 reflow* 회피.

**Q2.** `content-visibility: auto`가 *접근성*에 영향을 주나요?

> **해설**: 화면 밖에서도 *DOM*은 살아있고 *스크린리더에 노출*. find-in-page도 동작. paint만 건너뜀이라 *접근성에는 안전*. 단 *애니메이션*은 영역에 들어와야 시작.

**Q3.** 무한 스크롤에서 contain + content-visibility로 가상화를 완전 대체할 수 있나요?

> **해설**: 절반 정도. DOM 자체는 늘어나니 메모리·이벤트 리스너 비용은 그대로. *수천 단위*까지는 충분, *수만~수십만*은 가상화가 더 좋음. 단 *구현 단순성*은 압도적 — 첫 시도로는 content-visibility가 좋음.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-04_본질적_반응형-lightgrey?style=flat-square)](./04-intrinsic-responsive-design.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-Ch7_레이아웃_비용-brightgreen?style=flat-square)](../performance-measurement/01-layout-cost-reflow.md)

</div>
