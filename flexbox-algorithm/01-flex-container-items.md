# Flex 컨테이너와 아이템 — main/cross 축과 블록화의 규칙

---

## 🎯 핵심 질문

- main axis와 cross axis는 어떻게 결정되며, `flex-direction`이 축을 어떻게 회전하는가?
- Flex container 안에서 자식의 `display`(block/inline/inline-block)는 어떻게 처리되는가?
- Flex container 자신은 부모에게 *어떻게* 보이는가? (block vs inline)
- "Flex item이 된다"는 말의 정확한 의미와, 어떤 자식이 item이 되는가?
- *anonymous flex item*은 언제 생성되는가?

---

## 🔍 왜 이게 존재하는가

블록 흐름(BFC, IFC)은 *1차원 흐름*에 가깝습니다 — 위→아래 또는 좌→우. 하지만 실무는 "한 행에 분배하고, 부족하면 줄이거나 늘리고, 정렬을 한쪽 끝에 붙이는" 요구가 많습니다. 이걸 *flex*라는 1차원 분배 모델로 표준화한 게 Flexbox입니다.

---

## 😱 흔한 오해

### 오해 1: "Flex는 가로 정렬용이다"

`flex-direction`으로 *세로*로도 동작합니다. 사실 Flex는 *축 추상화*가 핵심이라, "main 축이 가로다 / 세로다"를 동적으로 바꾸는 게 가능.

### 오해 2: "Flex container 안 자식의 width는 그대로 적용된다"

Flex item의 `width`는 *hypothetical main size*로 시작점일 뿐, 컨테이너의 가용 공간에 따라 *grow*되거나 *shrink*됩니다(Ch3-02).

### 오해 3: "Flex가 자식 display를 block으로 바꾸지 않는다"

Flex container는 자식들을 *blockify*합니다. `display: inline`이나 `inline-block`도 *block-level 아이템*으로 다뤄집니다(단, 자체 박스 종류는 보존되어 *내부*에서는 일반 흐름 유지).

---

## ✨ 올바른 이해

### `display: flex` vs `display: inline-flex`

```css
.a { display: flex; }         /* 자신은 block-level container, 자식은 flex items */
.b { display: inline-flex; }  /* 자신은 inline-level container, 자식은 flex items */
```

container 자체가 부모 흐름에서 어떻게 보일지의 차이일 뿐, 내부 규칙은 같음.

### main axis와 cross axis

```
flex-direction:
  row             main = 좌→우, cross = 위→아래 (LTR 기준)
  row-reverse     main = 우→좌
  column          main = 위→아래, cross = 좌→우
  column-reverse  main = 아래→위
```

`justify-content`는 *main 축*, `align-items`/`align-content`는 *cross 축*. 축 추상화 덕에 `flex-direction`만 바꾸면 정렬 코드 그대로 회전.

### 어떤 자식이 Flex item이 되는가?

```
Flex container의 자식 중:
  ✓ 일반 요소 (모두 item이 됨)
  ✓ display: contents 요소의 *자식들* (할아버지가 container면 손주가 item)
  ✓ 텍스트 런 (anonymous flex item으로 래핑)
  
✗ ::before / ::after — 일반 요소가 아니지만 생성된다면 item이 됨
✗ position: absolute/fixed — out of flow이지만 *flex 위치는 유지* (절대 위치이되 컨테이너 기준)
```

### 자식 display의 blockification

```
display: inline → 시각적으론 block 유지
display: inline-block → block 처리
display: table-cell → 격리 단위로 처리
display: flex/grid → 그대로 (item이면서 자기 내부엔 FC 유지)
```

---

## 🔬 내부 동작 원리

### main / cross size 명명

```
main-axis 길이 → main size (width or height)
cross-axis 길이 → cross size

flex-basis: main size의 *시작점*
flex-grow/shrink: main size의 *조정 비율*
align-*: cross 축에서 정렬
```

이 명명 덕에 명세가 *축에 독립적인* 알고리즘으로 기술됩니다.

### anonymous flex item

```html
<div style="display: flex">
  text1  <!-- 텍스트 노드 -->
  <span>x</span>
  text2
</div>
```

각 텍스트 노드는 *anonymous flex item*으로 박스화됩니다. 이 박스에는 직접 스타일을 못 줍니다(공기처럼 존재).

### container의 cross 방향 크기 결정

- `align-items: stretch` (기본값): 자식을 cross 축에서 컨테이너 크기로 늘림.
- `align-items: flex-start` 등: 자식의 *고유 cross size*만큼만.
- `flex-direction: column`이면 자식들 height가 cross size 분배 대상이 아니라 *각자 고유 height*를 가짐.

---

## 💻 실험으로 확인하기

### 실험 1: 축 회전

```html
<style>
  .flex { display: flex; border: 2px solid; padding: 8px; gap: 8px; margin-bottom: 8px; }
  .flex > * { background: lightblue; padding: 8px; }
  .row { flex-direction: row; }
  .col { flex-direction: column; }
  .rrev { flex-direction: row-reverse; }
</style>
<div class="flex row"><div>A</div><div>B</div><div>C</div></div>
<div class="flex col"><div>A</div><div>B</div><div>C</div></div>
<div class="flex rrev"><div>A</div><div>B</div><div>C</div></div>
```

→ 같은 코드, `flex-direction`만 바꿔도 배치 회전.

### 실험 2: Blockification

```html
<style>
  .flex { display: flex; gap: 4px; }
  .flex > span { background: lightblue; }
  /* span은 원래 inline인데 flex item이 되면서 block처럼 width 적용됨 */
</style>
<div class="flex">
  <span style="width: 100px">A</span>
  <span style="width: 100px">B</span>
</div>
```

### 실험 3: anonymous flex item

```html
<style>
  .flex { display: flex; gap: 8px; background: lightgrey; padding: 8px; }
  .flex > * { background: white; padding: 4px; }
</style>
<div class="flex">텍스트 노드<span>span 박스</span></div>
```

DevTools에서 보면 "텍스트 노드"가 하나의 *item*으로 분리되어 자식 selector 카운트에 잡힙니다(`> *` selector 등으로 스타일링 불가).

---

## ⚡ 성능 임팩트

- Flex 자체의 alignment 계산은 O(n) — 자식 수에 선형.
- 다만 *콘텐츠 기반 사이징* (`flex-basis: auto`)에 *intrinsic measurement*가 필요할 때 2-pass 측정이 발생할 수 있어 더 비쌈.
- 가능하면 `flex-basis: 0` 또는 명시 길이를 주어 measurement 단순화.

---

## 🤔 트레이드오프

| 패턴 | 적합 |
|------|------|
| `display: flex` | 1D 분배·정렬(헤더, 카드 행) |
| `display: inline-flex` | 인라인 흐름 안 작은 정렬(아이콘+텍스트 묶음) |
| `display: grid` | 2D 배치, 명시 트랙이 필요할 때 |
| `display: contents`로 래퍼 제거 | 시맨틱 유지하며 박스 트리 평탄화 |

---

## 📌 핵심 정리

```
display: flex / inline-flex
  컨테이너의 자기 모습(block/inline) 결정
  자식은 모두 flex item

main axis / cross axis
  flex-direction으로 회전
  justify-* → main, align-* → cross

자식의 display 종류는 blockify됨
텍스트 노드는 anonymous flex item으로 랩핑
absolute/fixed 자식은 out of flow이지만 컨테이너 기준 정렬은 유지
```

---

## 🤔 생각해볼 문제

**Q1.** `flex-direction: column-reverse`인데 자식 첫 번째가 시각적으로 *아래*에 표시됩니다. 키보드 탭 순서는?

> **해설**: DOM 순서가 그대로라 탭 순서는 *위에서 아래(시각적으로)*가 아니라 *DOM 순서(시각적 아래→위)*. 접근성 측면에서 reverse 방향은 *주의가 필요*합니다 — 스크린리더와 키보드 흐름이 시각과 어긋날 수 있음.

**Q2.** `display: contents`로 중간 래퍼를 제거하면 무슨 일이 일어나나요?

> **해설**: 래퍼의 *박스*만 사라지고 자식들이 *조상의 FC*에 직접 노출됩니다. Flex/Grid 컨테이너 아래 중첩된 시맨틱 래퍼(`<section>`, `<article>`)를 *박스로는 평탄화하되 시맨틱은 보존*하는 용도. 단 접근성 트리 처리가 일관적이지 않은 브라우저가 있었어서 테스트 권장.

**Q3.** Flex container에 `position: absolute` 자식이 있으면 어떻게 되나요?

> **해설**: 그 자식은 *out of flow*가 되어 main/cross size 분배에서 제외됩니다. 하지만 `justify-content`/`align-items` 등의 *위치*는 자기 박스의 영향 없이 *그 자리에서* 적용됩니다(원래 위치 추정으로). 거의 항상 *명시적 top/left*로 컨테이너 기준 절대 위치를 줘서 쓰는 게 일반적.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-Ch2_IFC-lightgrey?style=flat-square)](../box-model-formatting-contexts/05-inline-formatting-context.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-02_공간_분배-brightgreen?style=flat-square)](./02-space-distribution-grow-shrink-basis.md)

</div>
