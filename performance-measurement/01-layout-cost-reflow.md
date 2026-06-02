# 레이아웃 비용과 Reflow — 어떤 변경이 비싼가, 강제 동기 레이아웃이란?

---

## 🎯 핵심 질문

- 어떤 CSS 변경이 *Layout(reflow)*를 트리거하는가?
- *forced synchronous layout* (강제 동기 레이아웃)은 어떻게 발생하는가?
- `offsetWidth`/`getBoundingClientRect()` 같은 *읽기*가 *왜* 비싼가?
- Layout과 Style Recalculation의 차이는?
- 비용을 줄이는 *batching* 패턴은?

---

## 🔍 왜 이게 존재하는가

```
Layout(reflow):
  박스의 위치·크기 *계산*. 트리 깊이·전파 영향에 따라 비용이 큼.

CSS 변경 시:
  바뀐 속성에 따라 어디까지 다시 계산할지 결정
  → 정확한 단계 분류가 *성능 최적화*의 기초
```

---

## 😱 흔한 오해

### 오해 1: "Layout = Style Recalculation"

다릅니다.
- **Style Recalculation**: 선택자 매칭 → computed values
- **Layout**: 박스 위치·크기 계산

CSS 변경은 일반적으로 둘 다 트리거.

### 오해 2: "DOM 읽기는 비싸지 않다"

`element.offsetWidth`, `getBoundingClientRect()` 같은 *현재 사이즈/위치 읽기*는 *보류 중인 layout*을 *강제로 동기 실행*. 매우 비쌀 수 있음.

### 오해 3: "transform은 reflow가 없으니 무조건 빠르다"

대부분 그렇지만 *합성 레이어 없으면 paint 다시*(Ch5-06).

---

## ✨ 올바른 이해

### 변경 → 어떤 단계가 트리거되는가

| 변경 | Style Recalc | Layout | Paint | Composite |
|------|-------------|--------|-------|-----------|
| `width`, `height`, `padding`, `margin`, `border` | ✓ | ✓ | ✓ | ✓ |
| `display`, `position`, `top/left` | ✓ | ✓ | ✓ | ✓ |
| `font-size`, `font-family` | ✓ | ✓ | ✓ | ✓ |
| `color`, `background-color`, `box-shadow` | ✓ | - | ✓ | ✓ |
| `visibility` | ✓ | - | ✓ | ✓ |
| `transform`, `opacity` (합성 레이어 시) | ✓ | - | - | ✓ |
| 클래스 추가 (style 변경 없는 경우) | ✓ | - | - | - |

### 강제 동기 레이아웃 트리거 메서드/속성

```javascript
// 위치/크기 읽기
element.offsetTop / offsetLeft / offsetWidth / offsetHeight
element.clientTop / clientLeft / clientWidth / clientHeight
element.scrollTop / scrollLeft / scrollWidth / scrollHeight
element.getBoundingClientRect()
element.getClientRects()

// 스타일 읽기
window.getComputedStyle(el)
element.matches()

// 일부 메서드
element.focus()
element.scrollIntoView()
range.getBoundingClientRect()
```

이걸 *루프 안에서 변경과 섞으면* 매번 강제 layout 발생.

### 안티패턴: 읽기↔쓰기 인터리브

```javascript
// ❌ N개 요소 각각에 대해 width를 읽고 → 변경
for (const el of elements) {
  el.style.width = (el.offsetWidth + 10) + 'px';  // 매 반복마다 reflow
}
```

### 패턴: 읽기 일괄 → 쓰기 일괄

```javascript
// ✓ 읽기만 모음
const widths = elements.map(el => el.offsetWidth);

// ✓ 쓰기만 모음
elements.forEach((el, i) => {
  el.style.width = (widths[i] + 10) + 'px';
});
```

→ Layout 한 번에 마무리.

---

## 🔬 내부 동작 원리

### 브라우저의 dirty 추적

```
변경 발생
  → dirty 플래그 설정
  → 다음 *layout 단계*에 모아서 한 번에 계산
  → 별도 트리거 없으면 next frame 직전

읽기 발생 시
  → 보류 중 dirty가 있으면 *즉시* layout 강제 → 정확한 값 반환
  → 이게 "forced synchronous layout"
```

### Style Invalidation Range

```
한 요소의 class 변경
  → 자기와 자손 *전부* 매칭 재평가? 
  → 아니, 브라우저는 *선택자 분석*해 *실제로 영향받는 트리 부분*만 재평가

예: .btn:hover만 변하면 그 자기만
예: .root :where(div) {...}는 모든 div 재평가
```

→ *셀렉터 모양*이 invalidation 범위를 좌우(Ch7-02).

---

## 💻 실험으로 확인하기

### 실험 1: 강제 동기 레이아웃 재현

```javascript
const start = performance.now();
const els = document.querySelectorAll('.item');
els.forEach(el => {
  const w = el.offsetWidth;       // ← reflow 강제
  el.style.width = (w + 10) + 'px';  // ← dirty
});
console.log(performance.now() - start);
```

DevTools > Performance 녹화 시 *Layout* 막대가 *매 반복마다* 나타남.

### 실험 2: batching으로 개선

```javascript
const widths = [];
els.forEach(el => widths.push(el.offsetWidth));    // 읽기만
els.forEach((el, i) => el.style.width = (widths[i] + 10) + 'px');  // 쓰기만
```

DevTools에서 *Layout이 1회*로 줄어듦.

### 실험 3: transform으로 reflow 회피

```javascript
// ❌ 비쌈
function bad() {
  el.style.left = (parseInt(el.style.left || 0) + 1) + 'px';
  requestAnimationFrame(bad);
}

// ✓ 가벼움
let x = 0;
function good() {
  x += 1;
  el.style.transform = `translateX(${x}px)`;
  requestAnimationFrame(good);
}
```

### 실험 4: requestAnimationFrame batching

```javascript
function update(read, write) {
  return new Promise(resolve => {
    requestAnimationFrame(() => {
      const value = read();
      requestAnimationFrame(() => {
        write(value);
        resolve();
      });
    });
  });
}

// 또는 라이브러리 fastdom 같은 도구
```

---

## ⚡ 성능 임팩트

| 시나리오 | 비용 |
|---------|------|
| 100개 요소 width 변경 (batching) | Layout 1회 |
| 100개 요소 (인터리브) | Layout 100회 → 100배 느림 |
| transform 애니메이션 | Layout 0회 |
| `getComputedStyle()` 매 프레임 | 매 프레임 reflow |
| `getBoundingClientRect()` 캐시 | 캐시 활용 시 1회 |

---

## 🤔 트레이드오프

| 패턴 | 적합 |
|------|------|
| read-write batching | 대량 DOM 업데이트 |
| `transform` 애니메이션 | 위치 이동 |
| `requestAnimationFrame` | 프레임 정렬 |
| ResizeObserver | 정확한 사이즈 추적 (forced layout보다 가벼움) |
| `getComputedStyle()` 결과 캐시 | 자주 읽는 값 |

---

## 📌 핵심 정리

```
변경 → 트리거
  레이아웃 관련(width/height/margin/border/font-size): Style + Layout + Paint + Composite
  페인트 관련(color/background/visibility): Style + Paint + Composite
  합성 관련(transform/opacity + 레이어): Style + Composite

강제 동기 레이아웃
  offsetWidth, getBoundingClientRect, getComputedStyle 등
  보류 중인 dirty가 있으면 즉시 layout 강제

batching 패턴
  read 일괄 → write 일괄
  requestAnimationFrame으로 프레임 정렬
```

---

## 🤔 생각해볼 문제

**Q1.** `el.style.display = 'none'` 후 즉시 `el.offsetTop`을 읽으면 어떻게 되나요?

> **해설**: display:none은 *Render Tree에서 빠짐* (Ch1-01). 그 다음 offsetTop은 *0 또는 의미 없는 값*. 또한 변경이 dirty 상태로 있어 *layout 강제 + 트리 제거 계산* → 매우 비쌈.

**Q2.** ResizeObserver vs polling으로 사이즈 추적의 차이는?

> **해설**: ResizeObserver는 *브라우저가 layout 완료 후* 호출 → forced layout 없음. polling은 매 프레임 `getBoundingClientRect` → 매 프레임 reflow. ResizeObserver가 *훨씬 가벼움*.

**Q3.** *클래스 토글*만 했는데 reflow가 많이 발생하면 원인은?

> **해설**: 토글된 클래스가 *width/height/font-size 등 layout 속성*을 바꾸는 경우. 또는 *부모* 클래스 토글이라 자손 매칭이 광범위하게 재평가(Ch7-02).

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-Ch6_contain-lightgrey?style=flat-square)](../modern-css-responsive/05-contain-content-visibility.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-02_셀렉터_성능-brightgreen?style=flat-square)](./02-selector-performance-invalidation.md)

</div>
