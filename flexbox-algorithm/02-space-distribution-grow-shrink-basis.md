# 공간 분배 — flex-grow / shrink / basis의 정확한 계산 단계

---

## 🎯 핵심 질문

- `flex: 1 1 auto`는 정확히 무엇을 의미하며, 컨테이너 폭 600px일 때 결과 크기는?
- *hypothetical main size*는 어떻게 계산되며, 거기서부터 *free space* 분배가 어떻게 진행되는가?
- `flex-basis: 0`과 `flex-basis: auto`는 결과를 어떻게 달리 만드는가?
- `flex-shrink`는 *왜* 단순 비율이 아니고 *basis로 가중*되는가?
- 자주 쓰이는 `flex: 1`, `flex: 1 1 0`, `flex: auto`, `flex: none`은 각각 어떻게 풀이되나?

---

## 🔍 왜 이게 존재하는가

여러 아이템을 한 행에 두고 *컨테이너 가용 공간을 분배*하려면 한 가지 답이 필요합니다:
- 누구를 얼마나 *늘릴지*
- 부족할 때 누구를 얼마나 *줄일지*
- 시작 크기는 어디로 잡을지

이걸 정확히 정의한 게 `flex-grow` / `flex-shrink` / `flex-basis` 3종 세트입니다.

---

## 😱 흔한 오해

### 오해 1: "`flex: 1`이면 똑같이 1/N씩 나눈다"

상황에 따라 다릅니다. `flex: 1`은 `flex: 1 1 0`이라 *남은 공간*을 *grow 비율*로 나눕니다. *basis가 0*이라 결과적으로 자식 크기는 같아지지만, basis가 다르면(`flex: 1 1 auto`) 결과가 *content size + 남은 공간 분배*가 됩니다.

### 오해 2: "`flex-shrink: 1`이면 똑같이 줄어든다"

아닙니다. shrink는 *basis로 가중된 비율*로 분배됩니다. 큰 basis가 더 많이 줄어듭니다(직관에 맞음: "큰 박스가 양보").

### 오해 3: "`flex-basis`가 `width`보다 우선이다"

이 표현은 부정확. 정확히는 *main 축에 대해 width(또는 height)가 무시되고 flex-basis가 hypothetical main size로 쓰임*. cross 축의 width/height는 영향 없음.

---

## ✨ 올바른 이해

### `flex` 단축의 풀이

```
flex: <grow> <shrink> <basis>

기본값: flex: 0 1 auto

자주 쓰는 단축:
  flex: 1        → 1 1 0       (균등 분배)
  flex: auto     → 1 1 auto    (콘텐츠 + 남은 공간)
  flex: none     → 0 0 auto    (고정)
  flex: 0        → 0 1 0       (시작 0, shrink 가능)
  flex: 2 1 0    → 명시
```

### 분배 알고리즘 (단순화된 3단계)

```
1) 각 item의 hypothetical main size = flex-basis (auto면 콘텐츠 측정)
2) 합 vs 컨테이너 가용 공간 비교
   - 합 < 가용 → growing 단계 (free space > 0)
   - 합 > 가용 → shrinking 단계 (free space < 0)
3) free space를 분배
   - growing: flex-grow 비율로
   - shrinking: (flex-shrink × basis) 가중치로
```

### 예시 1: growing

```
컨테이너 600px, 아이템 3개, basis 100/100/100, grow 1/2/3, shrink 1/1/1

1) 합 = 300, free space = 300
2) grow 합 = 6, 비율 1:2:3
3) 분배: +50 / +100 / +150
4) 결과: 150 / 200 / 250
```

### 예시 2: shrinking

```
컨테이너 200px, 아이템 3개, basis 100/100/100, grow 0/0/0, shrink 1/1/1

1) 합 = 300, free space = -100 (100 부족)
2) shrink 가중 = basis × shrink = 100/100/100, 합 300
3) 각자 차감: 100/300 × 100 = 33.33...
4) 결과: 약 66.67 / 66.67 / 66.67 (총 200)
```

### 예시 3: min-width:auto가 막을 때

```
basis: 100, content min: 80 (긴 단어 "antidisestablishmentarianism")
free space 분배 후 의도: 50으로 줄이려 함
→ min-width: auto가 작동해서 80까지밖에 못 줄임

→ 다른 아이템이 더 줄어들거나 컨테이너를 뚫고 나감(overflow)
```

(Ch3-04에서 자세히)

---

## 🔬 내부 동작 원리

### Step-by-step (명세 단순화)

```
A. flex-basis 결정
   basis == content/auto:
     measure 아이템의 콘텐츠 max-content/min-content
   basis == 길이값:
     그 값
   basis == 0:
     0

B. hypothetical main size = clamp(basis, min, max)

C. free_space = container_main_size - Σ hypothetical_main_size - gaps

D. if free_space > 0:
     growing
     factor = flex-grow
     if Σ grow > 0:
       distribute: each += free_space × (grow_i / Σ grow)
     else:
       free_space는 사용 안 됨(여백 남음, justify-content가 처리)
   else if free_space < 0:
     shrinking
     factor = flex-shrink × basis
     distribute: each -= |free_space| × (factor_i / Σ factor)

E. min/max 클램프 적용 (min-width:auto, max-width 등)
F. 클램프로 인해 분배가 더 가능하면 한 번 더 분배
```

### flex-basis: auto의 실제 의미

```
basis가 auto면 main axis의 *used width* (보통 content-based)를 hypothetical로 사용
→ "콘텐츠 크기에서 시작해서 분배에 참여"

basis: 0이면 시작 크기를 0으로 두고 *전부 free_space로 분배*
→ "콘텐츠 무시하고 비율만"
```

이 차이가 `flex: 1` (= `1 1 0`)와 `flex: auto` (= `1 1 auto`)의 차이입니다.

### shrink가 basis로 가중되는 이유

```
직관: "큰 박스가 더 양보해야 한다"
공식: shrink_factor = flex-shrink × basis
     → basis 큰 박스가 더 많은 비율로 줄어듦

이게 없으면 100px과 500px이 같은 양만큼 줄어들어 시각적으로 부자연.
```

---

## 💻 실험으로 확인하기

### 실험 1: grow 비율 분배

```html
<style>
  .flex { display: flex; width: 600px; border: 1px solid; }
  .flex > div { background: lightblue; outline: 1px solid red; padding: 0; }
  .a { flex: 1 0 100px; }   /* basis 100, grow 1 */
  .b { flex: 2 0 100px; }
  .c { flex: 3 0 100px; }
</style>
<div class="flex">
  <div class="a">150px</div>
  <div class="b">200px</div>
  <div class="c">250px</div>
</div>
```

DevTools > Computed로 각자의 width가 150/200/250임을 확인.

### 실험 2: `flex: 1` vs `flex: auto`

```html
<style>
  .flex { display: flex; width: 600px; border: 1px solid; }
  .flex > div { background: lightblue; outline: 1px solid red; padding: 0 4px; }
</style>

<!-- flex: 1 → 1 1 0 → 콘텐츠 무시, 균등 -->
<div class="flex">
  <div style="flex: 1">짧음</div>
  <div style="flex: 1">중간 길이 텍스트</div>
  <div style="flex: 1">아주 길고 길고 긴 텍스트 ...</div>
</div>

<!-- flex: auto → 1 1 auto → 콘텐츠 기반 + 남은 공간 분배 -->
<div class="flex">
  <div style="flex: auto">짧음</div>
  <div style="flex: auto">중간 길이 텍스트</div>
  <div style="flex: auto">아주 길고 길고 긴 텍스트 ...</div>
</div>
```

→ `flex: 1`은 셋이 같은 너비. `flex: auto`는 콘텐츠 양에 비례.

### 실험 3: shrinking 분배 검증

```html
<style>
  .flex { display: flex; width: 200px; border: 1px solid; }
  .flex > div { background: lightblue; outline: 1px solid red; }
  .a { flex: 0 1 100px; }
  .b { flex: 0 1 100px; }
  .c { flex: 0 1 100px; }
</style>
<div class="flex">
  <div class="a">A</div>
  <div class="b">B</div>
  <div class="c">C</div>
</div>
```

→ 셋이 약 66.67px씩.

---

## ⚡ 성능 임팩트

| 구성 | 비용 |
|------|------|
| `flex: 1 1 0` | basis 측정 없음, 가장 가벼움 |
| `flex: 1 1 auto` | 콘텐츠 측정 1회 |
| 중첩 flex 내 `flex-basis: auto` | 내부 콘텐츠 측정 다중 패스 발생 가능 |
| `min-width: auto` 자동 활성 | 콘텐츠 최소 측정 |

→ 성능 민감 환경에서는 `flex: 1` 같은 *basis 0* 형태가 가장 예측 가능.

---

## 🤔 트레이드오프

| 선언 | 적합 시 |
|------|--------|
| `flex: 1` | 균등 분배, 콘텐츠 무관 |
| `flex: auto` | 콘텐츠 기반 시작 + 남는 공간 부드러운 분배 |
| `flex: none` | 고정 크기 (아이콘, 액션 버튼) |
| `flex: 0 0 200px` | 사이드바 같은 고정 폭 |

---

## 📌 핵심 정리

```
flex: <grow> <shrink> <basis>  기본 0 1 auto

분배 알고리즘
  1. basis로 hypothetical main size
  2. free_space = container - Σ hypothetical
  3. > 0이면 grow 비율, < 0이면 shrink × basis 가중치로 분배
  4. min/max 클램프, 부족하면 재분배

자주 쓰는 단축
  flex: 1     → 1 1 0     (균등)
  flex: auto  → 1 1 auto  (콘텐츠 + 분배)
  flex: none  → 0 0 auto  (고정)

함정: min-width: auto가 콘텐츠 최소 폭으로 분배를 막음 (Ch3-04)
```

---

## 🤔 생각해볼 문제

**Q1.** `<input>` 두 개에 `flex: 1`을 줬더니 *오버플로*가 납니다. 왜?

> **해설**: `<input>`은 기본 *intrinsic minimum size*가 약 200px 정도(브라우저별 상이). `min-width: auto`가 작동해 더 못 줄어들어 결국 컨테이너 넘침. 해결: `input { min-width: 0; }`.

**Q2.** `flex: 1 1 0%`과 `flex: 1 1 0`는 다른가요?

> **해설**: 명세상 `0%`는 *퍼센트*로 다뤄지는데, 부모 main size가 `auto`이거나 indefinite한 경우 *콘텐츠 측정으로 폴백*하는 경우가 있어 결과가 달라질 수 있습니다. 안전을 위해 `0`(단위 없음 or `0px`)을 권장.

**Q3.** Flex 컨테이너에 `gap: 16px`을 주면 분배 계산에서 어떻게 다뤄지나요?

> **해설**: gap은 *분배 대상 free_space에서 미리 차감*된 후 분배가 진행됩니다. 즉 `free_space = container - Σ hypothetical - Σ gap`. 그래서 gap이 큰 컨테이너는 자식들이 *더 작아지거나 늘어남 폭이 줄어듦*.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-01_Flex_컨테이너-lightgrey?style=flat-square)](./01-flex-container-items.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-03_정렬-brightgreen?style=flat-square)](./03-alignment-justify-align.md)

</div>
