# 서식 컨텍스트(Formatting Context) — 박스들이 따르는 "레이아웃 규칙 공간"

---

## 🎯 핵심 질문

- "Formatting Context"는 정확히 무엇을 뜻하는가?
- 어떤 박스가 *어떤 FC* 안에 들어가는지는 누가 결정하는가?
- BFC / IFC / Flex FC / Grid FC / Table FC는 각각 어떤 *규칙*을 적용하는가?
- 같은 트리에서 부모와 자식이 *다른 FC*에 속할 수 있는가?
- "이 박스는 흐름 안에 있다(in flow)"는 말의 의미는?

---

## 🔍 왜 이게 존재하는가

같은 `<div>`라도 *부모가 무엇이냐*에 따라 완전히 다르게 배치됩니다.

```html
<div>A</div>  <!-- 부모가 보통 → 위에서 아래로 쌓임 -->

<div style="display: flex">
  <div>A</div>  <!-- 부모가 flex → 옆으로 나란히 -->
  <div>B</div>
</div>

<div style="display: grid; grid-template-columns: 1fr 1fr">
  <div>A</div>  <!-- 부모가 grid → 셀에 배치 -->
  <div>B</div>
</div>
```

`<div>` 자체는 그대로인데 배치 규칙이 바뀝니다. *부모가 어떤 Formatting Context를 만드느냐*가 결정하기 때문입니다.

---

## 😱 흔한 오해

### 오해 1: "FC는 박스의 속성이다"

FC는 박스의 속성이 아니라 *부모 컨테이너가 만드는 환경*입니다. 자식 박스는 그 환경의 규칙을 따릅니다. `display: flex` 자식은 *Flex item이 됩니다* — 부모가 그렇게 만들었기 때문입니다.

### 오해 2: "Flexbox 안에서는 block 자식도 inline처럼 된다"

block/inline 구분이 *사라집니다*. Flex 컨테이너 안에서 자식은 "Flex item"이라는 단일 종류로 동일하게 다뤄집니다. `display: inline`도 무력화됩니다.

### 오해 3: "BFC는 새 것이 아니라 디폴트다"

루트(`<html>`)는 *Initial Containing Block*이라는 BFC를 만듭니다. 일반 block 컨테이너는 같은 BFC를 *이어받지만*, BFC 생성 트리거가 있으면 *새 BFC*를 만듭니다(Ch2-03).

---

## ✨ 올바른 이해

### 주요 FC 종류

| FC | 컨테이너 생성 트리거 | 자식 배치 규칙 |
|----|---------------------|---------------|
| **Block FC (BFC)** | `<html>`, `overflow != visible`, `display: flow-root`, float 등 | 블록 위→아래, 인라인 좌→우, margin collapse |
| **Inline FC (IFC)** | 블록 컨테이너 안 inline 컨텐츠 | 좌→우, line box 형성, baseline 정렬 |
| **Flex FC** | `display: flex` / `inline-flex` | main/cross 축, grow/shrink 분배 |
| **Grid FC** | `display: grid` / `inline-grid` | 2D 트랙, 셀 배치 |
| **Table FC** | `display: table` 계열 | 행/셀 정렬 |
| **Multi-column FC** | `column-count`, `column-width` | 콘텐츠를 컬럼으로 분할 |

### "흐름(in flow)" vs "흐름 밖(out of flow)"

```
in flow
  - 일반 정상 배치 (다른 박스와 공간을 다툼)

out of flow
  - position: absolute / fixed
  - float (부분적)
  - 다른 박스의 레이아웃에 영향 안 주거나 부분 영향
```

absolute로 위치를 잡은 박스는 *부모 BFC의 흐름에서 빠지지만*, 자기 자신은 BFC를 만들 수 있습니다.

### FC의 *경계* 의미

FC 안의 일은 FC 안에서 끝납니다.

```
BFC 안의 float는 그 BFC를 벗어나 다음 BFC의 콘텐츠를 침범할 수 없음
→ 그래서 BFC가 "float clear용"으로 자주 쓰임 (Ch2-03)
```

---

## 🔬 내부 동작 원리

### 한 박스가 *어느 FC*에 속하는지 결정 순서

```
박스 B의 FC 결정:
  1. B의 부모 컨테이너 C의 display 값을 본다
  2. C가 Flex/Grid/Table FC를 만든다면 B는 그 FC의 아이템
  3. C가 일반 block 컨테이너면 B는 C가 속한 BFC의 일부 (또는 C가 새 BFC 시작했으면 그 BFC)
  4. B 자신이 BFC 트리거를 가지면 B는 "내부적으로" 새 BFC를 만들지만 외부적으로는 부모 FC의 아이템
```

### FC와 박스의 *역할*

박스는 두 가지 역할을 동시에 가질 수 있습니다.

```
어떤 div A
  - 부모 입장: Flex item (Flex FC의 일부)
  - 자신 입장: 내부에 자식들이 있고, 그 자식들의 컨테이너로서 새 BFC를 만들 수도 있음

→ "A는 Flex item이면서 BFC 컨테이너다"
```

이 이중 역할이 `display: flex`인 컴포넌트 *내부*에서도 일반 block 흐름이 정상 작동하는 이유입니다.

---

## 💻 실험으로 확인하기

### 실험 1: 부모가 FC를 바꾸면 자식 배치가 바뀐다

```html
<style>
  .wrap { border: 2px solid; padding: 10px; margin-bottom: 10px; }
  .flex { display: flex; }
  .grid { display: grid; grid-template-columns: 1fr 1fr 1fr; }
  div > div { background: lightblue; padding: 10px; margin: 4px; }
</style>

<div class="wrap"><div>A</div><div>B</div><div>C</div></div>
<div class="wrap flex"><div>A</div><div>B</div><div>C</div></div>
<div class="wrap grid"><div>A</div><div>B</div><div>C</div></div>
```

→ 자식 자체는 `<div>`로 같지만 부모 FC가 달라 배치가 셋 다 다름.

### 실험 2: BFC 격리

```html
<style>
  .a { float: left; width: 100px; height: 100px; background: red; margin-right: 10px; }
  .b1 { background: lightgreen; }                       /* 일반 - float 침범 */
  .b2 { background: lightblue; display: flow-root; }    /* 새 BFC - 격리됨 */
</style>

<div class="a"></div>
<div class="b1">B1 텍스트가 float 옆으로 흘러간다 ...</div>

<hr>

<div class="a"></div>
<div class="b2">B2 텍스트는 새 BFC라 float 영역을 침범 못해서 옆으로만 흐른다 ...</div>
```

`display: flow-root`로 새 BFC를 만들면 그 안의 텍스트가 *float를 피해* 배치됩니다. Ch2-03에서 상세.

### 실험 3: DevTools에서 FC 확인

DevTools > Elements > Layout 패널은 *Grid*와 *Flex* 컨테이너를 표시합니다. 다른 FC는 명시적 표시는 없지만 Computed > display로 확인 가능.

---

## ⚡ 성능 임팩트

| FC 변경 | 비용 |
|---------|------|
| `display: flex` 동적 추가 | 자식 전부 재배치 (해당 서브트리 reflow) |
| BFC 트리거 추가(`overflow: hidden`) | 격리되어 *오히려 비용 줄 수 있음* |
| `display: contents` (자기 박스 없애기) | 매칭/캐스케이드는 같지만 박스 자체 미생성 |

`display: contents`는 자기 박스를 안 만들고 *자식들을 부모 FC에 직접* 노출시키는 특이 케이스. Flex/Grid 자식 래핑 div를 *제거*하는 효과로 자주 씀.

---

## 🤔 트레이드오프

| 결정 | 적합 시 |
|------|--------|
| 일반 BFC | 텍스트 흐름, 문서형 콘텐츠 |
| Flex FC | 1차원 정렬, 분배 |
| Grid FC | 2차원 배치, 명시적 트랙 |
| Table FC | *데이터*만 (의미 보존), 레이아웃에 쓰지 말 것 |

---

## 📌 핵심 정리

```
Formatting Context = 박스들이 따르는 배치 규칙 공간

종류
  Block FC (BFC)    - 위→아래 블록, margin collapse
  Inline FC (IFC)   - 좌→우 인라인, line box
  Flex FC           - main/cross 축, 분배
  Grid FC           - 2D 트랙
  Table FC          - 행/셀

FC는 부모가 만든다 (display로 결정)
한 박스는 [아이템 역할 + 컨테이너 역할]을 동시에 할 수 있음
in flow / out of flow는 다른 박스에 영향을 주는지의 구분
```

---

## 🤔 생각해볼 문제

**Q1.** Flex 컨테이너 자식에 `display: inline-block`을 줬습니다. 어떻게 동작하나요?

> **해설**: 무시됩니다 — Flex item이 되어 `display: block`처럼 다뤄집니다. Flex container는 자식의 display의 *블록화(blockification)*를 수행합니다(inline → block).

**Q2.** `<table>` 안의 `<div>`는 어떻게 배치되나요?

> **해설**: Table FC는 *table-row*, *table-cell* 같은 특정 display를 기대합니다. 그 외 일반 `<div>`는 *anonymous table objects*가 자동 생성되어 감싸집니다. 그래서 의도치 않은 박스 트리가 만들어질 수 있어 `<table>` 레이아웃은 권장되지 않습니다.

**Q3.** `display: contents`를 Flex item에 주면 어떻게 되나요?

> **해설**: 그 박스 자체는 사라지고, 그 자식들이 *직접* Flex 컨테이너의 아이템이 됩니다. 시맨틱 마크업(`<section>`, `<article>`)을 유지하면서 박스 트리에서 빼고 싶을 때 유용. 단 일부 브라우저에서 접근성 트리 처리가 일관적이지 않을 수 있음.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-01_박스_모델_기초-lightgrey?style=flat-square)](./01-box-model-basics.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-03_BFC-brightgreen?style=flat-square)](./03-block-formatting-context.md)

</div>
