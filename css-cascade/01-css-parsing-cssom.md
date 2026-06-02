# CSS 파싱과 CSSOM — 텍스트가 규칙 트리가 되어 Render Tree를 만나는 지점

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 브라우저는 `style.css` 텍스트를 어떻게 *규칙 객체*로 변환하는가?
- CSSOM은 DOM과 어떻게 합쳐져 Render Tree가 되는가?
- `display: none` 요소는 CSSOM에는 들어가지만 Render Tree에는 빠지는 이유는?
- 인라인 스타일·`<style>` 블록·`<link>`는 각각 어떤 경로로 CSSOM에 들어오는가?
- CSS가 "렌더링을 막는 리소스(render-blocking)"라 불리는 이유는 무엇인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 텍스트 그대로는 스타일을 적용할 수 없다

```css
/* style.css — 그냥 텍스트 */
.btn { color: red; font-size: 14px; }
.btn:hover { color: white; }
```

브라우저가 이 텍스트를 보고 "DOM의 `.btn` 요소에 색을 적용한다"고 바로 할 수는 없습니다. 텍스트는 *비교*도 *조회*도 못 합니다. 그래서 다음과 같은 변환이 필요합니다.

```
바이트(0x2E 0x62 0x74 0x6E …)
  → 문자(.btn)
  → 토큰(IDENT(btn), DELIM(.), LCURLY({), …)
  → 규칙 객체(CSSStyleRule { selectorText, style, … })
  → CSSOM (CSSStyleSheet.cssRules 트리)
```

```
필요한 것
  - 선택자로 빠르게 매칭 가능한 구조
  - 우선순위(캐스케이드)를 적용할 수 있는 정렬 가능 객체
  - 자바스크립트에서 읽고 쓸 수 있는 API(element.style, getComputedStyle)
```

### 해결: CSSOM (CSS Object Model)

CSS 텍스트를 **트리 구조의 규칙 객체**로 변환합니다. 이게 CSSOM입니다.

```
CSSStyleSheet
 ├─ CSSStyleRule (.btn { color: red; })
 │    ├─ selectorText: ".btn"
 │    └─ style: CSSStyleDeclaration { color: "red", ... }
 ├─ CSSStyleRule (.btn:hover { ... })
 ├─ CSSMediaRule (@media (min-width: 768px) { ... })
 │    └─ cssRules: [ CSSStyleRule, ... ]
 └─ CSSKeyframesRule (@keyframes ...)
```

---

## 😱 흔한 오해

### 오해 1: "CSS는 그냥 한 줄씩 읽어서 적용한다"

```
잘못된 멘탈 모델
  for line in css:
      if matches(line.selector, element):
          apply(line.style, element)
```

이렇게 동작하면 똑같은 요소에 100개 규칙이 매칭될 때 100번 적용/덮어쓰기를 반복해야 합니다. 실제로는 **캐스케이드 알고리즘**(다음 문서)이 한 번에 "이 규칙이 이긴다"고 결정합니다.

### 오해 2: "CSS는 DOM이 준비된 다음에 처리된다"

브라우저는 HTML 파서가 DOM을 만드는 동안 *동시에* CSS를 파싱합니다. `<link>`를 만나면 즉시 다운로드를 시작하고, 다른 스크립트가 없으면 HTML 파싱은 계속 진행됩니다.

### 오해 3: "CSSOM과 Render Tree는 같은 것"

다릅니다.

| 구분 | CSSOM | Render Tree |
|------|-------|-------------|
| 내용 | 모든 CSS 규칙 | 실제로 화면에 그려질 요소 + 계산된 스타일 |
| `display: none` 요소 | 포함 (스타일은 살아있음) | **제외** (트리에 없음) |
| `visibility: hidden` 요소 | 포함 | **포함** (공간은 차지) |
| `<head>` 요소 | 해당 없음 | 제외 |

---

## ✨ 올바른 이해

### 파이프라인 전체 그림

```
HTML 바이트 → DOM
                ↘
                 Render Tree → Layout → Paint → Composite
                ↗
CSS 바이트 → CSSOM
```

CSS는 **render-blocking**입니다. CSSOM이 완성되기 전에는 Render Tree를 만들 수 없고, 그래야 첫 픽셀이 그려질 수 있습니다.

### 인라인 / `<style>` / `<link>`의 차이

```html
<!-- 1. <link> — 외부 리소스 다운로드 후 파싱. 가장 느릴 수 있지만 캐시 가능 -->
<link rel="stylesheet" href="/style.css">

<!-- 2. <style> — HTML 파싱 도중 즉시 인라인 파싱 -->
<style>.btn { color: red; }</style>

<!-- 3. 인라인 style 속성 — DOM 노드의 .style 프로퍼티로 직접 들어감 -->
<button style="color: red;">Click</button>
```

세 경로 모두 결국 **같은 캐스케이드 입력**으로 합쳐집니다. 다만 인라인 `style="..."`은 캐스케이드에서 특별한 위치(특이성 1,0,0,0과 다른 *축*)에 놓입니다.

---

## 🔬 내부 동작 원리

### 단계 1: 토크나이저 (Tokenizer)

CSS Syntax Module Level 3 명세가 정의한 토큰으로 분해합니다.

```
입력: .btn { color: red; }

출력 토큰 스트림:
  DELIM('.')
  IDENT('btn')
  WHITESPACE
  LCURLY('{')
  WHITESPACE
  IDENT('color')
  COLON(':')
  WHITESPACE
  IDENT('red')
  SEMICOLON(';')
  WHITESPACE
  RCURLY('}')
```

### 단계 2: 파서 (Parser)

토큰을 규칙 객체로 묶습니다.

```
규칙 = QualifiedRule {
  prelude: [DELIM('.'), IDENT('btn')]   // 선택자
  block: [
    Declaration {
      name: "color",
      value: [IDENT('red')]
    }
  ]
}
```

### 단계 3: 선택자 매칭 인덱스 구축

브라우저는 매칭 속도를 위해 선택자의 **rightmost simple selector(가장 오른쪽 단순 선택자)**로 인덱스를 만듭니다.

```
규칙: .nav .btn:hover

오른쪽 끝 키 = ".btn:hover"
→ 클래스명 'btn' 버킷에 저장

매칭할 때
  요소가 'btn' 클래스를 가질 때만 이 규칙을 후보로 고려
  → 모든 요소 × 모든 규칙(N×M) 대신 클래스별 후보(작은 집합)만 검사
```

이게 셀렉터를 *오른쪽에서 왼쪽으로* 읽는 이유입니다(Ch7-02에서 깊이 다룸).

### 단계 4: CSSOM 트리 조립

```javascript
// 브라우저 내부 구조의 자바스크립트 표현
document.styleSheets[0]                    // CSSStyleSheet
document.styleSheets[0].cssRules[0]        // CSSStyleRule
document.styleSheets[0].cssRules[0].selectorText  // ".btn"
document.styleSheets[0].cssRules[0].style.color   // "red"
```

### 단계 5: Render Tree 만들기

```
DOM 트리 순회
  각 노드마다
    if (display: none) → skip(자손도 함께 skip)
    else
      해당 노드에 매칭되는 규칙을 캐스케이드 → 계산값 결정
      Render Tree에 노드 추가
```

`<head>`, `<script>`, `display: none` 요소는 Render Tree에서 빠지므로 Layout 비용에 들어가지 않습니다.

---

## 💻 실험으로 확인하기

### 실험 1: CSSOM 직접 들여다보기

DevTools 콘솔에서:

```javascript
// 첫 번째 스타일시트의 모든 규칙 보기
const sheet = document.styleSheets[0];
console.log(sheet.cssRules);

// 특정 규칙의 선택자와 스타일
const rule = sheet.cssRules[0];
console.log(rule.selectorText);              // ".btn"
console.log(rule.style.cssText);             // "color: red;"

// 런타임에 규칙 추가
sheet.insertRule(".btn { background: yellow; }", sheet.cssRules.length);
```

### 실험 2: Render Tree에서 빠지는 요소 확인

```html
<style>
  .gone { display: none; }
  .hidden { visibility: hidden; }
</style>

<div class="gone">A</div>
<div class="hidden">B</div>
<div>C</div>
```

```javascript
// CSSOM/DOM에는 셋 다 존재
document.querySelectorAll('div').length;  // 3

// 하지만 레이아웃 박스는 .gone 빼고 2개
[...document.querySelectorAll('div')]
  .map(el => el.getBoundingClientRect().height);
// → [0, 18, 18]  ← .gone은 박스가 없어서 높이 0
```

DevTools > Elements > Computed 패널에서 `.gone`을 선택하면 *대부분의 layout-related 값이 비어있음*을 볼 수 있습니다.

### 실험 3: render-blocking 확인

Network 패널에서 `style.css` 응답을 인위적으로 늦춥니다. First Contentful Paint가 CSSOM 완성 시점까지 지연되는 걸 직접 볼 수 있습니다.

---

## ⚡ 성능 임팩트

| 변경 | 비용 |
|------|------|
| `<link>` 1개 추가 | 다운로드 + 파싱 + render-blocking |
| `<style>` 인라인 1KB | 파싱만 (다운로드 X) — small CSS는 인라인이 빠름 |
| `element.style.color = 'red'` | DOM 노드의 인라인 스타일 변경 → 매칭 무효화 → 스타일 재계산 |
| `sheet.insertRule(...)` | 스타일시트 전체 재인덱싱 발생 가능 |
| `getComputedStyle()` 호출 | 펜딩된 스타일 계산을 *강제 동기 실행*(reflow 유발 가능) |

`getComputedStyle()`은 비싸다고 알려져 있는데, 이유는 "이 시점의 실제 used value를 답해야 하니까" 보류 중인 모든 계산을 동기적으로 수행해야 하기 때문입니다.

---

## 🤔 트레이드오프

| 선택 | 장점 | 단점 |
|------|------|------|
| 외부 `<link>` 1개 | 캐시 가능, CDN 활용 | render-blocking, RTT 1회 추가 |
| 인라인 `<style>` (Critical CSS) | First Paint 빠름 | 캐시 안 됨, HTML 크기 증가 |
| CSS-in-JS (런타임 주입) | 컴포넌트 격리 | 첫 페인트 지연, `insertRule` 비용 |
| CSS-in-JS (빌드타임 추출) | 런타임 비용 0 | 빌드 복잡도 |

**실무 가이드**: Above-the-fold용 *Critical CSS*는 인라인 `<style>`로, 나머지는 `<link rel="stylesheet">`로. 그리고 the rest는 `<link rel="preload" as="style">` + `onload`로 비동기.

---

## 📌 핵심 정리

```
CSS 텍스트
  → 토크나이저 → 토큰 스트림
  → 파서 → 규칙 객체
  → CSSOM 트리(선택자 인덱스 포함)
  → (DOM과 합쳐져) Render Tree
  → Layout → Paint → Composite

CSSOM ≠ Render Tree
  display: none → CSSOM에는 있지만 Render Tree에서 빠짐
  visibility: hidden → 둘 다 있고 박스도 있음 (보이지만 않음)

CSS는 render-blocking
  CSSOM 완성 전에는 첫 픽셀을 못 그림
  → Critical CSS 인라인, 나머지 비동기 로드
```

---

## 🤔 생각해볼 문제

**Q1.** `<head>`에 `<link rel="stylesheet">` 5개를 둔 페이지가 있습니다. 그중 4개의 응답이 100ms 안에 오고 1개는 3초가 걸린다면, First Contentful Paint는 언제일까요?

> **해설**: 3초 후입니다. CSS는 render-blocking이라 *모든* `<link>` CSSOM이 완성되기 전에는 Render Tree를 만들 수 없습니다. 그래서 critical하지 않은 CSS는 `media="print"` 트릭이나 `preload` + `onload` 패턴으로 비동기로 빼는 것이 좋습니다.

**Q2.** `document.styleSheets[0].cssRules`에 접근했더니 `SecurityError`가 났습니다. 왜일까요?

> **해설**: 그 스타일시트가 *cross-origin*에서 로드되었기 때문입니다(예: CDN). CORS 헤더 없이 로드된 외부 스타일시트는 `cssRules`에 접근할 수 없습니다. `<link crossorigin>` + 서버의 CORS 허용이 필요합니다.

**Q3.** 자바스크립트로 `element.style.transform = 'translateX(100px)'`를 적용했습니다. 이때 CSSOM에는 무슨 일이 일어나나요?

> **해설**: 외부 스타일시트의 CSSOM은 변하지 않습니다. 대신 *해당 요소의 인라인 스타일*이 갱신되고, 그 요소에 대한 캐스케이드 계산만 무효화됩니다. 단, transform은 Layout이 아닌 Paint/Composite 단계에서 처리되므로 reflow를 일으키지 않습니다(Ch5-06에서 깊이 다룸).

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-README-lightgrey?style=flat-square)](../README.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-02_캐스케이드_알고리즘-brightgreen?style=flat-square)](./02-cascade-algorithm.md)

</div>
