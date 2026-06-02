# 셀렉터 성능과 스타일 무효화 — 오른쪽에서 왼쪽 매칭

---

## 🎯 핵심 질문

- 브라우저는 *왜* 셀렉터를 *오른쪽에서 왼쪽*으로 매칭하는가?
- 스타일 무효화(invalidation)는 *어디서 어디까지* 번지는가?
- BEM 같은 평탄한 셀렉터가 *왜* 성능에 유리한가?
- `:hover`, `:focus` 같은 *상태 셀렉터*의 무효화 범위는?
- 옛 셀렉터 성능 가이드 중 *현대에도 유효한 것*과 *낡은 것*은?

---

## 🔍 왜 이게 존재하는가

```
한 요소에 매칭되는 *모든 규칙*을 찾는 알고리즘이 필요

순진한 방식: 모든 규칙 × 모든 요소 → O(R × E)
실제: 인덱스 + 오른쪽-왼쪽 매칭 → 훨씬 효율적
```

---

## 😱 흔한 오해

### 오해 1: "셀렉터 성능이 가장 큰 병목"

대부분 아닙니다. 현대 브라우저의 셀렉터 엔진은 매우 빠릅니다. *무효화 범위*가 더 큰 영향.

### 오해 2: "ID 셀렉터가 항상 가장 빠르다"

옛 가이드. 현재는 클래스 셀렉터도 거의 같은 속도. 다만 *고유성*이 ID가 좋아 *인덱스가 더 효율*.

### 오해 3: "`*`는 절대 쓰지 마라"

`*`는 인덱싱이 어렵긴 하지만, `*, *::before, *::after { box-sizing: border-box }` 같은 *reset*은 현대에는 무시할 비용.

---

## ✨ 올바른 이해

### 오른쪽-왼쪽 매칭 이유

```
규칙: .nav .item a:hover

요소 e에 대해 매칭 검사:
  
  방식 A: 왼쪽-오른쪽
    e에서 .nav 조상 찾기
    찾으면 그 안에서 .item 찾기
    그 안에서 a:hover 찾기
    → 트리를 *내려가며* 매칭. 일반적으로 비쌈.
  
  방식 B: 오른쪽-왼쪽
    e가 a:hover인가? → 아니면 즉시 fail
    예면 부모로 거슬러 .item 찾기
    찾으면 부모로 .nav 찾기
    → 트리를 *올라가며* 매칭. 빠른 fail.
```

오른쪽 끝(rightmost simple selector)이 *희소한 키*가 되어 인덱스로 빠른 후보 좁히기 가능.

### 무효화 범위

```
요소의 class가 바뀜
  → 그 요소의 매칭 규칙 *재평가*
  → 자손 중 *그 클래스에 의존하는 규칙*만 재평가
  → 형제·조상은 거의 영향 없음

부모의 class 바뀜
  → 자손 중 *그 부모 클래스에 의존하는 규칙*만 재평가
  
예: .parent .child rule이 있다면
  .parent 클래스 토글 시 모든 .child 후보가 재평가
```

→ *결합자가 많을수록 무효화 범위가 커짐*.

### BEM이 성능에 유리한 이유

```css
/* BEM */
.card__title { ... }
.card__title--featured { ... }

/* 결합자 기반 */
.card .title.featured { ... }
```

```
BEM:
  각 클래스가 *독립적인 매칭 키*
  무효화: 그 클래스가 바뀐 요소만

결합자 기반:
  .card 변경 시 모든 자손 .title.featured 재평가
  → 무효화 범위 큼
```

### 옛 가이드 vs 현대

| 옛 가이드 | 현대 |
|----------|------|
| ID > class > tag > * (셀렉터 빠르기) | 거의 무의미 |
| `*` 피하기 | 보통 OK (단 `* + *` 같은 결합자 결합은 주의) |
| 깊은 자손 셀렉터 피하기 | 여전히 유효 |
| `:nth-child` 비쌈 | 현대는 최적화 |
| `:has()` 비쌈 | 현대는 최적화 |

→ "셀렉터 길이"보다 "*결합자가 만드는 invalidation 범위*"가 진짜 비용.

---

## 🔬 내부 동작 원리

### 인덱스 구조

```
브라우저는 *오른쪽 끝 simple selector*로 인덱스 버킷
  - id 버킷: { "main": [규칙1, 규칙3, ...] }
  - class 버킷: { "btn": [규칙2, 규칙4, ...] }
  - tag 버킷: { "a": [규칙5, ...] }
  - 등

요소 e에 매칭:
  e의 id, class들, tag 각각으로 후보 규칙 모음
  그 후보들에 대해 오른쪽-왼쪽 매칭 검증
```

### Invalidation Set

```
브라우저는 각 클래스/속성마다 *어느 규칙이 의존하는지*를 미리 계산
  class "active" → invalidation set: [rule10, rule22, ...]

class active 변경 시
  invalidation set의 규칙들만 *재매칭*
  나머지는 그대로
```

### `:hover` 변경

```
:hover 상태 변경
  보통 *그 요소*만 영향
  단 .parent:hover .child 같은 셀렉터는
    .parent의 hover 상태가 모든 .child 후보를 재평가
```

→ hover 효과를 *자식*에 두려면 *그 자식만의 selector*로 좁히는 게 효율.

---

## 💻 실험으로 확인하기

### 실험 1: DevTools Performance Style Recalc

```html
<style>
  .deep .deep .deep .item { color: red; }   /* 깊은 결합자 */
  .item-active { color: red; }              /* 평탄 */
</style>

<button onclick="toggle1()">Toggle 1</button>
<button onclick="toggle2()">Toggle 2</button>

<div class="deep"><div class="deep"><div class="deep">
  <div class="item">1</div>
  <div class="item">2</div>
  <!-- 수천 개 -->
</div></div></div>

<script>
function toggle1() {
  document.body.classList.toggle('off');     // 무관 - 영향 없음
}
function toggle2() {
  // 깊은 결합자 부모 변경
  document.querySelector('.deep').classList.toggle('inactive');
}
</script>
```

Performance 패널에서 Style Recalculation 비용 비교.

### 실험 2: invalidation 범위 시각화

DevTools > Settings > Experiments > "Hide CSS rules whose pseudo-class is not active on the selected element" 등 옵션과 "Show Layer borders"로 무효화 범위 시각화.

### 실험 3: `:has()` 비용 측정

```html
<style>
  .card:has(.featured) { border: 2px solid gold; }
</style>

<!-- 수천 개 .card -->
```

JS로 `.featured` 토글 시 Performance에서 *부모 카드들의 재매칭* 관찰.

---

## ⚡ 성능 임팩트

| 셀렉터 패턴 | 비용 |
|------------|------|
| `.btn` | 가장 가벼움 |
| `.card .btn` | invalidation 범위 약간 큼 |
| `.a .b .c .d .e .btn` | 깊은 결합자, 무효화 큼 |
| `#main .btn` | 인덱스 효율, 가벼움 |
| `body > div:nth-child(3) .btn` | 위치 의존, 자손에 광범위 영향 |
| `:has(...)` 단순 | OK (현대 최적화) |
| `:has(*)` 광범위 | 비쌈 |

---

## 🤔 트레이드오프

| 스타일 패턴 | 장점 | 단점 |
|------------|------|------|
| BEM 평탄 | 무효화 좁음, 명확 | 클래스명 길어짐 |
| 결합자 기반 | 적은 클래스 | 무효화 범위 큼 |
| `@layer`로 격리 | 캐스케이드 깔끔 | 신생 (지원 확인) |
| 컴포넌트 scoped CSS | 자동 격리 | 빌드 도구 의존 |

---

## 📌 핵심 정리

```
브라우저 매칭 = 오른쪽-왼쪽
  rightmost simple selector로 인덱스
  올라가며 매칭, 빠른 fail

무효화 범위
  결합자 많을수록 큼
  부모 클래스 변경 → 자손 매칭 후보 광범위 재평가

권장
  ✓ 평탄한 클래스 (BEM)
  ✓ 깊은 결합자 회피
  ✓ :has() OK (현대 최적화)
  ✓ * { box-sizing: border-box } OK
  ✗ 위치 기반 (:nth-child가 결합자 끝에 깊게)
```

---

## 🤔 생각해볼 문제

**Q1.** `.list > .item ~ .item` 같은 형제 결합자의 무효화 영향은?

> **해설**: `.item` 하나가 추가/제거되면 *뒤따르는 모든 .item*의 매칭이 재평가. 동적 리스트에서 비쌀 수 있음. lobotomized owl 같은 패턴(`* + *`)이 같은 영향. gap이나 explicit 클래스로 회피.

**Q2.** Tailwind 같은 utility-first CSS는 성능에 어떤 영향?

> **해설**: 셀렉터 대부분이 *단일 클래스*(`.text-red-500`) → 인덱스 매우 효율, 무효화 좁음. 단 *HTML이 무거워짐*. 트레이드오프.

**Q3.** *CSS-in-JS* 런타임이 성능 문제를 일으키는 경우는?

> **해설**: 런타임에 `insertRule`로 매번 새 규칙 추가 → 스타일시트 *재인덱싱* 비용. 컴포넌트 마운트마다 발생하면 누적. 빌드타임 추출(zero-runtime CSS-in-JS)이 해결.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-01_레이아웃_비용-lightgrey?style=flat-square)](./01-layout-cost-reflow.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-03_CLS-brightgreen?style=flat-square)](./03-cls-layout-shift.md)

</div>
