# 포지셔닝과 포함 블록 — 5가지 position과 각자의 컨테이닝 블록

---

## 🎯 핵심 질문

- static / relative / absolute / fixed / sticky의 *5가지가 정확히 어떻게 다른가*?
- 각 포지셔닝이 참조하는 *컨테이닝 블록(containing block)* 결정 규칙은?
- "흐름 안(in flow)"과 "흐름 밖(out of flow)" 차이가 *레이아웃*에 어떻게 보이는가?
- `top`/`left`가 *어디부터* 측정되는가? padding box인가 border box인가?
- relative의 *이상한 점*: 자기 자리를 *유지하면서* 시각적으로만 이동하는 이유?

---

## 🔍 왜 이게 존재하는가

```
일반 흐름(static)만으로는:
  - 모달 같은 viewport 고정
  - 툴팁 같은 기준점 옆 정렬
  - 헤더 같은 스크롤 시 고정
이 어려움.

→ position 속성이 *흐름에서 빠지거나 좌표 기준을 바꾸는* 5가지 메커니즘 제공
```

---

## 😱 흔한 오해

### 오해 1: "relative는 자기 자리를 비우고 이동한다"

**비우지 않습니다.** 자기 *원래 자리*는 그대로 두고 *그림만* 옮깁니다. 다른 요소는 *원래 자리* 기준으로 배치됩니다.

### 오해 2: "absolute는 부모를 기준으로 한다"

부모가 아니라 *가장 가까운 positioned 조상* 기준입니다(Ch5-02에서 상세). 없으면 *초기 컨테이닝 블록*(보통 viewport).

### 오해 3: "fixed는 항상 viewport 기준"

대부분 그렇지만, *조상에 `transform`이나 `filter`나 `will-change` 등이 있으면* 그 조상이 *컨테이닝 블록*이 됩니다. fixed의 거의 모든 함정의 원인.

---

## ✨ 올바른 이해

### 5가지 position

| 값 | 흐름 | 컨테이닝 블록 | top/left 효과 |
|----|------|--------------|--------------|
| `static` (기본) | in flow | 부모 padding box | 무시 |
| `relative` | in flow (자리 유지) | 자기 자신 (그림만 이동) | 자기 박스 *그림*을 offset |
| `absolute` | out of flow | 가장 가까운 positioned 조상 | 그 박스 기준 좌표 |
| `fixed` | out of flow | viewport (단 transform 조상 있으면 그 조상) | viewport 기준 |
| `sticky` | in flow(보통) → out of flow(임계값) | 스크롤 컨테이너 | 임계값에서 fixed처럼 |

### 컨테이닝 블록(containing block)이란?

```
어떤 박스의 *위치 기준*이 되는 영역
  - 그 박스가 사용하는 좌표계 원점
  - %, top/left 등 값의 기준
  - width/height의 % 기준 (height는 부모 height에 의존)
```

position에 따라 컨테이닝 블록이 *어디로 점프*하는지가 핵심.

---

## 🔬 내부 동작 원리

### static과 relative의 차이

```
static:
  레이아웃에 정상 참여
  top/left 무시

relative:
  레이아웃은 static처럼 (원래 자리 그대로 점유)
  paint 단계에서 top/left만큼 *시각적 offset*
  → 다른 요소는 *원래 자리*를 기준으로 배치
  → "유령 자리" 효과
```

### absolute의 좌표 기준

```
1. 가장 가까운 *positioned 조상*을 거슬러 올라가며 탐색
2. 못 찾으면 *initial containing block*(viewport 사이즈의 가상 영역)
3. top/left는 그 컨테이닝 블록의 *padding edge* 기준
4. 자기는 흐름에서 빠짐 → 다른 요소에 영향 없음
```

### fixed의 컨테이닝 블록

```
일반적: viewport
예외: 조상 중 하나라도 다음 속성을 가지면 *그 조상*이 CB
  - transform (none 외)
  - perspective
  - filter
  - will-change: transform / perspective / filter
  - contain: paint / layout / strict / content

→ "fixed가 viewport에 안 붙는다" 함정의 99%는 이것
```

### sticky 동작

```
일반적으로 relative처럼 in flow
스크롤 컨테이너 안에서 임계값(top: 0 등)에 도달하면
  paint 시 viewport(아니 *스크롤 컨테이너 시야*)에 *고정된 위치*에 그림
다음 sticky element가 밀어내거나, 부모 컨테이너를 벗어나면 다시 흐름으로
```

(Ch5-03에서 자세히)

---

## 💻 실험으로 확인하기

### 실험 1: relative의 자리 유지

```html
<style>
  .row > div { width: 80px; height: 60px; background: lightblue; display: inline-block; margin: 4px; }
  .moved { position: relative; top: 30px; left: 30px; background: pink; }
</style>
<div class="row">
  <div>A</div>
  <div class="moved">B (moved)</div>
  <div>C</div>
</div>
```

→ B가 시각적으로 이동했지만 A와 C는 *B의 원래 자리*를 기준으로 정렬. B 자리가 *빈 공간으로 남아 있음*.

### 실험 2: absolute의 조상 탐색

```html
<style>
  .outer { background: lightgrey; padding: 30px; }
  .inner { background: lightyellow; padding: 30px; }
  .deepest { background: lightblue; padding: 30px; position: relative; /* CB */ }
  .pin { position: absolute; top: 0; right: 0; background: red; color: white; padding: 4px; }
</style>
<div class="outer">
  <div class="inner">
    <div class="deepest">
      <span class="pin">NEW</span>
    </div>
  </div>
</div>
```

→ NEW는 *deepest*(가장 가까운 positioned 조상)의 우측 상단.

### 실험 3: fixed가 transform에 갇힘

```html
<style>
  .wrap { transform: translate(0); padding: 100px; background: lightgrey; }
  .fix { position: fixed; top: 0; right: 0; background: red; color: white; padding: 8px; }
</style>
<div class="wrap">
  fixed가 viewport에 안 붙고 *wrap의 우측 상단*에 붙는다.
  <div class="fix">FIXED?</div>
</div>
```

→ `transform: translate(0)`이 *fixed의 CB를 wrap으로 변경*. 모달이 갑자기 viewport에 안 붙는 함정의 정체.

### 실험 4: 4-edge 모두 0 = 채우기

```html
<style>
  .box { position: relative; width: 300px; height: 200px; background: lightgrey; }
  .fill { position: absolute; inset: 0; background: pink; }
  /* inset: 0; = top: 0; right: 0; bottom: 0; left: 0; */
</style>
<div class="box">
  <div class="fill"></div>
</div>
```

→ `inset: 0`만으로 부모 안을 *완전히 채움*. 오버레이 패턴의 모던 표기.

---

## ⚡ 성능 임팩트

| 변경 | 비용 |
|------|------|
| `position: static` → `relative` | 추가 레이아웃 비용 거의 없음 |
| `position: absolute` 동적 추가 | 자기 위치 재계산, 부모 흐름은 안 흔듦 |
| `top`/`left` 변경 | reflow |
| `transform: translate()`로 대체 | reflow 없음 (페인트만) |

→ 애니메이션은 `top`/`left` 대신 `transform`. Ch5-06.

---

## 🤔 트레이드오프

| 패턴 | 적합 |
|------|------|
| relative + absolute 자식 | 컴포넌트 *경계* 안에서 절대 위치 |
| fixed 모달 | viewport 고정 (단 transform 조상 주의) |
| sticky 헤더 | 스크롤 컨테이너 안 고정 (Ch5-03) |
| `inset: 0` | 부모 채우기 (margin/border/padding 조절도 가능) |

---

## 📌 핵심 정리

```
static  : 일반 흐름, top/left 무시
relative: 흐름 유지(자리 그대로) + 시각 offset
absolute: 흐름 빠짐, 가장 가까운 positioned 조상이 CB
fixed   : 흐름 빠짐, viewport CB (transform 조상 있으면 갇힘)
sticky  : 흐름 유지 → 임계값에서 고정

inset: 0 = top:0 right:0 bottom:0 left:0 한 줄

함정
  fixed가 viewport에 안 붙음 → 조상의 transform/filter/will-change 확인
  relative 이동해도 자리 유지 → 다른 요소가 안 채워줌
```

---

## 🤔 생각해볼 문제

**Q1.** "absolute 자식이 부모의 padding 영역까지 채우게 하려면?"

> **해설**: 부모에 `position: relative` + 자식에 `inset: 0` (padding box까지). border가 부모에 있어도 자식은 padding edge까지 채웁니다.

**Q2.** sticky가 *작동을 안 하는* 흔한 원인은?

> **해설**: 스크롤 컨테이너인 부모 *중 하나라도 `overflow: hidden`*이면 sticky의 스크롤 컨테이너로 인식되어 *그 컨테이너 시야 안에서* 동작. 또는 부모에 *height 없음*이면 스크롤이 없어 임계값 도달 불가. Ch5-03 참고.

**Q3.** 모달을 만들 때 fixed 대신 `dialog` element를 쓰는 게 좋은 이유는?

> **해설**: `<dialog>`는 *Top Layer*에 렌더링되어 *모든 stacking context를 무시*하고 화면 최상위에 표시됩니다. transform 조상 함정 회피 + 접근성 자동 처리(포커스 트랩, ESC 처리). 모던 권장.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-Ch4_Subgrid-lightgrey?style=flat-square)](../grid-algorithm/06-subgrid.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-02_absolute의_기준-brightgreen?style=flat-square)](./02-absolute-positioning-ancestor.md)

</div>
