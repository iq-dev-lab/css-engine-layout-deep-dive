# transform이 페인트/합성 단계인 이유 — Layout을 건너뛰는 변환

---

## 🎯 핵심 질문

- `transform: translateX(100px)`이 `left: 100px`보다 *왜* 부드러운가?
- Layout / Paint / Composite 3단계 파이프라인에서 transform은 어디에 속하는가?
- `will-change`는 어떤 효과를 주고 *언제* 써야 하는가?
- *합성 레이어*(compositor layer)는 무엇이고, 어떤 속성이 만드는가?
- GPU 가속이란 정확히 무엇이며, *전혀 가속되지 않는 transform*도 있는가?

---

## 🔍 왜 이게 존재하는가

### 픽셀이 화면에 그려지는 3단계

```
1. Layout
   각 박스의 크기·위치 계산 (reflow)
   비용: 트리 깊이·전파 영향

2. Paint
   각 박스를 *비트맵*으로 그리기 (rasterize)
   비용: 면적·복잡한 그라데이션·그림자

3. Composite
   비트맵들을 *합쳐서* 화면에 표시
   비용: 가장 가벼움 (GPU 가속 가능)
```

`width`/`left` 변경은 Layout부터 다시 → 비쌈.
`transform`/`opacity` 변경은 Composite만 → 매우 가벼움.

---

## 😱 흔한 오해

### 오해 1: "transform은 GPU 가속이라 무조건 빠르다"

대부분 그렇지만 *합성 레이어가 만들어진 경우*에만. 레이어가 없으면 paint도 다시 일어남.

### 오해 2: "will-change를 모든 곳에 두면 빨라진다"

각 will-change는 *메모리 비용*과 *합성 레이어 비용*이 듦. 남용하면 *오히려 느려짐*. 곧 변할 요소에만.

### 오해 3: "transform은 박스 크기를 바꾼다"

*시각적 크기*는 바뀌지만 *레이아웃 박스*는 그대로(Ch2-01). 다른 박스에 영향 없음.

---

## ✨ 올바른 이해

### 렌더 파이프라인 표

| 속성 변경 | 트리거 단계 |
|----------|-----------|
| `width`, `height`, `padding`, `margin`, `border`, `display` | Layout → Paint → Composite |
| `top`, `left`, `right`, `bottom` | Layout → Paint → Composite |
| `color`, `background`, `box-shadow`, `border-radius` | Paint → Composite |
| `visibility` | Paint → Composite |
| `transform`, `opacity`, `filter` (*레이어 있을 때*) | Composite만 |

### 합성 레이어 생성 트리거

```
- transform: translateZ(0) / translate3d(0,0,0)   (옛 hack)
- will-change: transform / opacity
- <video>, <canvas>, WebGL
- 3D transform (rotate3d, perspective)
- backdrop-filter
- mix-blend-mode != normal
- contain: paint
- position: fixed (브라우저별 다름)
- 일부 stacking context (특히 opacity, transform)
```

### GPU 가속 — 무엇이 가속되나

```
페인트된 비트맵의 *합성*이 GPU에서 일어남
  - 이동 (translate)
  - 회전 (rotate)
  - 스케일 (scale)
  - 투명도 (opacity)
  
가속 안 되는 변환:
  - skew(?) — 일부 브라우저는 합성 안 됨
  - 비트맵 *재페인트*가 필요한 변환(예: 매 프레임 새 그라데이션)
```

### will-change의 진짜 효과

```css
.btn { will-change: transform; }
```

- 브라우저에게 "이 요소가 곧 transform될 거다" 힌트
- *미리* 합성 레이어 준비 → 첫 애니메이션 시 끊김 없음
- 메모리 비용: 합성 레이어 1개 만큼 (대략 width × height × 4 bytes)

남용하면 *수십~수백 메가바이트* 메모리.

---

## 🔬 내부 동작 원리

### `left: 100px` 변경 시

```
1. style 재계산 (left 변경)
2. Layout 단계: 모든 자식/형제 위치 재계산 (전파)
3. Paint 단계: 영향받은 박스들 새로 그림
4. Composite

비용: O(트리 부분)
```

### `transform: translateX(100px)` 변경 시 (합성 레이어 있을 때)

```
1. style 재계산
2. Layout: *건너뜀*
3. Paint: *건너뜀* (기존 비트맵 재사용)
4. Composite: GPU에게 "이 레이어를 100px 옆에 그려라"

비용: GPU 한 번
```

→ 같은 시각 효과인데 *수십 배 차이*.

### `transform`이 *합성 레이어 없을 때*

```
2D transform이라도 레이어 없으면
  Paint도 다시 일어남 → 더 비쌈

해결: will-change: transform 또는 translateZ(0)으로 강제 레이어
단 한 번 애니메이션 후엔 will-change 제거 권장 (메모리 회수)
```

---

## 💻 실험으로 확인하기

### 실험 1: left vs transform 성능 비교

```html
<style>
  .box {
    width: 100px; height: 100px; background: red;
    position: absolute; top: 100px; left: 100px;
  }
  .a { /* left 애니메이션 */ }
  .b { will-change: transform; }
</style>
<div class="box a" id="a"></div>
<div class="box b" id="b" style="top: 220px"></div>
<script>
  let x = 0;
  function tick() {
    x = (x + 1) % 300;
    document.getElementById('a').style.left = (100 + x) + 'px';        // reflow
    document.getElementById('b').style.transform = `translateX(${x}px)`; // 합성만
    requestAnimationFrame(tick);
  }
  tick();
</script>
```

DevTools > Performance 패널 녹화해서 비교:
- `.a`: Layout / Recalculate Style 매 프레임
- `.b`: 거의 비어있음 (Composite만)

### 실험 2: 합성 레이어 시각화

DevTools > Rendering 패널 > "Layer borders" 체크 → 합성 레이어가 *오렌지 테두리*로 표시됨.

```html
<style>
  .layered { will-change: transform; }      /* 레이어 생김 */
  .normal { /* 일반 */ }
</style>
```

### 실험 3: will-change 메모리 비용

```html
<style>
  .heavy { will-change: transform; width: 100%; height: 500px; }
</style>
<!-- 수십 개 두면 메모리 폭증 -->
```

DevTools > Memory 패널에서 *GPU memory* 항목 관찰. 안 쓸 때 `will-change: auto`로 해제.

### 실험 4: 페인트 부담 줄이기

```css
/* 비쌈: 그림자 + 큰 면적 */
.expensive {
  box-shadow: 0 8px 32px rgba(0,0,0,0.3);
  width: 100%; height: 500px;
}

/* 합성 레이어 분리로 paint 영향 격리 */
.optimized {
  contain: paint;        /* Ch6-05 */
  /* 또는 */
  will-change: transform;
}
```

---

## ⚡ 성능 임팩트

| 변경 패턴 | 60fps 가능? | 비용 |
|----------|------------|------|
| `left`/`top` 애니메이션 | 어려움 | 매 프레임 layout + paint |
| `transform` (레이어 있음) | 쉬움 | composite만 |
| `transform` (레이어 없음) | 보통 | paint + composite |
| `opacity` (레이어 있음) | 쉬움 | composite만 |
| `box-shadow` 애니메이션 | 매우 어려움 | 매 프레임 paint |
| `filter: blur()` 애니메이션 | 어려움 | paint, GPU 변동 |

→ **애니메이션 황금률**: `transform`과 `opacity`만 변경.

---

## 🤔 트레이드오프

| 패턴 | 장점 | 단점 |
|------|------|------|
| `will-change: transform` | 미리 레이어 → 끊김 없는 시작 | 메모리 비용, 남용 시 역효과 |
| `translateZ(0)` (옛 hack) | 강제 레이어 | 명세 외 사용 |
| `transform` 애니메이션 | 60fps | 박스 모델 측면에서 위치 차이 (Ch2-01) |
| `top`/`left` 애니메이션 | 박스 모델 자연스러움 | 끊김 |

---

## 📌 핵심 정리

```
파이프라인 3단계
  Layout → Paint → Composite

transform / opacity (레이어 있을 때) → Composite만 (60fps 쉬움)
left / top / width → Layout부터 (매 프레임 비쌈)

합성 레이어 트리거 (대표)
  will-change: transform/opacity
  3D transform, perspective
  <video>, <canvas>, WebGL
  backdrop-filter, mix-blend-mode

will-change 원칙
  곧 변할 요소에만, 끝나면 해제
  메모리 비용 의식
```

---

## 🤔 생각해볼 문제

**Q1.** 카드의 hover 시 *살짝 떠오르는* 효과를 만들고 싶습니다. 어떤 속성을 쓰나요?

> **해설**: `transform: translateY(-4px)` + `box-shadow: ...`. 단 `box-shadow` 변경은 paint를 일으키므로 *항상 큰 shadow를 깔아두고 opacity로 변경*하는 트릭이 더 부드러움. 또는 `will-change: transform`을 hover 진입 직전에 부여, 떠난 후 제거.

**Q2.** 무한 스크롤 리스트의 카드 등장 애니메이션이 끊깁니다. 원인과 해결?

> **해설**: 각 카드를 등장할 때마다 *합성 레이어 만들기*가 비용. 미리 *가시 영역 근처*의 카드에 `will-change: transform`을 부여하거나 `content-visibility: auto`로 *오프스크린 카드는 렌더링 자체 지연*(Ch6-05).

**Q3.** `transform` 사용해도 *시각적 위치만 바뀌고 클릭 영역은 원래 자리*입니다. 어떻게 해결?

> **해설**: 정상 동작입니다. transform은 시각만, 클릭(hit-test)도 시각 위치를 따라가므로 *클릭 영역도 함께 이동*. 만약 "원래 자리"에서 클릭된다면 *다른 요소가 그 위에 있는* 경우. z-index, pointer-events 확인.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-05_z-index_함정-lightgrey?style=flat-square)](./05-z-index-trapped.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-Ch6_단위와_논리_속성-brightgreen?style=flat-square)](../modern-css-responsive/01-units-logical-properties.md)

</div>
