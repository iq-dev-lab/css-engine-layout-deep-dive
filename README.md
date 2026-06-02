<div align="center">

# 🎨 CSS Engine & Layout Deep Dive

**"CSS를 적용하는 것과, 레이아웃 엔진이 박스의 크기·위치를 어떤 알고리즘으로 계산하는지 아는 것은 다르다"**

<br/>

> *"CSS 속성을 적는 것과, 왜 이 요소가 이 크기·이 위치인지를 알고리즘 수준에서 아는 것은 다르다"*

캐스케이드 우선순위 결정부터 BFC·IFC, Flexbox/Grid 공간 분배 알고리즘, Stacking Context 함정까지  
**왜 이렇게 배치되는가** 라는 질문으로 브라우저 CSS 엔진과 레이아웃 알고리즘을 끝까지 파헤칩니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-dev--book--lab-181717?style=flat-square&logo=github)](https://github.com/dev-book-lab)
[![CSS](https://img.shields.io/badge/CSS-3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://www.w3.org/Style/CSS/)
[![MDN](https://img.shields.io/badge/MDN-Web_Docs-000000?style=flat-square&logo=mdnwebdocs&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Chrome](https://img.shields.io/badge/Chrome-DevTools-4285F4?style=flat-square&logo=googlechrome&logoColor=white)](https://developer.chrome.com/docs/devtools/)
[![Docs](https://img.shields.io/badge/Docs-37개-blue?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

CSS 레이아웃에 관한 자료는 넘쳐납니다. 하지만 대부분은 **"어떤 속성을 쓰나"** 에서 멈춥니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "특이성은 인라인 > id > class > type 순으로 이깁니다" | origin·layer·specificity·source order의 4단계 정렬 알고리즘과 `@layer`가 끼어드는 정확한 위치 |
| "margin이 겹치는 건 collapse 때문입니다" | 인접/부모-자식/빈 박스 병합 규칙, BFC가 collapse를 *왜* 차단하는지의 알고리즘 |
| "`flex-grow: 1`로 늘어나게 합니다" | basis로 여유 공간을 계산하고, grow 비율로 분배하고, `min-width:auto`가 줄어듦을 막는 단계별 사이징 알고리즘 |
| "z-index를 올리면 위로 옵니다" | stacking context 안에 갇히는 이유, opacity·transform이 stacking context를 만드는 조건 |
| "Grid는 `fr`로 비율을 줍니다" | fr·minmax·auto·content 기반 트랙 사이징의 3-pass 계산 알고리즘 |
| 속성 나열 | DevTools Computed/Layout 패널로 used value 실측 + 박스 모델 시각화 |

> **선행 학습 권장**: [Browser Rendering Deep Dive](https://github.com/dev-book-lab/browser-rendering-deep-dive) — Critical Rendering Path의 Layout 단계를 먼저 이해하면 이 레포의 알고리즘 설명이 자연스럽게 연결됩니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![Cascade](https://img.shields.io/badge/🔹_Ch1-CSS_파싱과_CSSOM-1572B6?style=for-the-badge&logo=css3&logoColor=white)](./css-cascade/01-css-parsing-cssom.md)
[![Box Model](https://img.shields.io/badge/🔹_Ch2-박스_모델_기초-1572B6?style=for-the-badge&logo=css3&logoColor=white)](./box-model-formatting-contexts/01-box-model-basics.md)
[![Flexbox](https://img.shields.io/badge/🔹_Ch3-Flex_컨테이너와_아이템-FF6B35?style=for-the-badge)](./flexbox-algorithm/01-flex-container-items.md)
[![Grid](https://img.shields.io/badge/🔹_Ch4-Grid_컨테이너_구조-FF6B35?style=for-the-badge)](./grid-algorithm/01-grid-container-structure.md)
[![Positioning](https://img.shields.io/badge/🔹_Ch5-포지셔닝과_포함_블록-0052CC?style=for-the-badge)](./positioning-stacking/01-positioning-containing-block.md)
[![Modern CSS](https://img.shields.io/badge/🔹_Ch6-단위와_논리_속성-9B59B6?style=for-the-badge)](./modern-css-responsive/01-units-logical-properties.md)
[![Performance](https://img.shields.io/badge/🔹_Ch7-레이아웃_비용과_Reflow-DC143C?style=for-the-badge)](./performance-measurement/01-layout-cost-reflow.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🔹 Chapter 1: CSS 처리와 캐스케이드

> **핵심 질문:** 어떤 규칙이 이기는가 — origin·layer·specificity·source order는 어떤 순서로 비교되는가?

<details>
<summary><b>CSS 파싱부터 캐스케이드 알고리즘, Cascade Layers까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. CSS 파싱과 CSSOM](./css-cascade/01-css-parsing-cssom.md) | 토크나이저가 CSS 텍스트를 규칙 트리로 변환하는 과정, CSSOM이 DOM과 만나 Render Tree를 만드는 지점, `browser-rendering-deep-dive`의 Style 단계와 연결 |
| [02. 캐스케이드 알고리즘](./css-cascade/02-cascade-algorithm.md) | origin·importance·layer·specificity·source order 5단계 정렬 순서, UA/User/Author 스타일의 우선순위, `!important`가 흐름을 뒤집는 정확한 위치 |
| [03. 특이성(Specificity) 계산법](./css-cascade/03-specificity-calculation.md) | (0,0,0,0) 4부 카운트 방식, 인라인·`!important`가 특이성과 *다른* 축에 있는 이유, `:is()`·`:where()`·`:not()`의 특이성 계산 함정 |
| [04. 상속·initial·inherit·계산값](./css-cascade/04-inheritance-computed-value.md) | inherit/initial/unset/revert 키워드의 동작, specified vs computed vs used vs actual value의 4단계 변환, 상속되지 않는 속성을 명시 상속시키는 패턴 |
| [05. Cascade Layers (`@layer`)](./css-cascade/05-cascade-layers.md) | `@layer`로 우선순위를 명시적으로 관리하는 방식, 레이어 외부 스타일과의 우선순위, 디자인 시스템에서 third-party CSS를 레이어로 격리하는 전략 |

</details>

<br/>

### 🔹 Chapter 2: 박스 모델과 서식 컨텍스트

> **핵심 질문:** 박스가 배치되는 "규칙 공간"인 Formatting Context는 어떻게 만들어지고, 무엇을 결정하는가?

<details>
<summary><b>박스 모델부터 BFC·IFC·Margin Collapse까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 박스 모델 기초](./box-model-formatting-contexts/01-box-model-basics.md) | content/padding/border/margin 4영역의 의미, `box-sizing: content-box` vs `border-box`가 width 계산에 미치는 차이, 시각적 박스 vs 레이아웃 박스의 분리 |
| [02. 서식 컨텍스트 개념](./box-model-formatting-contexts/02-formatting-context-overview.md) | Formatting Context가 박스들이 따르는 "레이아웃 규칙 공간"인 이유, Block / Inline / Flex / Grid / Table FC 종류와 생성 트리거 개요 |
| [03. 블록 서식 컨텍스트(BFC)](./box-model-formatting-contexts/03-block-formatting-context.md) | BFC가 생성되는 7가지 조건(`overflow`가 visible이 아닌 경우 등), float 포함·margin collapse 차단·자식 높이 포함 용도, BFC를 안전하게 만드는 모던 방법(`display: flow-root`) |
| [04. Margin Collapsing](./box-model-formatting-contexts/04-margin-collapsing.md) | 인접 형제 / 부모-자식 / 빈 박스 3가지 병합 규칙, 양수·음수 마진의 병합 공식, BFC·padding·border가 collapse를 *왜* 차단하는지의 알고리즘 |
| [05. 인라인 서식 컨텍스트(IFC)](./box-model-formatting-contexts/05-inline-formatting-context.md) | line box가 콘텐츠 영역을 따라 만들어지는 방식, baseline / x-height / line-height의 관계, `vertical-align`이 line-box 안에서 동작하는 실제 좌표계 |

</details>

<br/>

### 🔹 Chapter 3: Flexbox 알고리즘

> **핵심 질문:** `flex: 1 1 auto`는 컨테이너 폭이 600px일 때 정확히 몇 px이 되는가?

<details>
<summary><b>Flex 컨테이너 구조부터 공간 분배 알고리즘, 흔한 함정까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. Flex 컨테이너와 아이템](./flexbox-algorithm/01-flex-container-items.md) | main axis / cross axis 개념, `flex-direction`이 축을 회전시키는 방식, Flex Formatting Context가 자식에게 적용되는 규칙(블록·인라인 차이 무력화) |
| [02. 공간 분배 — flex-grow/shrink/basis](./flexbox-algorithm/02-space-distribution-grow-shrink-basis.md) | hypothetical main size → free space 계산 → grow/shrink 비율 분배의 3단계 알고리즘, basis가 `auto`/`content`/`0`일 때 결과가 달라지는 이유, `flex: 1`이 `1 1 0`인 이유 |
| [03. 정렬 — justify/align](./flexbox-algorithm/03-alignment-justify-align.md) | `justify-content` / `align-items` / `align-self` / `align-content`가 main축·cross축·다중행에서 동작하는 범위, `space-between` / `space-evenly` 분배 공식, gap의 등장으로 사라진 트릭들 |
| [04. 자동 마진과 min-width:auto 함정](./flexbox-algorithm/04-auto-margin-min-width-auto.md) | `margin: auto`가 Flex에서 남은 공간을 흡수하는 동작, `min-width: auto`의 기본값이 콘텐츠 너비가 되어 줄어듦을 막는 함정, `min-width: 0`으로 해제하는 패턴 |
| [05. 흔한 함정 — overflow·중첩·텍스트](./flexbox-algorithm/05-common-pitfalls.md) | Flex item이 컨테이너를 뚫고 나가는 이유, `overflow: hidden`이 안 먹는 사례, 중첩 Flex에서의 사이징 전파, 긴 텍스트가 줄바꿈되지 않는 함정과 해결 |

</details>

<br/>

### 🔹 Chapter 4: Grid 알고리즘

> **핵심 질문:** `1fr 2fr`는 정확히 어떤 단계로 계산되며, `minmax(min-content, 1fr)`은 왜 다르게 동작하는가?

<details>
<summary><b>Grid 컨테이너부터 트랙 사이징, Subgrid까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. Grid 컨테이너 구조](./grid-algorithm/01-grid-container-structure.md) | 명시적 트랙(`grid-template-*`) vs 암시적 트랙(`grid-auto-*`)의 구분, line·track·area·cell 4가지 요소, Grid Formatting Context의 적용 범위 |
| [02. 트랙 사이징 알고리즘](./grid-algorithm/02-track-sizing-algorithm.md) | base size → growth limit → space distribution의 3-pass 사이징, `fr` 단위가 *마지막* 패스에서 분배되는 이유, `auto` 트랙이 콘텐츠 측정에 의존하는 비용 |
| [03. 배치 — line·area·span·auto-placement](./grid-algorithm/03-placement-line-area-span.md) | `grid-row` / `grid-column` 라인 기반 배치, `grid-template-areas`로 의미 기반 배치, `grid-auto-flow`가 빈 셀을 채우는 dense/sparse 알고리즘 |
| [04. Grid 정렬 — 셀과 콘텐츠](./grid-algorithm/04-grid-alignment.md) | `justify-content` / `align-content`(트랙 전체) vs `justify-items` / `align-items`(셀 안 콘텐츠)의 차이, `place-self`로 개별 아이템 정렬을 덮어쓰는 방식 |
| [05. 반응형 Grid — auto-fit·auto-fill·minmax](./grid-algorithm/05-responsive-grid-autofit.md) | `repeat(auto-fit, minmax(200px, 1fr))`이 미디어쿼리 없이 반응형이 되는 알고리즘, auto-fit vs auto-fill에서 빈 트랙 처리의 차이 |
| [06. Subgrid](./grid-algorithm/06-subgrid.md) | 중첩 그리드가 부모 라인을 공유하는 방식, 카드 내부 요소를 카드 간 정렬시키는 패턴, Subgrid 미지원 환경의 폴백 전략 |

</details>

<br/>

### 🔹 Chapter 5: 포지셔닝과 스택

> **핵심 질문:** `z-index: 9999`인데도 다른 요소보다 아래에 깔리는 이유는 무엇인가?

<details>
<summary><b>포지셔닝부터 Stacking Context, transform의 합성 단계까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 포지셔닝과 포함 블록](./positioning-stacking/01-positioning-containing-block.md) | static/relative/absolute/fixed/sticky 5가지의 차이, 각 포지셔닝이 참조하는 containing block의 결정 규칙, `position`이 레이아웃 흐름에서 빠지는 시점 |
| [02. absolute의 기준 — 가장 가까운 positioned 조상](./positioning-stacking/02-absolute-positioning-ancestor.md) | `position: absolute`가 거슬러 올라가며 positioned 조상을 찾는 알고리즘, 못 찾았을 때 initial containing block(뷰포트)로 fallback, `transform`이 기준을 가로채는 함정 |
| [03. sticky 동작 원리](./positioning-stacking/03-sticky-positioning.md) | sticky가 스크롤 컨테이너 기준으로 임계값에 도달할 때만 fixed처럼 동작하는 메커니즘, `overflow: hidden` 조상이 sticky를 무력화하는 이유, top과 bottom 동시 지정 시 동작 |
| [04. Stacking Context 생성 조건](./positioning-stacking/04-stacking-context-creation.md) | `z-index` 값 / `opacity < 1` / `transform` / `filter` / `will-change` 등 stacking context를 만드는 13가지 조건, 페인트 순서가 결정되는 트리 구조 |
| [05. z-index 함정 — 스택 컨텍스트 안에 갇히기](./positioning-stacking/05-z-index-trapped.md) | z-index가 *같은* stacking context 형제끼리만 비교되는 규칙, 부모가 stacking context를 만드는 순간 자식 z-index가 외부에 영향을 줄 수 없는 이유, `isolation: isolate`로 컨텍스트를 명시 생성 |
| [06. 좌표·변환 — transform이 페인트 단계인 이유](./positioning-stacking/06-transform-paint-composite.md) | `transform`이 Layout이 아닌 Paint/Composite 단계에서 처리되어 reflow를 발생시키지 않는 이유, GPU 합성과 `will-change`의 관계, `browser-rendering-deep-dive`와 연결 |

</details>

<br/>

### 🔹 Chapter 6: 모던 CSS와 반응형

> **핵심 질문:** Container Query는 어떻게 부모 크기를 기반으로 동작하며, 미디어쿼리와 무엇이 다른가?

<details>
<summary><b>단위·논리 속성부터 Container Query, contain까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 단위와 논리 속성](./modern-css-responsive/01-units-logical-properties.md) | px / em / rem / % / vw·vh / dvh·svh·lvh 단위의 기준점 차이, `margin-inline-start`처럼 쓰기 방향에 따라가는 논리 속성, 다국어·RTL 대응 패턴 |
| [02. Container Queries](./modern-css-responsive/02-container-queries.md) | `container-type: inline-size`로 컨테이너를 컨텍스트로 등록하는 메커니즘, `@container`가 부모 크기를 기준으로 동작하는 알고리즘, 미디어쿼리로 해결 못 했던 카드형 레이아웃 시나리오 |
| [03. 모던 함수 — :has()·clamp()·aspect-ratio·gap](./modern-css-responsive/03-modern-functions.md) | `:has()` 부모 선택자가 캐스케이드에 미치는 영향, `clamp(min, preferred, max)`로 유동적 타이포 만들기, `aspect-ratio`가 레이아웃 시프트를 막는 원리, gap의 등장으로 사라진 마진 트릭 |
| [04. 본질적 반응형(Intrinsic Web Design)](./modern-css-responsive/04-intrinsic-responsive-design.md) | 미디어쿼리 중심 사고에서 콘텐츠 기반 사고로의 전환, `min()`·`max()`·`minmax()`로 미디어쿼리 없는 반응형, Every Layout 패턴들의 알고리즘적 이해 |
| [05. 격리 — contain·content-visibility](./modern-css-responsive/05-contain-content-visibility.md) | `contain: layout / paint / size / style`이 브라우저에게 "여기서 끊어도 된다"고 알리는 의미, `content-visibility: auto`로 뷰포트 밖 렌더링을 지연시키는 동작, 가상화 라이브러리와의 비교 |

</details>

<br/>

### 🔹 Chapter 7: 성능과 측정

> **핵심 질문:** 어떤 CSS 변경이 Layout을 재계산하게 만들고, 어떤 것은 Paint/Composite로 끝나는가?

<details>
<summary><b>레이아웃 비용부터 CLS, DevTools 활용까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 레이아웃 비용과 Reflow](./performance-measurement/01-layout-cost-reflow.md) | width·height·display 변경이 reflow를 트리거하는 이유, `offsetWidth` 읽기가 강제 동기 레이아웃을 일으키는 메커니즘, `browser-rendering-deep-dive`의 Layout 단계 비용과 연결 |
| [02. 셀렉터 성능과 스타일 무효화](./performance-measurement/02-selector-performance-invalidation.md) | 브라우저가 셀렉터를 *오른쪽에서 왼쪽으로* 매칭하는 이유, 스타일 무효화가 트리 단위로 번지는 범위, BEM 같은 평탄한 셀렉터가 무효화 비용을 줄이는 원리 |
| [03. CLS — 레이아웃 시프트 진단](./performance-measurement/03-cls-layout-shift.md) | CLS 점수 계산 공식(impact × distance), 이미지·폰트·광고가 시프트를 만드는 패턴, `aspect-ratio` / skeleton / `font-display: optional`로 공간을 예약하는 전략 |
| [04. DevTools 활용 — Layout 패널·Computed](./performance-measurement/04-devtools-layout-computed.md) | Elements > Computed에서 used value 확인하는 절차, Layout 패널의 Flex/Grid 오버레이로 트랙·라인을 시각화하는 방법, Rendering 패널의 Layout Shift Regions로 CLS 시각화 |
| [05. 종합 — 깨지는 레이아웃을 알고리즘으로 진단](./performance-measurement/05-debugging-broken-layouts.md) | "왜 가운데 정렬이 안 되는가" / "왜 안 늘어나는가" / "왜 z-index가 안 먹는가" 3가지 대표 시나리오를 알고리즘 단계로 역추적하는 사고법, 진단 체크리스트 |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "왜 가운데 정렬이 안 되는지" 알고 싶다 — 실무 의문 해소 (2주)</b></summary>

<br/>

**Week 1 — 박스가 왜 이 크기·위치가 되는지**
```
Ch2-01  박스 모델 기초
Ch2-03  블록 서식 컨텍스트(BFC)
Ch2-04  Margin Collapsing
Ch3-02  공간 분배 — flex-grow/shrink/basis
```

**Week 2 — 함정의 원리와 진단**
```
Ch3-04  자동 마진과 min-width:auto 함정
Ch5-05  z-index 함정
Ch5-04  Stacking Context 생성 조건
Ch7-05  깨지는 레이아웃을 알고리즘으로 진단
```

</details>

<details>
<summary><b>🔵 CSS 엔진 내부를 원리로 이해하고 싶은 개발자 (6주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — CSS 처리·캐스케이드 알고리즘
Week 2  Chapter 2 전체 — 박스 모델·서식 컨텍스트
Week 3  Chapter 3 전체 — Flexbox 사이징 알고리즘
Week 4  Chapter 4 전체 — Grid 트랙 사이징·배치
Week 5  Chapter 5 전체 — 포지셔닝·Stacking Context
Week 6  Chapter 6 전체 + Chapter 7 전체 — 모던 CSS + 성능·진단
```

</details>

<details>
<summary><b>🔴 레이아웃 성능 최적화가 목표인 개발자 (집중 코스)</b></summary>

<br/>

```
핵심 경로 (reflow·CLS·무효화 비용 직접 개선)

Step 1  Ch7-01  레이아웃 비용과 Reflow → 어떤 변경이 비싼지 식별
Step 2  Ch7-03  CLS 진단 → 시프트 원인 제거
Step 3  Ch5-06  transform이 페인트 단계인 이유 → 애니메이션 비용 최소화
Step 4  Ch6-05  contain·content-visibility → 레이아웃 범위 격리
Step 5  Ch7-02  셀렉터 성능과 스타일 무효화 → 무효화 범위 축소
Step 6  Ch4-02  Grid 트랙 사이징 → auto 트랙 비용 회피
Step 7  Ch7-04  DevTools Layout 패널 → 실측 기반 개선

각 문서의 "⚡ 성능 임팩트" 섹션에서 Before/After 비용을 확인하세요.
```

</details>

---

## 📖 각 문서 구성 방식

모든 문서는 동일한 구조로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서를 읽고 나면 답할 수 있는 질문 |
| 🔍 **왜 이게 존재하는가** | 문제 상황과 설계 배경 |
| 😱 **흔한 오해 또는 잘못된 사용** | Before — 많은 개발자가 틀리는 방식 |
| ✨ **올바른 이해와 사용** | After — 알고리즘을 알고 난 후의 올바른 접근 |
| 🔬 **내부 동작 원리** | 레이아웃 알고리즘 단계별 추적 + 다이어그램 |
| 💻 **실험으로 확인하기** | DevTools Computed/Layout 패널로 used value 확인 |
| ⚡ **성능 임팩트** | reflow / 무효화 / CLS 비용 비교 |
| 🤔 **트레이드오프** | 이 설계의 장단점, 언제 다른 방법을 택할 것인가 |
| 📌 **핵심 정리** | 한 화면 요약 |
| 🤔 **생각해볼 문제** | 개념을 더 깊이 이해하기 위한 질문 + 해설 |

---

## 🔬 검증 환경

> Docker 불필요. **Chrome DevTools + 정적 HTML** 만으로 모든 알고리즘을 *눈으로* 확인합니다.

```bash
# 환경: Chrome 최신 버전, 빌드 도구 불필요, 순수 .html 파일

# 검증 방법
# 1) Elements > Computed: 실제 계산값(used value) 확인
# 2) Elements > Layout: Grid/Flex 오버레이로 트랙·라인 시각화
# 3) 박스 모델 다이어그램: content / padding / border / margin 실측
# 4) Rendering 패널: Layout Shift Regions(CLS 시각화)
# 5) flex-grow 분배 실험: 컨테이너 폭을 바꿔가며 아이템 크기 계산 검증
# 6) stacking context 실험: opacity/transform 추가 시 z-index 동작 변화 관찰
```

각 문서의 `💻 실험으로 확인하기` 섹션에 복사해서 바로 실행할 수 있는 HTML이 들어 있고, `demos/` 폴더에는 챕터별 인터랙티브 레이아웃 실험 페이지가 모여 있습니다.

---

## 🔗 다른 레포와의 연결

| 레포 | 관계 |
|------|------|
| [Browser Rendering Deep Dive](https://github.com/dev-book-lab/browser-rendering-deep-dive) | **⬆️ 선행** — Layout은 Critical Rendering Path의 한 단계. 이 레포는 그 Layout 단계 내부 알고리즘을 파고듭니다 |
| [Web Performance Deep Dive](https://github.com/dev-book-lab/web-performance-deep-dive) | **🤝 시너지** — 레이아웃 비용·CLS·reflow가 Core Web Vitals와 어떻게 연결되는지 |
| [React Internals Deep Dive](https://github.com/dev-book-lab/react-internals-deep-dive) | **🤝 시너지** — CSS-in-JS·styled-components가 결국 이 레포의 캐스케이드 알고리즘을 따라간다는 점 |
| [Rendering Pipelines Compared](https://github.com/dev-book-lab/rendering-pipelines-compared) | **🧬 수렴** — 브라우저의 Flexbox/Grid ↔ Compose/SwiftUI의 레이아웃 시스템 비교 |

---

## 🙏 Reference

- [CSS Working Group Specifications](https://www.w3.org/Style/CSS/specs.en.html)
- [MDN — CSS Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_layout)
- [web.dev — Learn CSS](https://web.dev/learn/css/)
- [Josh Comeau — CSS for JS Developers](https://css-for-js.dev/)
- [Every Layout — Heydon Pickering & Andy Bell](https://every-layout.dev/)
- [Ahmad Shadeed — CSS Articles](https://ishadeed.com/)
- [Chrome DevTools Documentation](https://developer.chrome.com/docs/devtools/)

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with ❤️ by [Dev Book Lab](https://github.com/dev-book-lab)

<br/>

**"CSS를 적용하는 것과, 레이아웃 엔진이 어떻게 계산하는지 아는 것은 다르다"**

</div>
