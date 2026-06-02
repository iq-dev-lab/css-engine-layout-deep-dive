# 캐스케이드 알고리즘 — origin·layer·specificity·source order의 5단계 정렬

---

## 🎯 핵심 질문

- 같은 요소에 100개 규칙이 매칭될 때 "어떤 규칙이 이기는가"는 어떻게 결정되는가?
- origin / importance / layer / specificity / source order는 어떤 *순서*로 비교되는가?
- UA / User / Author 스타일 시트는 어떤 우선순위를 가지는가?
- `!important`는 왜 "상위 비교축을 뒤집는다"고 표현되는가?
- 인라인 `style="..."`은 캐스케이드 어느 단계에서 적용되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 같은 요소에 여러 규칙이 매칭된다

```css
* { color: black; }            /* 후보 1 */
p { color: gray; }             /* 후보 2 */
.text { color: blue; }         /* 후보 3 */
#main .text { color: red; }    /* 후보 4 */
```

```html
<p id="main" class="text">Hello</p>
```

이 `<p>` 요소는 후보 4개 전부에 매칭됩니다. *결정자(decider)* 가 필요합니다.

### 해결: 단계별 정렬

CSS는 후보들을 **5단계 키**로 비교합니다. 앞 단계에서 결판나면 뒤 단계는 보지 않습니다.

```
캐스케이드 비교 순서 (위가 더 강함)

1. Origin & Importance  (8단계 sub-priority)
2. Cascade Layer 순서
3. Specificity
4. Source Order (나중에 선언된 규칙이 이김)
```

---

## 😱 흔한 오해

### 오해 1: "특이성만 보면 된다"

```css
#main { color: red; }      /* (1,0,0) */
.text { color: blue !important; }  /* (0,1,0) but !important */
```

`#main`이 특이성이 높지만, **`!important`는 특이성 *위*의 축**입니다. 결과: `blue` 적용.

### 오해 2: "나중에 쓴 규칙이 항상 이긴다"

```css
.btn { color: red; }
#wrap .btn { color: blue; }  /* 더 뒤에 있음 */
```

`#wrap .btn`이 이기는 건 *뒤에 있어서가 아니라* 특이성이 더 높아서입니다. 같은 특이성일 때만 source order가 결정합니다.

### 오해 3: "`!important`는 모든 걸 이긴다"

같은 origin/layer 안에서만 강합니다. **User Agent의 `!important` < User의 `!important` < Author의 `!important`** 같은 layered ordering이 있고, 심지어 일부 규칙(Animations)은 별도 축입니다.

---

## ✨ 올바른 이해

### 8단계 origin & importance 우선순위

명세가 정의한 순서(위가 더 강함):

```
1. Transition declarations          (전환 중인 속성)
2. !important user-agent
3. !important user
4. !important author
5. Animation declarations           (@keyframes 중인 속성)
6. Normal author
7. Normal user
8. Normal user-agent
```

해석:
- `!important`가 *어디에 붙느냐* 에 따라 순위가 완전히 뒤집힙니다(2~4단).
- 평소엔 author가 user-agent를 이기지만(6 > 8), `!important`가 붙으면 user-agent가 author를 이깁니다(2 > 4).
- 진행 중인 transition은 *모든 것*을 이깁니다(1). 그래서 transition 도중 hover를 떼도 부드럽게 돌아갑니다.

---

## 🔬 내부 동작 원리

### 5단계 비교 알고리즘(의사 코드)

```
function cascade(candidates):
  return candidates.sort_by(rule => [
    origin_importance_rank(rule),    // 1~8
    layer_order(rule),                // @layer 선언 순서
    specificity(rule),                // (a,b,c)
    source_order(rule)                // 파일 내 순서
  ]).first()
```

각 키는 위에서부터 차례로 비교하고, *동률일 때만* 다음 키로 넘어갑니다.

### 단계별 상세

**1) Origin & Importance**

```css
/* UA 기본값 — 가장 약함 */
p { margin: 1em 0; }   /* user-agent normal */

/* 사용자 스타일시트(브라우저 설정 등) */
p { color: black; }    /* user normal */

/* 작성자(우리가 쓰는 CSS) */
p { color: blue; }     /* author normal — 일반적으로 우리는 여기에 씀 */

p { color: red !important; }  /* author !important — 더 강함 */
```

**2) Cascade Layer 순서**

```css
@layer reset, base, components, utilities;

@layer base {
  .btn { color: blue; }
}
@layer utilities {
  .btn { color: red; }     /* 같은 author origin, 같은 특이성 */
}
/* utilities가 base보다 *뒤에* 선언되었으므로 utilities가 이김 → red */
```

(Ch1-05에서 깊이 다룸)

**3) Specificity**

```
(a, b, c) 3부 카운트
  a = ID 셀렉터 수
  b = 클래스 / 속성 / 가상 클래스 수
  c = 타입(요소) / 가상 요소 수

#main .item:hover   → (1, 2, 0)
.list .item.active  → (0, 3, 0)
ul > li > a         → (0, 0, 3)
```

자세한 계산은 Ch1-03.

**4) Source Order**

같은 특이성·같은 origin·같은 layer라면 *뒤에 선언된 규칙*이 이깁니다.

```css
.btn { color: red; }
.btn { color: blue; }  /* 이김 → blue */
```

`<link>` 순서, `<style>` 순서, 한 파일 안 줄 번호 순서 모두 합쳐 한 줄로 평탄화한 다음 비교합니다.

---

## 💻 실험으로 확인하기

### 실험 1: 모든 4단계 동시에 확인

```html
<style>
  /* author normal */
  p { color: blue; }                            /* (0,0,1) */
  .text { color: green; }                       /* (0,1,0) */
  #m .text { color: orange; }                   /* (1,1,0) */
  
  /* author !important */
  p { color: red !important; }                  /* (0,0,1) !imp */
</style>

<p id="m" class="text" style="color: pink">Hi</p>
```

**예상 결과 분석:**

| 후보 | origin/imp | layer | specificity | source order | 적용? |
|------|-----------|-------|-------------|--------------|------|
| `style="color:pink"` | author normal (inline) | - | (1,0,0,0) | 마지막 | 후보 |
| `#m .text` | author normal | - | (1,1,0) | 3 | 후보 |
| `.text` | author normal | - | (0,1,0) | 2 | 후보 |
| `p { red !important }` | **author !important** | - | (0,0,1) | 4 | **이김** |

→ **red**.

`!important`를 빼면? → 인라인 style이 특이성 (1,0,0,0)이라 이김 → **pink**.

### 실험 2: DevTools에서 캐스케이드 직접 보기

Elements > Styles 패널을 열면:
- 위에서부터 *이긴 규칙*이 먼저 표시됩니다.
- 진 규칙은 취소선으로 그어져 있고, 그 사유가 보입니다.
- 호버하면 어느 stylesheet의 어느 줄에서 왔는지 알 수 있습니다.

### 실험 3: Animation의 강력함

```html
<style>
@keyframes flash {
  to { color: orange; }
}
.flash {
  animation: flash 2s forwards;
  color: black !important;  /* 안 이김! */
}
</style>
<p class="flash">animating...</p>
```

`color: black !important`인데도 애니메이션 진행 중에는 색이 변합니다. *Animation declarations*가 *author !important*보다 위 단계라서가 아니라, 사실 *!important author* 위, *!important user-agent* 아래 미묘한 위치에 있습니다. 명세를 정확히 보고 외울 필요는 없고, "**진행 중인 애니메이션/전환은 강하다**"만 기억하세요.

---

## ⚡ 성능 임팩트

캐스케이드 자체는 빠릅니다. 하지만 *무효화 비용*이 큽니다.

| 행위 | 비용 |
|------|------|
| `class` 추가/제거 | 해당 요소의 캐스케이드 다시 풀이 |
| 부모 클래스 변경 | 자손 중 영향받는 모든 요소 재계산 |
| 새 stylesheet 삽입 | 모든 요소의 매칭 인덱스 재구축 가능 |
| 깊은 결합자 `.a .b .c .d` | 매칭 후보 평가 시 트리 위로 거슬러 올라가는 비용 |

→ Ch7-02에서 깊이 다룸.

---

## 🤔 트레이드오프

**`!important` 사용 전략**

| 상황 | 권장 |
|------|------|
| 디자인 시스템 토큰 보호 | `@layer`로 격리 → `!important` 회피 |
| third-party CSS 덮어쓰기 | `!important` 허용(불가피) |
| 유틸리티 클래스(Tailwind 등) | 별도 layer + 마지막 선언으로 자연 승리 유도 |
| 일반 컴포넌트 스타일 | **사용 금지**(특이성으로 해결) |

```
"!important를 쓰면 안 된다"가 아니라
"!important로 해결하기 전에 layer / specificity / source order로 풀 수 있는지 보라"가 맞음
```

---

## 📌 핵심 정리

```
캐스케이드 4축(위가 강함)

1. Origin & Importance(8단계)
     !important user-agent > user > author > Animation
       > Normal author > Normal user > Normal user-agent
     + Transitions가 모든 것 위
2. Cascade Layer  — 뒤에 선언된 layer가 이김
3. Specificity    — (id, class, type) 큰 쪽
4. Source Order   — 같으면 뒤에 쓴 규칙
```

---

## 🤔 생각해볼 문제

**Q1.** `*` 셀렉터로 `color: black !important` 했는데, 본문 글자가 여전히 빨간색입니다. 가능한 원인은?

> **해설**: (a) Transition 또는 Animation이 진행 중이거나, (b) 사용자 스타일시트(브라우저 접근성 설정)에 `!important` color가 걸려있거나, (c) `prefers-color-scheme` 같은 미디어쿼리 안에서 더 뒤에 같은 우선순위로 덮어쓰고 있을 수 있습니다.

**Q2.** `@layer a, b;` 다음에 `@layer a { p { color: red } }`, `@layer b { p { color: blue } }`을 썼고 마지막에 *레이어 없이* `p { color: green }`을 썼습니다. 결과는?

> **해설**: **green**. 레이어 없는 일반 author 스타일은 *모든 레이어보다 강합니다*. 레이어를 쓰는 이유 중 하나가 "약하게 둘 수 있어서"입니다.

**Q3.** 같은 특이성·같은 origin인 두 규칙이 *다른 파일*에 있습니다. 어느 것이 이기나요?

> **해설**: `<link>` / `<style>`의 등장 순서대로 단일 source order로 평탄화됩니다. HTML에서 *뒤에 등장한* 파일의 규칙이 이깁니다.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-01_CSS_파싱과_CSSOM-lightgrey?style=flat-square)](./01-css-parsing-cssom.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-03_특이성_계산법-brightgreen?style=flat-square)](./03-specificity-calculation.md)

</div>
