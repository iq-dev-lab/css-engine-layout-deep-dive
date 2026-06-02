# 단위와 논리 속성 — px / em / rem / vw·dvh와 쓰기 방향에 따른 속성

---

## 🎯 핵심 질문

- `px / em / rem / %`는 각각 *무엇의* 비율인가? (Ch1-04 복습 + 깊이)
- `vw / vh / dvh / svh / lvh`는 모바일 주소창 동적 변화를 어떻게 다루는가?
- `margin-inline-start`처럼 *논리 속성*이 `margin-left`보다 권장되는 이유?
- RTL(아랍어, 히브리어) 환경에서 논리 속성이 *자동으로 좌우를 뒤집는* 메커니즘?
- 한 디자인 시스템에서 단위를 *어떻게 일관되게* 선택할 것인가?

---

## 🔍 왜 이게 존재하는가

CSS에는 *고정 단위*(px), *상대 단위*(em, rem, %), *뷰포트 단위*(vw, vh, dvh)가 공존합니다. 각각이 *어디서 얼마나 변하는지*를 알아야 반응형·접근성·다국어를 동시에 충족할 수 있습니다.

---

## 😱 흔한 오해

### 오해 1: "1rem = 16px"

기본값은 그렇지만, 사용자가 *브라우저 글자 크기 설정*을 키우면 1rem이 18~24px이 됩니다. `rem` 사용은 *접근성 존중*의 일부.

### 오해 2: "100vh = 모바일 viewport 높이"

iOS Safari의 주소창이 사라지면 *vh가 갑자기 커집니다* → 콘텐츠 점프. 이걸 해결하려고 `dvh`(dynamic), `svh`(small), `lvh`(large)가 추가됨.

### 오해 3: "`margin-left`만 알면 충분"

다국어 UI에서 `margin-left`는 *항상 시각적 왼쪽*. RTL에서는 의미가 뒤집힘. `margin-inline-start`는 *글자 흐름 시작 쪽*이라 RTL에서 자동으로 오른쪽.

---

## ✨ 올바른 이해

### 단위별 기준점 정리

| 단위 | 기준 | 변하는 시점 |
|------|------|------------|
| `px` | 디스플레이 픽셀(보통 CSS 픽셀) | 변하지 않음 |
| `em` | 자기 자신의 font-size (font-size 자체에서는 부모) | font-size 변경 시 |
| `rem` | `<html>`의 font-size | 루트 변경/사용자 설정 |
| `%` (width) | 포함 블록 width | 부모 크기 |
| `%` (height) | 포함 블록 height (없으면 무시) | 부모 height |
| `%` (font-size) | 부모 font-size | 부모 변경 |
| `vw` / `vh` | viewport 너비/높이 1% | 뷰포트 리사이즈 |
| `dvh` | *동적* viewport height | 모바일 주소창 변동에 따라 |
| `svh` | *Smallest* viewport height (주소창 보일 때) | 거의 안 변함 |
| `lvh` | *Largest* viewport height (주소창 사라졌을 때) | 거의 안 변함 |
| `vmin` / `vmax` | 두 viewport 차원 중 작/큰 쪽 | 리사이즈 |
| `ch` | 폰트의 "0" 글자 너비 | 폰트/크기 변경 |
| `ex` | 폰트의 x-height | 폰트/크기 변경 |

### 뷰포트 단위 모바일 함정

```
iOS Safari:
  주소창 보일 때 viewport = 720px (예시)
  주소창 사라지면 viewport = 800px
  
100vh = 800px (lvh와 같음)
→ 처음 로드 시 콘텐츠가 viewport보다 크게 잡혀 *스크롤로만 밀려나는* 영역
→ 사용자가 처음 보는 화면이 잘림

해결:
  100svh: 항상 최소값(720) → 안전
  100dvh: 실시간 변동 → 부드럽지만 *resize 이벤트 폭증*
  100lvh: 최대값
```

### 논리 속성 매핑

| 물리 속성 | 논리 속성 | LTR에서 | RTL에서 |
|----------|----------|--------|---------|
| `margin-left` | `margin-inline-start` | 좌 | 우 |
| `margin-right` | `margin-inline-end` | 우 | 좌 |
| `margin-top` | `margin-block-start` | 상 | 상 (일반적으로) |
| `margin-bottom` | `margin-block-end` | 하 | 하 |
| `width` | `inline-size` | 가로 | 가로 |
| `height` | `block-size` | 세로 | 세로 |
| `left` / `right` | `inset-inline-start` / `inset-inline-end` | - | 뒤집힘 |

`inline`은 *글자 흐름 방향*, `block`은 *줄이 쌓이는 방향*. `writing-mode: vertical-rl`이면 *block이 가로*, *inline이 세로*가 됨.

---

## 🔬 내부 동작 원리

### `rem`이 사용자 설정을 따라가는 이유

```
1. 브라우저 설정 > 기본 글자 크기 변경
2. <html>의 used font-size가 그 값으로 갱신
3. rem 기반 모든 length가 *재계산*
4. 레이아웃 다시
```

`px` 기반 디자인은 이 과정에서 *반응하지 않음* → 시력 약한 사용자가 글자 크기 키워도 *우리 디자인은 그대로*.

### `dvh` 변화 추적

```
브라우저가 주소창 변화 감지
  → viewport 사이즈 갱신
  → dvh 기반 사이즈 재계산
  → reflow + repaint

→ dvh를 너무 많이 쓰면 모바일 스크롤 중 *지속적 reflow*
   가능한 한 *고정 + transform* 조합으로 효과를 흉내내기
```

### 논리 속성 swap 메커니즘

```html
<html dir="rtl">
  <style>
    .card { padding-inline-start: 16px; }
  </style>
</html>
```

브라우저:
1. `dir="rtl"` 감지
2. `padding-inline-start` → `padding-right`로 매핑
3. 페인트 시 우측에 패딩

별도 RTL 스타일시트 *불필요*.

---

## 💻 실험으로 확인하기

### 실험 1: 단위 비교

```html
<style>
  html { font-size: 16px; }
  .container { width: 400px; padding: 16px; background: lightblue; }
  .container div { background: white; margin: 4px 0; padding: 4px; }
  .a { width: 200px; }     /* 고정 */
  .b { width: 50%; }       /* 부모 width = 400 → 200 */
  .c { width: 10em; }      /* 자기 font-size 16 → 160 */
  .d { width: 10rem; }     /* root 16 → 160 */
  .e { width: 50vw; }      /* viewport 50% */
</style>
<div class="container">
  <div class="a">200px</div>
  <div class="b">50%</div>
  <div class="c">10em</div>
  <div class="d">10rem</div>
  <div class="e">50vw</div>
</div>
```

브라우저 폭/zoom 변경 시 각 단위의 반응 관찰.

### 실험 2: dvh vs vh

```html
<style>
  .vh { height: 100vh;  background: red; }
  .dvh { height: 100dvh; background: blue; }
  .svh { height: 100svh; background: green; }
  div { color: white; padding: 8px; }
</style>
<div class="vh">100vh</div>
<div class="dvh">100dvh</div>
<div class="svh">100svh</div>
```

모바일에서 주소창을 보이고 숨기면서 높이 변화 관찰.

### 실험 3: RTL과 논리 속성

```html
<style>
  .card {
    padding-inline-start: 16px;
    border-inline-start: 4px solid red;
    background: lightblue;
  }
</style>

<div dir="ltr">
  <div class="card">LTR — 시작이 왼쪽</div>
</div>

<div dir="rtl">
  <div class="card">RTL — 시작이 오른쪽</div>
</div>
```

→ 같은 CSS로 좌우가 자동 전환.

### 실험 4: 사용자 글자 크기 존중

브라우저 설정 > "글자 크기"를 20px로 변경:

```html
<style>
  .a { font-size: 16px; }   /* 사용자 설정 무시 → 항상 16 */
  .b { font-size: 1rem; }   /* 사용자 설정에 따라 20 */
</style>
<p class="a">px 기반 (커지지 않음)</p>
<p class="b">rem 기반 (커짐)</p>
```

---

## ⚡ 성능 임팩트

- `dvh` 추적은 *모바일 스크롤마다 reflow* 가능 → 너무 많은 곳에 두지 않기.
- `rem`은 root font-size 변경 시 *전체 재계산* — 일반적으론 변경 안 함.
- `vw`/`vh`는 *리사이즈마다 재계산* — 한 줄 안에서만 쓰는 게 좋음.

---

## 🤔 트레이드오프

| 단위 | 적합 |
|------|------|
| `px` | 보더, 그림자 같은 *작은 시각 디테일* |
| `rem` | font-size, padding, margin (디자인 시스템 토큰) |
| `em` | 컴포넌트 내부 비율 (아이콘, 버튼 padding) |
| `%` | 폭 비율 (그리드 아이템) |
| `vw/vh` | 풀스크린 효과 |
| `dvh/svh/lvh` | 모바일 viewport 정확성 |
| `ch` | 텍스트 컨테이너 가독성 폭 (예: `max-width: 65ch`) |
| 논리 속성 | 다국어 UI 모두에 권장 |

---

## 📌 핵심 정리

```
단위 기준점
  px: 디스플레이 픽셀 (사용자 설정 무시)
  em: 자기 font-size (font-size 자체는 부모)
  rem: <html> font-size (사용자 설정 존중)
  %(width): 포함 블록 width
  %(height): 포함 블록 height (auto면 무시)
  vw/vh: viewport
  dvh: 모바일 주소창 동적 반영
  svh/lvh: 작/큰 viewport 고정값

논리 속성
  margin-inline-start = LTR이면 left, RTL이면 right
  글자 흐름·쓰기 방향 자동 대응

권장
  디자인 시스템 토큰: rem (접근성)
  컴포넌트 내부: em
  모바일 풀스크린: dvh + lvh 폴백
  다국어: 논리 속성
```

---

## 🤔 생각해볼 문제

**Q1.** `100vh`로 풀스크린 히어로를 만들었는데 모바일에서 콘텐츠 일부가 잘립니다. 해결?

> **해설**: `min-height: 100svh; height: 100dvh;`. svh로 *항상 보이는 안전선* 보장, dvh로 *주소창 사라졌을 때 자연스럽게 커짐*. 또는 `100lvh`로 *항상 큰 viewport 기준*으로 깔고 콘텐츠는 위쪽에만.

**Q2.** 디자인 시스템에서 *전부 rem*으로 통일하면 단점은?

> **해설**: 컴포넌트 *내부 비율*이 root 변경에 휘둘림. 예: 버튼의 padding이 rem이면 사용자가 글자 크기 키울 때 패딩도 함께 커져 *비율 깨짐*. 컴포넌트 내부는 `em`(자기 font-size 기준)으로 *비율 유지*가 일반적 패턴.

**Q3.** `margin-left: auto`를 논리 속성으로 쓰려면?

> **해설**: `margin-inline-start: auto`. RTL에서 자동으로 우측 push. Flex toolbar의 "끝으로 보내기" 패턴(Ch3-04)의 다국어 버전.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-Ch5_transform-lightgrey?style=flat-square)](../positioning-stacking/06-transform-paint-composite.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-02_Container_Queries-brightgreen?style=flat-square)](./02-container-queries.md)

</div>
