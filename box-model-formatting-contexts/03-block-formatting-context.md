# 블록 서식 컨텍스트(BFC) — float 포함·margin collapse 차단의 격리 단위

---

## 🎯 핵심 질문

- 새 BFC가 *언제* 생성되는가? (7가지 트리거)
- BFC가 float를 포함하고 margin collapse를 차단하는 *이유*는?
- `overflow: hidden`이 옛날부터 clearfix로 쓰인 이유와 모던 대안은?
- `display: flow-root`는 무엇을 위해 새로 추가됐는가?
- BFC 안의 박스가 *부모 BFC 가장자리를 침범할 수 없는* 이유는?

---

## 🔍 왜 이게 존재하는가

```html
<div class="container">
  <img src="..." style="float: left; width: 100px">
  <p>긴 텍스트가 float 옆으로 흐른다 ...</p>
</div>
```

이 경우 *container*의 높이는 자식만으로는 결정 안 됩니다 — float가 *흐름에서 빠졌기* 때문. container는 텍스트만큼만 자라고, float이 *container를 뚫고 나옵니다*. 이걸 막으려면 container를 *새 BFC*로 만들어야 합니다.

---

## 😱 흔한 오해

### 오해 1: "BFC = block layout"

block layout(일반 위→아래 배치)과 BFC는 다릅니다. 일반 block 컨테이너는 *부모의 BFC를 공유*합니다. BFC는 *격리된 새 영역*입니다.

### 오해 2: "`overflow: hidden`이 clearfix의 정석이다"

옛날에 BFC를 만드는 가장 간단한 방법이라 자주 쓰였지만, **부작용으로 자식의 그림자/툴팁이 잘립니다**. 모던에서는 `display: flow-root`가 BFC만 만들고 overflow는 visible로 유지합니다.

### 오해 3: "BFC 안 자식의 margin은 절대 collapse하지 않는다"

자식들 *서로 간*의 collapse는 일어납니다. BFC가 막는 건 *부모와 첫/마지막 자식 사이*의 collapse입니다. Ch2-04에서 자세히.

---

## ✨ 올바른 이해

### 새 BFC 생성 트리거 (대표 7가지)

```
1. <html> 루트 → Initial Containing Block (자동 BFC)
2. float != none
3. position: absolute / fixed
4. display: inline-block / table-cell / table-caption / flex / grid / flow-root
5. overflow != visible (hidden, auto, scroll, clip)
6. contain: layout / content / paint
7. column-count != auto
```

> `display: flow-root`는 *오로지 BFC만* 만들기 위한 모던 방법.

### BFC가 보장하는 3가지

```
1. 안에서 시작한 float는 안에서 clear되어야 함
   → 부모가 *자식 float를 포함*해 높이가 펴짐 (clearfix 효과)

2. 부모-첫자식 / 부모-마지막자식 margin이 collapse되지 않음
   → 의도치 않은 부모-자식 margin 합치기 차단

3. 외부 float가 안으로 침범할 수 없음
   → 새 BFC 옆에 float가 있으면 BFC는 *float를 피해* 좁아짐 → 사이드바 패턴
```

---

## 🔬 내부 동작 원리

### float 포함

```
일반 (BFC 공유):
  ┌ container ─────────┐
  │ ┌─img(float)─┐     │
  │ │            │     │
  │ │            │     │
  │ │ container 끝     │ ← 자식만 측정, float 빠짐
  │ └────────────┘     │ ← 이미지가 튀어나옴
  └─────────────────────┘

새 BFC (container가 BFC 트리거를 가짐):
  ┌ container ─────────┐
  │ ┌─img(float)─┐     │
  │ │            │     │
  │ │            │     │
  │ └────────────┘     │ ← BFC는 자기 float를 포함
  │ container 끝       │ ← 높이가 float 포함해서 펴짐
  └─────────────────────┘
```

### margin collapse 차단

```
일반:
  ┌ parent ────────┐
  │  ↕ margin-top  │  ← parent.margin-top과 child.margin-top이 collapse
  ┌ child ───────┐ │
  │              │ │
  │  collapse 발생: parent가 child의 margin-top을 "흡수"
  
새 BFC:
  ┌ parent (BFC) ──┐
  │  ↕ margin-top  │
  │ ┌ child ─────┐ │  ← BFC 경계가 collapse 차단
  │ │ ↕ child.margin-top 별도 유지
  │ │            │ │
```

### 외부 float 회피 (사이드바 패턴)

```
┌─ float left (200px)
│             ┌── 새 BFC 영역 (가로 폭 = container - float - 간격)
│             │     본문이 float을 피해 옆에 정렬
│             │
└─────────────┴────
```

```css
.sidebar { float: left; width: 200px; }
.content { overflow: hidden; /* 새 BFC → 사이드바 옆에 정렬 */ }
```

---

## 💻 실험으로 확인하기

### 실험 1: float 포함

```html
<style>
  .container { border: 2px solid black; }
  .img { float: left; width: 80px; height: 80px; background: red; margin: 10px; }
  
  .fix { display: flow-root; }   /* 모던 방식 */
</style>

<!-- 부모가 BFC 아님 → 자식 float가 부모를 뚫고 나옴 -->
<div class="container">
  <div class="img"></div>
</div>

<br>

<!-- 부모가 새 BFC → float 포함 -->
<div class="container fix">
  <div class="img"></div>
</div>
```

### 실험 2: 부모-자식 margin collapse 차단

```html
<style>
  body { margin: 0; background: lightgrey; }
  .parent { background: white; }
  .child { margin-top: 30px; }
  
  .fix { display: flow-root; }
</style>

<div class="parent">
  <p class="child">collapse 발생: parent도 같이 30px 내려감</p>
</div>

<div class="parent fix">
  <p class="child">collapse 차단: parent 위에 margin이 흡수 안 됨</p>
</div>
```

`parent`의 *배경 시작점*을 보면 차이가 보입니다.

### 실험 3: 외부 float 회피로 사이드바

```html
<style>
  .layout { border: 1px solid; padding: 8px; }
  .side { float: left; width: 200px; background: pink; padding: 8px; }
  .main { display: flow-root; background: lightblue; padding: 8px; }
</style>

<div class="layout">
  <aside class="side">Sidebar</aside>
  <main class="main">본문은 새 BFC라 사이드바를 피해 우측에 안전하게 배치된다.</main>
</div>
```

> 현대에는 같은 효과를 Flex/Grid로 더 간단히 합니다. 다만 *왜 옛날 코드에 `overflow: hidden`이 많은가*를 이해하면 레거시 디버깅이 쉬워집니다.

---

## ⚡ 성능 임팩트

- BFC 자체의 *직접 비용*은 없습니다. 자식들의 격리만 보장.
- **간접 이득**: BFC 안의 변경이 *밖으로 안 새어나가서* 무효화 범위가 작아질 수 있음.
- `contain: layout / paint`은 BFC + 더 강한 격리(브라우저에게 "여기서 끊어도 된다"고 명시) — Ch6-05에서 상세.

---

## 🤔 트레이드오프

| BFC 트리거 | 부작용 |
|-----------|--------|
| `overflow: hidden` | 자식 그림자·툴팁 잘림 |
| `overflow: auto` | 의도치 않은 스크롤바 등장 |
| `display: flow-root` | 부작용 없음 — *권장* |
| `display: inline-block` | 인라인 흐름 영향, baseline 정렬 변화 |
| `position: absolute` | out of flow가 됨 |

**현대 권장**: clearfix 필요할 땐 `display: flow-root`. 격리가 더 강하게 필요하면 `contain: layout`.

---

## 📌 핵심 정리

```
BFC = 격리된 block layout 영역

생성 트리거(대표):
  overflow != visible, display: flow-root,
  display: inline-block | flex | grid,
  position: absolute|fixed, float, contain: layout

보장:
  ✓ 자기 안의 float를 자기가 포함 (자동 clearfix)
  ✓ 부모-첫/마지막자식 margin collapse 차단
  ✓ 외부 float를 피해 좁아짐 (사이드바 패턴)

모던 방법: display: flow-root
```

---

## 🤔 생각해볼 문제

**Q1.** Flex 컨테이너 자식들 사이에 margin collapse가 일어나지 않는 이유는?

> **해설**: Flex 컨테이너는 *Flex FC*를 만들고, 자식들은 BFC의 일반 박스가 아니라 *Flex item*입니다. Margin collapse는 *Block FC 안의 인접 박스* 규칙이라 적용 대상이 아닙니다.

**Q2.** 사이드바 패턴을 모던 CSS로 다시 짠다면?

> **해설**: Flex로는 `display: flex` 한 줄로 끝. Grid라면 `grid-template-columns: 200px 1fr`. 둘 다 BFC 트릭이 필요 없고 *gap*도 자연스럽게 활용 가능. 옛 패턴은 단지 *모던이 없을 때의 해결책*이었음.

**Q3.** `display: flow-root`를 본문 컨테이너에 두는 게 좋을까?

> **해설**: 본문이 외부 영향(부모-자식 margin collapse, 의도치 않은 float 침범)에서 격리되어 *예측 가능성*이 높아집니다. 디자인 시스템 컴포넌트의 *루트 박스*에 `display: flow-root`를 두는 패턴이 종종 권장됩니다.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-02_서식_컨텍스트_개념-lightgrey?style=flat-square)](./02-formatting-context-overview.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-04_Margin_Collapsing-brightgreen?style=flat-square)](./04-margin-collapsing.md)

</div>
