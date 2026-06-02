# Flexbox 흔한 함정 — overflow·중첩·텍스트 줄바꿈

---

## 🎯 핵심 질문

- Flex item이 컨테이너를 *왜 뚫고 나가는가*?
- `overflow: hidden`이 적용 안 되는 사례는?
- 중첩된 Flex에서 부모의 사이징 결정이 자식에 *얼마나 멀리* 전파되는가?
- 긴 텍스트 / `<pre>` / `<table>`이 Flex item으로 들어갈 때 흔한 문제는?
- `flex-wrap: wrap`이 줄바꿈을 보장하지 않는 경우는?

---

## 🔍 왜 이게 존재하는가

Flex는 *축 추상화*와 *분배 알고리즘*이 강력하지만, intrinsic sizing(콘텐츠 기반 측정)과 결합할 때 *의도하지 않은 결과*가 자주 납니다. 함정들의 원인은 거의 *min-width: auto* + *콘텐츠 측정*입니다.

---

## 😱 흔한 오해

### 오해 1: "Flex 자식은 항상 부모 안에 들어간다"

`min-width: auto`가 콘텐츠 최소 폭을 강제해 *부모를 뚫고 나갈 수* 있습니다. 그리고 `flex-shrink: 0`인 자식도 줄어들지 않아 같은 문제 발생.

### 오해 2: "`overflow: hidden`이면 무조건 잘린다"

자식이 `position: absolute`이고 *컨테이닝 블록*이 그 부모가 아니면(즉 더 위에서 positioned 조상 찾음) overflow가 영향 없음.

### 오해 3: "Flex로 만들면 자동 반응형"

`flex-wrap`을 안 주면 *한 줄에 다 우겨* 들어가려 시도. wrap을 줘도 *최소 폭*을 못 줄여서 wrap이 안 일어날 수 있음.

---

## ✨ 올바른 이해

### 함정 1: 부모를 뚫는 자식

원인: `min-width: auto` (Ch3-04 참고)

해결:
```css
.item { min-width: 0; }
/* 또는 */
.item { overflow: hidden; }
/* 또는 */
.item { word-break: break-word; }
```

### 함정 2: `<table>`/`<pre>`/`<img>`의 intrinsic size

```html
<div style="display: flex; width: 300px;">
  <pre>긴 코드 한 줄 ...</pre>
  <div style="flex: 1">메인</div>
</div>
```

`<pre>`는 줄바꿈 없이 *콘텐츠 width*를 그대로 요구. 결과는 컨테이너를 뚫음.

해결:
```css
pre { min-width: 0; overflow: auto; white-space: pre-wrap; }
```

### 함정 3: 중첩 Flex의 측정 폭주

```html
<div style="display: flex">
  <div style="display: flex; flex: 1">
    <div style="display: flex; flex: 1">
      ...
    </div>
  </div>
</div>
```

깊은 중첩에서 *콘텐츠 측정*이 다단계로 전파되어 측정 비용이 커짐. 가능한 한 *명시 basis*(예: `flex: 1 1 0`)로 측정 줄이기.

### 함정 4: `flex-wrap: wrap`이 무력화되는 경우

```html
<div style="display: flex; flex-wrap: wrap; width: 200px;">
  <div style="width: 300px">A</div>  <!-- 부모보다 큼 -->
</div>
```

자식 한 개의 *intrinsic 최소 폭*이 컨테이너보다 크면 wrap이 일어나도 그 자식 자체가 *뚫고 나감*.

해결: 자식에 `max-width: 100%` 부여.

### 함정 5: gap이 적용 안 되는 케이스

옛 브라우저(특히 Safari 14 이전)에서는 Flex에서 `gap` 미지원. 대신 `margin`을 음수로 상쇄하는 옛 패턴이 흔했음. 모던에서는 *전부 지원*되지만 *Internet Explorer는 무지원*.

---

## 🔬 내부 동작 원리

### 측정 폭주 시나리오

```
중첩된 flex container A > B > C
각자 flex: 1, basis: auto

A는 자식 B의 size를 결정해야 함
  → B의 intrinsic size 측정
    → B는 자식 C의 size를 결정해야 함
      → C의 intrinsic size 측정
        ...
→ 깊은 트리에서 N단계 측정
```

해결: 한 곳에 *명시 basis*(0 또는 px 값)를 두면 그 위 측정 차단.

### tabular 콘텐츠와 flex 충돌

```
<table>은 자기만의 알고리즘으로 width를 결정 (table layout algorithm)
flex container 안에 두면 *flex item의 사이징*과 *table의 자기 사이징*이 충돌
→ table이 "더 크게 자라야 한다"고 우기는 경우
→ 함정: table-layout: fixed 또는 width: 100% + min-width: 0
```

---

## 💻 실험으로 확인하기

### 실험 1: 텍스트 함정

```html
<style>
  .a { display: flex; width: 300px; border: 1px solid; gap: 4px; margin-bottom: 8px; }
  .a > div { background: lightblue; padding: 4px; }
</style>

<!-- 함정: 긴 URL이 부모를 뚫음 -->
<div class="a">
  <div>https://example.com/very/long/path/that/breaks/the/layout</div>
  <div>Side</div>
</div>

<!-- 해결 -->
<div class="a">
  <div style="min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">https://example.com/very/long/path/that/breaks/the/layout</div>
  <div>Side</div>
</div>
```

### 실험 2: 중첩 flex 자식의 height 100%

```html
<style>
  .outer { display: flex; flex-direction: column; height: 300px; border: 1px solid; }
  .middle { flex: 1; display: flex; flex-direction: column; border: 1px solid red; }
  .inner { flex: 1; background: lightblue; overflow: auto; }
  /* min-height: 0 없으면 inner의 콘텐츠가 컨테이너를 뚫음 */
  .middle, .inner { min-height: 0; }
</style>
<div class="outer">
  <header style="background: yellow;">Header</header>
  <div class="middle">
    <div class="inner">
      매우 매우 매우 긴 콘텐츠...
      <br>1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10
    </div>
  </div>
</div>
```

→ `min-height: 0` 없으면 `inner`가 콘텐츠 크기로 자라 부모를 뚫음.

### 실험 3: gap 호환성

```html
<div style="display: flex; gap: 16px;">
  <div>A</div>
  <div>B</div>
</div>
```

Safari 14 이하에서 gap이 적용 안 됨. 모던 브라우저에서는 정상.

---

## ⚡ 성능 임팩트

| 함정 | 비용 |
|------|------|
| intrinsic 측정 폭주(중첩 flex) | O(N × depth) 측정 |
| `min-width: auto` 측정 | 콘텐츠 측정 |
| `overflow: hidden` BFC 생성 | 격리 효과로 *오히려* 무효화 범위 축소 |
| `word-break: break-word` | 줄바꿈 후보 계산 늘어남 |

→ 디자인 시스템 컴포넌트 루트에 `min-width: 0; min-height: 0`을 *기본*으로 두는 게 측정 비용·예측 가능성 모두에 유리.

---

## 🤔 트레이드오프

| 해결책 | 장점 | 단점 |
|--------|------|------|
| `min-width: 0` | 가장 안전, 가벼움 | 콘텐츠 잘림 가능 |
| `overflow: hidden` | 자연 잘림 + BFC | 그림자 잘림 |
| `text-overflow: ellipsis` | 줄임표로 UX 보존 | `white-space: nowrap` 필요(여러 줄 불가, `-webkit-line-clamp` 별도) |
| Grid로 대체 | 2D + 명시 트랙으로 측정 단순 | 1D 분배 단순함 손실 |

---

## 📌 핵심 정리

```
함정 원흉 대부분은 min-width: auto + intrinsic 측정

체크리스트
  □ Flex item에 min-width: 0 (column이면 min-height: 0)
  □ 긴 텍스트는 text-overflow: ellipsis 또는 word-break: break-word
  □ <table>, <pre>는 별도 처리
  □ 깊은 중첩에는 명시 basis로 측정 차단
  □ flex-wrap만으론 부족 — 자식 max-width: 100%도 함께

디자인 시스템 루트 컴포넌트
  min-width: 0;
  min-height: 0;
  를 기본 컨벤션으로
```

---

## 🤔 생각해볼 문제

**Q1.** Flex 자식에 `position: absolute`를 줬더니 *원래 자리의 공간*은 그대로입니다. 왜?

> **해설**: out of flow가 되어 분배에서 빠지지만, *상위 positioned 조상*이 없으면 viewport 기준이 됩니다. 그리고 다른 Flex item들은 자기 자리에서 그대로 — 자리를 *비워주지 않음*. 만약 컨테이너 기준 absolute가 의도라면 컨테이너에 `position: relative` 필요.

**Q2.** `flex-wrap: wrap`인데 줄바꿈이 안 일어나는 경우는?

> **해설**: 자식 하나의 *intrinsic 최소 폭*이 컨테이너보다 크거나, 모든 자식이 `flex-shrink: 0`이라 줄어들지 않거나, gap 합이 크지 않으면 wrap이 일어날 *조건이 안 됨*. 자식에 `max-width`, `min-width: 0` 검토.

**Q3.** 코드 블록(`<pre><code>`)을 카드 안에 넣었더니 가로 스크롤이 나옵니다. 어떻게 풀까요?

> **해설**: `pre { min-width: 0; overflow-x: auto; }`. min-width: 0이 카드 컨테이너를 안 뚫게 하고, overflow-x: auto로 *코드 블록 안에서만* 스크롤이 생기게. `white-space: pre-wrap`을 쓰면 가로 스크롤 없이 줄바꿈도 가능.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-04_자동_마진과_함정-lightgrey?style=flat-square)](./04-auto-margin-min-width-auto.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-Ch4_Grid_컨테이너_구조-brightgreen?style=flat-square)](../grid-algorithm/01-grid-container-structure.md)

</div>
