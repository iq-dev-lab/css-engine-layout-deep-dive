# DevTools 활용 — Computed · Layout · Rendering 패널로 박스 들여다보기

---

## 🎯 핵심 질문

- Elements > Computed 패널은 무엇을 보여주는가? (specified vs computed)
- Layout 패널의 Grid/Flex 오버레이로 무엇을 시각화할 수 있는가?
- 박스 모델 다이어그램에서 *negative margin*은 어떻게 표시되는가?
- Rendering 패널의 *Layout Shift Regions*, *Paint Flashing*, *Layer Borders*는 각각 무엇을 보여주는가?
- Performance 패널에서 *Layout / Recalculate Style / Paint*를 어떻게 식별·해석하는가?

---

## 🔍 왜 이게 존재하는가

```
"왜 이 박스가 이 크기인가"를 *추측*하지 않고 *확인*하기 위해
DevTools가 모든 단계의 실측치와 시각화를 제공
→ "측정으로 디버깅" 원칙
```

---

## 😱 흔한 오해

### 오해 1: "Elements > Styles에 표시된 값이 적용된 값"

Styles 패널은 *작성된 CSS 규칙*. *실제 적용된 used value*는 Computed 패널에서 확인.

### 오해 2: "박스 모델 다이어그램이 *시각적*과 같다"

박스 모델은 *레이아웃 박스*. `transform`이 적용되면 *시각적*은 다를 수 있음(Ch2-01, Ch5-06).

### 오해 3: "Performance 패널의 Layout = reflow"

Performance 패널은 *시간*을 보여줌. Layout 막대 안에 *여러 reflow*가 모일 수 있음.

---

## ✨ 올바른 이해

### Elements > Computed 패널

```
구성:
  - 모든 CSS 속성을 *알파벳* 또는 *그룹별*로 표시
  - 각 속성의 *최종 used value* 표시
  - 옆 화살표로 *어느 규칙이 이 값을 만들었는지* 캐스케이드 추적
  - "Show all" 토글로 기본값 포함 여부

검색창:
  - "margin"으로 필터링 가능
  - 특정 속성 빠르게 찾기

박스 모델 다이어그램:
  - margin / border / padding / content 4-edge 시각화
  - 각 변 픽셀 수
  - 음수 margin은 *대각선 빗금*으로 표시
```

### Elements > Layout 패널 (Chrome)

```
Grid 섹션:
  현재 페이지의 모든 Grid 컨테이너 목록
  체크하면 *오버레이*로 라인·트랙·area 표시
  옵션: 라인 번호, 트랙 사이즈, area 이름

Flexbox 섹션:
  Flex 컨테이너 목록
  오버레이로 main/cross 축, 아이템 정렬 시각화
```

### Elements > Computed > "Show inherited"

```
부모로부터 상속받은 속성도 표시
  → "이 색이 어디서 왔는지" 추적
```

### Rendering 패널

```
Paint flashing
  - 페인트가 일어난 영역이 *녹색으로 깜빡임*
  - 과도한 페인트 진단

Layout Shift Regions
  - 시프트가 일어난 영역이 *파란 박스*로 깜빡
  - CLS 디버깅(Ch7-03)

Layer borders
  - 합성 레이어 경계를 *오렌지 테두리*로 표시
  - GPU 가속 후보 확인(Ch5-06)

Frame Rendering Stats
  - FPS, GPU 메모리, dropped frames 실시간

Emulate CSS media features
  - prefers-color-scheme, prefers-reduced-motion 등 강제
```

### Performance 패널 핵심 막대

```
Main thread:
  Recalculate Style — 보라색
  Layout (reflow) — 보라/파랑
  Paint — 녹색
  Composite Layers — 노랑
  
Frames 행:
  각 프레임의 색 = 가장 비싼 단계
  60fps 유지 시 모든 프레임 16.7ms 이하
```

---

## 🔬 내부 동작 원리

### Computed value의 의미

```
Specified value: 작성자가 적은 값(또는 캐스케이드 후 키워드)
Computed value: 상대 단위/inherit/initial 처리 후 표준 형식
Used value: 레이아웃 후 픽셀
Actual value: 디바이스 반올림

DevTools Computed = "Computed value" (Ch1-04 참고)
하지만 width: 50% 같은 케이스는 used value를 보여주는 게 더 유용해 픽셀 표시
```

### Grid Overlay 동작

```
overlay는 *별도 레이어*에 그려짐
선택자 평가 후 트랙 좌표를 시각화
페이지 인터랙션에 영향 없음
실제 사이트 위에 *오버레이*로 그림
```

---

## 💻 실험으로 확인하기

### 실험 1: Computed에서 used value 확인

```html
<style>
  .box { width: 50%; padding: 1em; margin: auto; }
</style>
<div class="box" style="background: lightblue;">Hi</div>
```

DevTools > Elements > .box 선택 > Computed:
- `width`: `400px` (브라우저 폭의 50%)
- `padding`: `16px` (font-size 1em)
- `margin-left/right`: `400px` (auto 적용)

### 실험 2: Grid 오버레이

```html
<style>
  .grid { display: grid; grid-template-columns: 1fr 2fr 1fr; gap: 12px; }
  .grid > div { background: lightblue; padding: 8px; }
</style>
<div class="grid">
  <div>A</div><div>B</div><div>C</div>
</div>
```

DevTools > Layout > Grid 섹션 > .grid 체크:
- 라인 번호(1, 2, 3, 4) 표시
- 트랙 사이즈("150px", "300px", "150px") 표시
- gap 영역 *세로 띠*로 표시

### 실험 3: Paint flashing

```javascript
// JS로 background-color 매 프레임 변경
let h = 0;
function tick() {
  document.body.style.background = `hsl(${h}, 70%, 90%)`;
  h = (h + 1) % 360;
  requestAnimationFrame(tick);
}
tick();
```

Rendering > "Paint flashing" 켜면 *body 전체가 매 프레임 녹색* — 과도한 페인트 확인.

### 실험 4: Layer borders

```html
<style>
  .a { will-change: transform; }     /* 합성 레이어 */
  .b { /* 일반 */ }
</style>
<div class="a">합성 레이어</div>
<div class="b">일반</div>
```

Rendering > "Layer borders" → `.a`에 오렌지 테두리.

### 실험 5: CLS 디버깅

Rendering > "Layout Shift Regions" 켜고 페이지 새로고침 → 시프트가 일어난 영역이 *파란 박스 깜빡임*. 즉시 진단 가능.

---

## ⚡ 성능 임팩트

DevTools 자체가 페이지 성능에 약간 영향:
- Paint flashing은 *매 페인트마다 오버레이* → 약간 느려짐
- Performance 녹화 중에는 *모든 이벤트 기록* → 약간 느려짐
- 정확한 성능 측정은 *DevTools 닫고 별도 측정*(Lighthouse 등)

---

## 🤔 트레이드오프

| 도구 | 적합 |
|------|------|
| Computed | "값이 왜 이러지?" |
| Layout 오버레이 | "트랙이 왜 이 폭이지?" |
| Paint flashing | "어디서 페인트가 일어나지?" |
| Layout Shift Regions | "어디서 점프하지?" |
| Layer borders | "이 요소가 GPU에서 처리되나?" |
| Performance 녹화 | "어디서 시간 쓰고 있지?" |
| Lighthouse | 실제 사용자 환경 시뮬레이션 |

---

## 📌 핵심 정리

```
Elements > Styles    : 작성된 규칙
Elements > Computed  : 최종 used value (캐스케이드 결과)
Elements > Layout    : Grid/Flex 오버레이

Rendering 패널
  Paint flashing     : 페인트 영역 시각화
  Layout Shift       : CLS 디버깅
  Layer borders      : 합성 레이어 확인

Performance 패널
  Recalculate Style / Layout / Paint / Composite 막대
  60fps = 모든 프레임 < 16.7ms

원칙: 추측하지 말고 측정
```

---

## 🤔 생각해볼 문제

**Q1.** Computed에서 `width: 400px`로 표시되는데 사용자가 *실제로 본 폭은 200px*입니다. 가능한 원인은?

> **해설**: (a) `transform: scale(0.5)`가 적용됨 — used value는 400px, 시각만 작아짐. (b) 부모에 `overflow: hidden`이 있고 자식이 부모를 뚫고 나가다 잘림. (c) zoom이 적용됨. Computed는 *레이아웃 박스*만 보여줌.

**Q2.** Paint flashing이 *모든 영역에서 자주* 발생합니다. 원인 가능성?

> **해설**: 큰 합성 레이어가 매 프레임 페인트되거나, 전체 페이지 width/background가 매 프레임 변경되거나, `will-change` 사용처가 광범위함. 영역별로 자세히 보고 *합성 레이어 분리*(`contain: paint`, `will-change`)로 격리.

**Q3.** Grid overlay가 *예상보다 트랙이 적게* 표시됩니다. 디버깅?

> **해설**: `auto-fit/fill`이라면 *컨테이너 폭*에 따라 트랙 수가 변함. 컨테이너 폭과 `minmax` 값을 확인. 또는 `grid-template-columns`가 동적으로 다른 값으로 덮였을 가능성 — Styles 패널에서 캐스케이드 추적.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-03_CLS-lightgrey?style=flat-square)](./03-cls-layout-shift.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-05_종합_디버깅-brightgreen?style=flat-square)](./05-debugging-broken-layouts.md)

</div>
