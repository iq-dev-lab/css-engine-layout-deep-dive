# CLS — 레이아웃 시프트 진단과 예약 공간 패턴

---

## 🎯 핵심 질문

- CLS 점수는 *어떻게 계산*되는가? (impact fraction × distance fraction)
- 어떤 변경이 *layout shift로 카운트되고* 어떤 게 *제외*되는가? (사용자 입력 후 500ms 등)
- 이미지 / 폰트 / 광고가 시프트를 만드는 *전형적* 패턴 5가지
- `aspect-ratio` / skeleton / `font-display: optional`로 예약 공간을 만드는 방법
- *Good* CLS는 0.1 이하 — 어떻게 달성하는가?

---

## 🔍 왜 이게 존재하는가

```
사용자가 *읽으려는 순간* 콘텐츠가 점프하면
  → 잘못된 버튼 클릭, 잃어버린 위치, 짜증

CLS(Cumulative Layout Shift)는 Core Web Vitals 3대 지표 중 하나
  → Google 검색 순위에도 영향
  → 사용자 경험의 *측정 가능한 정량 지표*
```

---

## 😱 흔한 오해

### 오해 1: "모든 시프트가 CLS에 반영"

사용자 입력 후 *500ms 내의 시프트*는 *예외*. 모달 열기, 메뉴 펼치기 등은 의도된 시프트라 카운트 안 됨.

### 오해 2: "CLS는 페이지 로드 중에만"

전체 페이지 생명 주기 동안 누적. 스크롤 중 이미지 로드, 광고 로드 모두 영향.

### 오해 3: "transform으로 움직이면 CLS"

`transform`은 레이아웃 변경이 아니라 *시각 변환* → CLS에 카운트 안 됨. 그래서 안전.

---

## ✨ 올바른 이해

### CLS 점수 계산

```
각 시프트 = impact_fraction × distance_fraction

impact_fraction
  = (시프트된 요소가 차지한 viewport 영역) / viewport 총 면적
  
distance_fraction
  = (가장 크게 이동한 거리) / viewport 최대 차원
  
페이지 CLS = 모든 *세션* 시프트의 max 합
```

### Good / Needs Improvement / Poor

```
Good             ≤ 0.1
Needs Improvement: 0.1 ~ 0.25
Poor             > 0.25
```

### 전형적 시프트 패턴 5가지

```
1. 이미지에 width/height 없음
   → 로드 후 갑자기 높이 생김

2. 광고 슬롯 비어 있다가 채워짐
   → 광고 박스 자리 추가

3. 웹폰트 로드 → 폰트 메트릭 변화로 텍스트 줄 수 변동

4. 동적 콘텐츠 위에 삽입(notification, cookie 배너)
   → 모든 콘텐츠 아래로 밀림

5. CSS 늦게 로드 → FOUC + 재배치
```

### 해결 패턴

```
이미지:
  ✓ HTML width/height 속성 명시
  ✓ CSS aspect-ratio: 16/9
  ✓ skeleton background-color
  
광고:
  ✓ min-height로 자리 예약

폰트:
  ✓ font-display: optional (느린 폰트는 *적용 안 함*)
  ✓ size-adjust + font-metric override

위 삽입:
  ✗ 위에 삽입하지 말 것
  ✓ 아래에 삽입 또는 overlay (transform)

CSS:
  ✓ Critical CSS 인라인
  ✓ font preload
```

---

## 🔬 내부 동작 원리

### Layout Shift 감지

```
브라우저는 각 프레임마다:
  각 요소의 위치를 추적
  이전 프레임과 비교
  unexpected 이동이 발생하면 LayoutShift 엔트리 생성

PerformanceObserver로 캡처 가능
```

### Session 윈도우

```
연속된 시프트들이 1초 이내에 모이면 한 *세션*
페이지 CLS = max(모든 세션의 합)

→ 짧은 시간에 여러 시프트가 합쳐져 한 점수가 됨
→ 띄엄띄엄 분포된 시프트는 *각자 별도 세션* — 최대값만 카운트
```

### `font-display: optional` 동작

```
font-display: swap
  - fallback으로 렌더링 → 폰트 로드되면 *교체* → CLS 발생

font-display: optional
  - fallback으로 렌더링 → 폰트가 100ms 내 도착하면 사용, 아니면 *영구히 fallback*
  - 후속 페이지에서는 캐시된 폰트가 즉시 사용 가능
  - CLS 0 보장
```

---

## 💻 실험으로 확인하기

### 실험 1: CLS 캡처

```javascript
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (!entry.hadRecentInput) {     // 사용자 입력 직후 제외
      console.log('shift:', entry.value, entry);
    }
  }
}).observe({ type: 'layout-shift', buffered: true });
```

### 실험 2: 이미지 CLS 재현 + 해결

```html
<!-- 함정 -->
<img src="https://via.placeholder.com/1600x900" style="width: 100%;">

<!-- 해결 1: HTML 속성 -->
<img src="..." width="1600" height="900" style="width: 100%; height: auto;">

<!-- 해결 2: CSS aspect-ratio -->
<style>
  .frame { aspect-ratio: 16/9; }
  .frame img { width: 100%; height: 100%; object-fit: cover; }
</style>
<div class="frame"><img src="..."></div>
```

### 실험 3: skeleton 패턴

```html
<style>
  .skeleton {
    width: 100%;
    height: 200px;
    background: linear-gradient(90deg, #eee 25%, #ddd 50%, #eee 75%);
    background-size: 200% 100%;
    animation: shimmer 1.5s infinite;
  }
  @keyframes shimmer {
    0% { background-position: 200% 0; }
    100% { background-position: -200% 0; }
  }
</style>
<div class="skeleton" id="img-area"></div>
<script>
  // 이미지 로드 후 교체
  const img = new Image();
  img.src = "...";
  img.onload = () => {
    document.getElementById('img-area').replaceWith(img);
  };
</script>
```

### 실험 4: DevTools Layout Shift Regions

```
DevTools > Rendering 패널 > "Layout Shift Regions" 활성
→ 시프트 발생 시 *파란 박스*가 깜빡임
→ 어디서 시프트인지 시각적으로 즉시 확인
```

---

## ⚡ 성능 임팩트

| 항목 | CLS 기여도 |
|------|----------|
| 메인 이미지 (above-the-fold) | 매우 큼 |
| 광고 슬롯 | 큼 |
| 웹폰트 swap | 작음~중간 |
| 모달 (사용자 입력 후) | 0 (예외) |
| transform 애니메이션 | 0 |

→ 위 영역(viewport)의 시프트가 *치명적*. 아래 시프트는 사용자가 안 봤을 가능성.

---

## 🤔 트레이드오프

| 패턴 | 장점 | 단점 |
|------|------|------|
| `aspect-ratio` 예약 | CLS 0 | 이미지 비율 미스매치 |
| HTML width/height 속성 | 가장 안전 | 동적 비율 어려움 |
| Skeleton | UX 좋음 | 추가 코드 |
| `font-display: optional` | CLS 0 | 첫 방문자는 fallback 폰트 |
| 광고 min-height | CLS 0 | 광고 안 뜨면 빈 공간 |

---

## 📌 핵심 정리

```
CLS = Σ (impact × distance)  세션 단위 최대값
Good ≤ 0.1, Poor > 0.25

전형적 원인 5가지
  □ 이미지 width/height 없음
  □ 광고 슬롯 예약 없음
  □ 웹폰트 로드 시 swap
  □ 위쪽에 동적 콘텐츠 삽입
  □ CSS 늦게 도착

해결
  ✓ aspect-ratio / HTML width-height
  ✓ skeleton + min-height
  ✓ font-display: optional, font-metric override
  ✓ 동적 콘텐츠는 아래에 또는 overlay
  ✓ Critical CSS 인라인

사용자 입력 직후 500ms 내 시프트는 카운트 X
transform 이동은 카운트 X
```

---

## 🤔 생각해볼 문제

**Q1.** Cookie 배너를 위에 띄우면 CLS 점수에 어떻게 영향?

> **해설**: 페이지 로드 직후 *콘텐츠 위에 추가*하면 모든 콘텐츠가 아래로 밀림 → 큰 시프트. *overlay*(absolute/fixed로 콘텐츠 위에 덮어쓰기)나 *아래에 sticky*로 두는 게 안전.

**Q2.** font-display: swap과 optional의 UX 차이?

> **해설**: swap은 *늦더라도 디자인 폰트로 교체* → 디자인 일관성, CLS 발생. optional은 *100ms 내 안 오면 영구히 fallback* → CLS 0, 디자인 일부 손실. 비즈니스 우선순위(브랜드 vs UX)에 따라 선택.

**Q3.** CLS가 *높지만 사용자 불만은 적은* 경우는?

> **해설**: 시프트가 *아래쪽 영역*에서 일어나 사용자가 못 봤거나, *비대화 영역*(footer)에서 발생. 점수 자체보다 *어디서 일어나는지*가 UX에 중요. DevTools Performance에서 시프트 위치 확인.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-02_셀렉터_성능-lightgrey?style=flat-square)](./02-selector-performance-invalidation.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-04_DevTools_활용-brightgreen?style=flat-square)](./04-devtools-layout-computed.md)

</div>
