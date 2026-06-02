# absolute의 기준 — 가장 가까운 positioned 조상 탐색 알고리즘

---

## 🎯 핵심 질문

- `position: absolute` 자식은 *어떤 알고리즘*으로 컨테이닝 블록 조상을 찾는가?
- "positioned"의 정확한 의미는? (어떤 값들이 positioned로 간주되나)
- 못 찾으면 *initial containing block*은 무엇이고 viewport와 어떻게 다른가?
- `transform`이 *positioned가 아닌데도* CB 자격을 가지는 이유는?
- absolute 자식이 *padding box* 기준인 이유와, border box 기준이 아닌 이유?

---

## 🔍 왜 이게 존재하는가

`position: absolute`는 *어디에 붙여야 의미가 있는지* 좌표 기준이 필요. 명세는 "가장 가까운 *positioned 조상*"이라는 규칙으로 *컴포넌트 격리*를 가능하게 합니다.

---

## 😱 흔한 오해

### 오해 1: "absolute의 기준은 부모"

부모가 *positioned*(static이 아님)일 때만. static 부모는 *건너뜀* — 더 위로 거슬러 올라감.

### 오해 2: "transform은 positioned가 아니라 CB 영향 안 줌"

영향 줍니다. `transform`, `perspective`, `filter`, `will-change` 등은 *fixed의 CB*를 자기 자신으로 가로채는 효과가 있어 *absolute에도 영향*을 줍니다(상위 fixed의 영향에서).

### 오해 3: "초기 컨테이닝 블록 = `<html>`"

비슷하지만 다릅니다. *Initial Containing Block (ICB)*은 *viewport 사이즈의 가상 영역*. `<html>`이 사이즈를 가지면 그것과 일치하지만, 일반적으로 viewport 의존.

---

## ✨ 올바른 이해

### "positioned"의 정의

```
position: static (기본) → not positioned
position: relative   → positioned ✓
position: absolute   → positioned ✓
position: fixed      → positioned ✓
position: sticky     → positioned ✓ (단 CB 자격은 평소 부모)
```

### 조상 탐색 알고리즘 (단순화)

```
for ancestor in element.ancestors():
  if ancestor.is_positioned():
    return ancestor's padding box   ← 여기를 CB로
  if ancestor의 어떤 속성으로 인해 contain block (transform 등):
    return ancestor's padding box
return initial containing block (viewport 크기)
```

### CB가 padding box인 이유

```
absolute는 *컨테이닝 블록 안*에 위치
컨테이닝 블록은 padding box까지 (border box는 border edge로 잘림)
→ inset: 0이면 부모 padding 영역 채움
  (만약 border box였다면 border 영역도 채움, 일반적이지 않음)
```

### transform 등 *positioned가 아닌데 CB 자격*

```
명세상 transform/filter/will-change/contain은
  자식 fixed의 CB가 됨
  자식 absolute는 *positioned 조상*을 먼저 찾아가지만,
  fixed가 transform 조상에 갇히는 효과가 absolute에 영향 → 사실상 같이 갇힘

→ "fixed/absolute 자식의 CB가 갑자기 변한다"의 정체
```

---

## 🔬 내부 동작 원리

### 코드 가까운 예시

```html
<body>                                          <!-- not positioned -->
  <main>                                        <!-- not positioned -->
    <section style="position: relative">        <!-- positioned ✓ -->
      <div>
        <span style="position: absolute; top: 0; right: 0"></span>
      </div>
    </section>
  </main>
</body>
```

탐색:
1. `<div>` 검사 → static, 건너뜀
2. `<section>` 검사 → relative, *찾음*
3. CB = section의 padding box

→ span은 section 우측 상단에.

### transform 트랩

```html
<body>
  <main style="transform: translateX(0)">       <!-- positioned 아닌데 CB 자격 -->
    <section style="position: relative">        <!-- positioned ✓ -->
      <span style="position: fixed; top: 0; right: 0"></span>
    </section>
  </main>
</body>
```

탐색 (fixed의 경우):
1. `<section>` → positioned이지만 fixed는 *viewport CB 또는 transform 조상*만 사용
2. `<main>` → transform 있음 → *찾음*
3. CB = main의 padding box

→ fixed가 viewport 대신 main에 붙음. 이게 모달 함정의 원인.

`absolute`의 경우는 `section`에서 멈춥니다 (transform 조상은 fixed에만 영향). 단 `transform` 조상이 *absolute 자식의 CB*에는 영향을 주지 않지만, 시각적으로는 *transform 안에서 absolute가 변환*됨.

---

## 💻 실험으로 확인하기

### 실험 1: 단계별 조상 효과

```html
<style>
  .outer { background: lightgrey; padding: 20px; }
  .inner { background: lightyellow; padding: 20px; }
  .pin { position: absolute; top: 0; right: 0; background: red; color: white; padding: 4px; }
</style>

<!-- 시나리오 A: positioned 조상 없음 → viewport에 -->
<div class="outer">
  <div class="inner">
    <span class="pin">A</span>
  </div>
</div>

<!-- 시나리오 B: inner가 positioned → inner padding box에 -->
<div class="outer">
  <div class="inner" style="position: relative">
    <span class="pin">B</span>
  </div>
</div>

<!-- 시나리오 C: outer가 positioned, inner는 static → outer padding box에 -->
<div class="outer" style="position: relative">
  <div class="inner">
    <span class="pin">C</span>
  </div>
</div>
```

→ A는 viewport 우측 상단, B는 inner 안, C는 outer 안.

### 실험 2: transform 조상 함정

```html
<style>
  .wrap { background: lightgrey; padding: 20px; }
  .trapped { background: pink; padding: 20px; transform: translate(0); }
  .pin { position: fixed; top: 0; right: 0; background: red; color: white; padding: 4px; }
</style>
<div class="wrap">
  <div class="trapped">
    transform 안에 있는 fixed는 viewport가 아닌 *이 박스* 안에 위치한다.
    <span class="pin">FIXED?</span>
  </div>
</div>
```

→ `pin`이 viewport 우측 상단이 아닌 *pink 박스 우측 상단*에 붙음.

### 실험 3: padding 영역까지

```html
<style>
  .box {
    position: relative;
    width: 300px; height: 200px;
    padding: 30px;
    background: lightblue;
    border: 10px solid darkblue;
  }
  .fill { position: absolute; inset: 0; background: pink; opacity: .5; }
</style>
<div class="box">
  <div class="fill"></div>
</div>
```

→ pink는 *padding 영역까지*만 채움. border 안쪽까지.

---

## ⚡ 성능 임팩트

- 조상 탐색은 O(depth)지만 트리가 보통 얕아 사실상 빠름.
- `position: relative`가 명시적 컨테이닝 블록을 만들어 *탐색 차단* → 디자인 시스템 컴포넌트 루트에 자주 추가.
- `transform`, `filter`로 CB를 가로채면 *의도치 않은* CB 변경 가능.

---

## 🤔 트레이드오프

| 패턴 | 적합 |
|------|------|
| 컴포넌트 루트에 `position: relative` | absolute 자식을 컴포넌트 안에 가둠 |
| `<dialog>` element + Top Layer | 모달은 transform 트랩 회피 |
| Portal (React 등) | DOM 트리와 시각 트리 분리 |

---

## 📌 핵심 정리

```
absolute의 CB 찾기
  for ancestor:
    if ancestor.position != static: return its padding box
  return viewport(initial CB)

fixed는
  보통 viewport CB
  단 transform/perspective/filter/will-change/contain 조상 있으면 그 조상이 CB

CB는 padding box까지
  inset: 0 → 부모 padding 영역 채움
```

---

## 🤔 생각해볼 문제

**Q1.** 디자인 시스템 카드 컴포넌트의 루트에 `position: relative`를 *기본*으로 두는 패턴이 있습니다. 이유는?

> **해설**: 카드 내부의 absolute 자식(배지, 닫기 버튼)이 *카드 안*에 머무르게 보장. 카드를 어디에 두든 외부 환경에 영향받지 않음. 디자인 시스템의 *격리* 원칙.

**Q2.** 모달이 갑자기 viewport가 아닌 다른 곳에 붙는다는 버그 리포트. 디버깅 순서는?

> **해설**: 조상 트리를 거슬러 올라가며 `transform`, `filter`, `will-change`, `perspective`, `contain` 가진 요소를 찾기. DevTools에서 모달 요소 선택 → Computed > "Containing block" 표시 활용. 해결: 함정 속성 제거, 또는 `<dialog>` + Top Layer로 이전.

**Q3.** absolute로 *부모의 border까지* 채우려면?

> **해설**: 기본은 padding box. border까지 가려면 부모에 `position: relative` + `box-sizing: content-box`로 padding을 늘리거나, 자식에 *음수 inset*(`inset: -10px` 등 border 두께만큼).

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-01_포지셔닝-lightgrey?style=flat-square)](./01-positioning-containing-block.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-03_sticky-brightgreen?style=flat-square)](./03-sticky-positioning.md)

</div>
