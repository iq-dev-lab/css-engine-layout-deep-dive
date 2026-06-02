# Cascade Layers (`@layer`) — 특이성과 직교하는 우선순위 축

---

## 🎯 핵심 질문

- `@layer`는 캐스케이드 어느 단계에서 작동하는가?
- 같은 origin 안에서 layer 순서가 특이성보다 *앞선* 비교축인 이유는?
- *unlayered* 스타일은 layered 스타일보다 강한가 약한가?
- third-party CSS(예: Bootstrap)를 안전하게 격리하는 방법은?
- `@layer` 안에서 `!important`는 어떻게 동작하는가? (반전됨)

---

## 🔍 왜 이게 존재하는가

### 문제: 특이성 경쟁이 코드를 망친다

```css
/* 디자인 시스템 (vendor) */
.btn { padding: 8px 16px; background: blue; }

/* 우리 앱 */
.page-hero .btn { background: red; }  /* (0,2,0) — 덮어쓰기용 깊이 */

/* third-party (Bootstrap) */
.btn { background: var(--bs-btn-bg); }  /* (0,1,0) — 우리보다 약하지만 *뒤에* 있음 */
```

특이성과 source order만으로는 *예측 가능한* 우선순위가 안 됩니다. `<link>` 순서를 잘못 바꾸면 모든 게 깨집니다.

### 해결: 우선순위를 *명시적인 이름*으로 관리

`@layer`는 *특이성 위의* 비교축입니다. 한 번 정해두면 특이성에 휘둘리지 않습니다.

```css
@layer reset, base, components, utilities;

@layer reset { /* ... */ }
@layer base { .btn { background: blue; } }
@layer components { .page-hero .btn { background: red; } }
@layer utilities { /* ... */ }
```

→ `utilities`가 가장 강함, 그 안에서 마지막 선언이 이김.

---

## 😱 흔한 오해

### 오해 1: "`@layer`는 특이성을 무시한다"

같은 layer 안에서는 여전히 특이성이 결정합니다. layer 간에서만 layer 순서가 이깁니다.

### 오해 2: "unlayered가 약하다"

**반대입니다.** 레이어에 속하지 않은 author 스타일은 *모든 layered 스타일보다 강합니다*. 그래서 `:root` 변수나 글로벌 reset은 unlayered로 두는 패턴이 권장됩니다.

```
강함 ─────────────────────────────────────────────► 약함
unlayered author > 마지막 선언 layer > … > 첫 선언 layer
```

### 오해 3: "`!important`도 같은 순서"

**!important는 순서가 반전됩니다.**

```css
@layer first, second;
@layer first  { p { color: red !important; } }
@layer second { p { color: blue !important; } }
```

normal이면 second가 이기지만, **!important에서는 first가 이깁니다**. 이유: 더 약한 layer일수록 *기반(foundation)* 이므로 그 단언이 보존되어야 한다는 명세상 의도.

이 반전을 알면 디자인 토큰을 `first` layer에 두고 `!important` 보호하는 패턴이 자연스럽습니다.

---

## ✨ 올바른 이해

### 선언 방법 3가지

```css
/* 1) 순서만 미리 선언 */
@layer reset, base, components, utilities;

/* 2) 블록으로 추가 */
@layer base {
  .btn { ... }
}

/* 3) @import와 함께 */
@import url('bootstrap.css') layer(vendor);
```

순서만 먼저 선언해두면, 나중에 어떤 순서로 채워도 우선순위가 보장됩니다.

### 익명 layer

```css
@layer { /* 이름 없음 */
  .x { ... }
}
```

익명 layer는 매번 새로 생성됩니다. 디자인 시스템이 *외부에서 이름으로 덮을 수 없도록* 의도적으로 봉인할 때 씀.

### 중첩 layer

```css
@layer framework {
  @layer base, components;
  
  @layer base { ... }
  @layer components { ... }
}
```

`framework.base`, `framework.components`로 참조됩니다.

---

## 🔬 내부 동작 원리

### 캐스케이드 알고리즘에서의 위치

(Ch1-02 복습)
```
1. Origin & Importance
2. Cascade Layer Order  ★ 여기
3. Specificity
4. Source Order
```

같은 origin & importance 내에서, layer 순서가 specificity *위* 단계입니다. 그래서 *낮은 특이성이라도 더 뒤 layer면 이깁니다*.

### unlayered 위치

명세상 unlayered author normal은 모든 layered author normal보다 *뒤*에 있는 가상의 layer로 취급됩니다. 그래서 강합니다.

### !important 반전

`!important`는 origin/importance 단계에서 처리되는데, 그 안에서 layer 순서가 반전됩니다.

```
normal:     A < B < C < D     (D 강함)
important:  A > B > C > D     (A 강함)
unlayered:
  normal:    unlayered가 모든 것 위
  important: unlayered가 모든 것 아래
```

---

## 💻 실험으로 확인하기

### 실험 1: 기본 layer 순서

```html
<style>
  @layer base, utilities;
  
  @layer utilities { p { color: red; } }    /* (0,0,1) */
  @layer base { #x p { color: blue; } }     /* (1,0,1) */
</style>
<div id="x"><p>Hi</p></div>
```

**결과**: red. 특이성이 base가 더 높지만 *utilities*가 더 뒤 layer라서 이깁니다.

### 실험 2: unlayered가 가장 강함

```html
<style>
  @layer all { #x p { color: blue !important; } }  /* layered !important */
  p { color: red; }                                  /* unlayered normal */
</style>
<div id="x"><p>Hi</p></div>
```

**결과**: red. unlayered normal이 layered !important보다 강합니다(같은 author origin 내 비교).

> 더 정확히는: 같은 origin의 *!important*들 중에서 unlayered author는 *가장 약*해지지만, normal끼리는 unlayered가 가장 강함. 헷갈리면 "**!important는 모든 게 반전된다**"로 기억.

### 실험 3: @import로 third-party 격리

```html
<style>
  @layer reset, vendor, app;
  
  @import url('https://cdn.jsdelivr.net/npm/bootstrap@5/dist/css/bootstrap.min.css') layer(vendor);
  
  @layer reset { *, *::before, *::after { box-sizing: border-box; } }
  @layer app { .btn { background: rebeccapurple !important; } }
</style>
```

Bootstrap의 모든 `.btn` 규칙이 `vendor` layer 안에 들어가고, 우리 `app` layer가 그 위에 있어 *특이성에 관계없이* 우리가 이깁니다.

---

## ⚡ 성능 임팩트

- layer 자체는 **런타임 비용이 없습니다** — 정렬 단계에서 쓰는 메타데이터에 불과.
- 다만 *layer가 많으면 캐스케이드 비교가 약간 늘어남*. 실측 차이는 측정 가능한 사이트 수준에서 무시할 수준.
- third-party CSS를 layer에 넣으면 **무효화 범위가 같음**(layer는 매칭 인덱스를 바꾸지 않음). 그래서 성능 패널티 거의 없음.

---

## 🤔 트레이드오프

| 전략 | 장점 | 단점 |
|------|------|------|
| layer 없음(레거시) | 단순 | source order·특이성 경쟁 |
| `reset → base → components → utilities` | 명확한 계층, Tailwind 류와 잘 맞음 | 학습 곡선 |
| `@import url() layer(vendor)` | third-party 안전 격리 | `@import`는 직렬 다운로드 |
| 익명 layer로 봉인 | 외부 덮어쓰기 차단 | 디버깅 어려움 |

**브라우저 지원**: 2022년 이후 모든 evergreen 브라우저. IE 지원이 필요하면 layer 없는 폴백을 함께 두어야 함.

---

## 📌 핵심 정리

```
@layer
  - 특이성과 직교한 우선순위 축
  - 같은 origin 안에서 layer 순서 > 특이성 > source order
  
강함 순서
  unlayered author > 마지막 layer > 첫 layer        (normal일 때)
  마지막 layer < 첫 layer < unlayered author        (!important일 때 — 반전!)

권장 패턴
  @layer reset, base, components, utilities;
  third-party는 @import url() layer(vendor);
```

---

## 🤔 생각해볼 문제

**Q1.** Bootstrap의 `.btn`을 `app` layer의 `.btn`으로 덮으려는데, 색이 안 변합니다. 가능한 원인은?

> **해설**: (a) `@layer` 순서를 `app, vendor` 순으로 잘못 선언했을 가능성. (b) Bootstrap을 `<link>`로 로드하면서 `layer(vendor)`를 안 붙였을 가능성. layer 등록 없이 import하면 unlayered가 되어 *가장 강해집니다*. → `@layer vendor, app;` + `@import ... layer(vendor)` 형태로 명시.

**Q2.** 디자인 토큰(`:root { --color-brand: red; }`)을 unlayered와 `tokens` 레이어 중 어디에 둘까요?

> **해설**: 일반적으로 **unlayered**가 안전합니다. 토큰은 *모든 컴포넌트의 의존성*이라 layer 안에 두면 의도치 않은 덮어쓰기에 노출될 수 있습니다. 단, 다중 테마가 있고 *덮어쓸 수 있어야 하는* 토큰이라면 가장 약한 layer에.

**Q3.** Tailwind v4는 `@layer base, components, utilities`를 사용합니다. 사용자가 `.text-red-500`을 다른 클래스로 덮어쓰려면?

> **해설**: 사용자 스타일을 unlayered로 두거나, `utilities` *다음의* 새 layer (`@layer overrides`)에 두면 됩니다. 같은 utilities layer 안이면 source order에 의존하게 되어 결과가 빌드 순서에 좌우됩니다.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-04_상속과_계산값-lightgrey?style=flat-square)](./04-inheritance-computed-value.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-Ch2_박스_모델-brightgreen?style=flat-square)](../box-model-formatting-contexts/01-box-model-basics.md)

</div>
