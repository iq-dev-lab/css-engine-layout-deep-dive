# sticky 동작 원리 — 스크롤 컨테이너·임계값·sticky가 안 먹는 이유

---

## 🎯 핵심 질문

- sticky는 *언제* relative처럼 동작하고 *언제* fixed처럼 동작하는가?
- 어떤 조상이 *스크롤 컨테이너*로 인식되는가?
- sticky가 *전혀 작동하지 않는* 흔한 5가지 원인은?
- top과 bottom을 *동시에* 지정하면 어떻게 되는가?
- 여러 sticky 요소가 *겹쳐서 밀어내는* 효과는 어떻게 만드나?

---

## 🔍 왜 이게 존재하는가

```
fixed 헤더:
  스크롤 어디서든 보이지만 *문서 흐름에서 빠짐* → 자리 안 만듦

sticky 헤더:
  *문서 흐름 안*에서 일반 자리를 차지
  스크롤로 임계값 도달 시 *그 자리에 고정*
  → 자연스러운 스크롤 헤더, 카테고리 라벨 등에 적합
```

---

## 😱 흔한 오해

### 오해 1: "sticky는 항상 작동한다"

5가지 함정으로 흔히 무력화됨(아래 정리).

### 오해 2: "sticky의 스크롤 컨테이너는 viewport"

스크롤이 *발생하는 가장 가까운 조상*이 컨테이너. 부모 중 `overflow: auto`/`scroll`인 게 있으면 *그게* 컨테이너이고 viewport가 아님.

### 오해 3: "top, bottom 함께 주면 둘 다 사용"

스크롤 방향에 따라 *한 쪽만* 활성. 위로 스크롤이면 top 임계값, 아래로 스크롤이면 bottom 임계값.

---

## ✨ 올바른 이해

### 작동 사이클

```
1. 일반 흐름 안 (relative처럼)
2. 스크롤로 자기 시작점이 임계값에 도달
3. 그 임계값에서 *스크롤 컨테이너 시야에 고정*
4. 다음 sticky 요소가 밀어내거나 부모 컨테이너의 끝에 도달하면
5. 다시 흐름으로 복귀
```

### sticky가 안 먹는 5가지 함정

```
1. 임계값 미명시
   position: sticky만 주고 top/bottom/left/right 없음 → 임계값 없어 작동 안 함

2. 부모에 height 없음
   부모가 콘텐츠 크기로만 있으면 스크롤이 안 일어나 sticky 발동 안 함

3. 부모에 overflow != visible
   부모가 overflow: hidden/auto/scroll이면 *그 부모가 스크롤 컨테이너*
   → viewport 기준 sticky가 아닌 부모 기준
   (특히 overflow: hidden은 스크롤이 안 일어나는데도 컨테이너로 인식되어
    sticky가 사실상 무력화될 수 있음)

4. 부모와 자식 size가 같음
   sticky 요소가 *움직일 공간*이 없으면 임계값 도달 후 그대로 끝

5. 조상의 transform 등
   absolute/fixed처럼 CB 변경은 아니지만, 일부 contain 속성이 영향
```

### top + bottom 함께

```css
.sticky {
  position: sticky;
  top: 0;       /* 위로 스크롤 시: 상단에 고정 */
  bottom: 0;    /* 아래로 스크롤 시: 하단에 고정 */
}
```

스크롤 방향에 따라 *한쪽만 활성*. 페이지 양 끝에 보이는 *플로팅 라벨* 패턴.

---

## 🔬 내부 동작 원리

### 스크롤 컨테이너 결정

```
sticky 요소의 *가장 가까운 스크롤 컨테이너*:
  - body / html (viewport)
  - overflow가 visible이 아닌 조상

레이아웃 시 정해지고, 그 컨테이너의 시야 좌표계 안에서 동작
```

### 임계값과 고정

```
스크롤하면 sticky 요소의 *현재 위치*가 갱신됨
top: 0이면:
  스크롤 컨테이너 상단 = sticky 요소 상단보다 아래일 때 → 일반 위치
  넘어가면 → sticky 요소의 상단을 컨테이너 상단으로 고정
```

paint 단계에서 *고정 좌표*로 그리되, *레이아웃은 원래 자리*. 그래서 자기 자리가 *비어보이지 않고* 일관됨.

### 다음 sticky가 밀어내기

```
같은 부모 안에 sticky 요소가 여러 개:
  각자 자기 임계값에서 고정
  뒤따라오는 sticky가 *위쪽 sticky를 밀어냄* (자기 자리가 위 sticky 아래에 와야 하기 때문)
  → 카테고리 라벨이 다음 카테고리에 자연스럽게 *대체*되는 효과
```

---

## 💻 실험으로 확인하기

### 실험 1: 기본 sticky 헤더

```html
<style>
  .container { height: 400px; overflow: auto; border: 1px solid; }
  .header {
    position: sticky; top: 0;
    background: rgba(255,255,255,0.95);
    padding: 8px; border-bottom: 1px solid;
  }
  .filler { height: 100px; padding: 8px; }
</style>
<div class="container">
  <div class="header">Sticky Header</div>
  <div class="filler">1</div><div class="filler">2</div>
  <div class="filler">3</div><div class="filler">4</div>
  <div class="filler">5</div><div class="filler">6</div>
</div>
```

→ 스크롤하면 헤더가 컨테이너 상단에 *고정*.

### 실험 2: 여러 sticky 카테고리 라벨

```html
<style>
  .scroll { height: 300px; overflow: auto; border: 1px solid; }
  .label {
    position: sticky; top: 0;
    background: lightblue; padding: 4px 8px; font-weight: bold;
  }
  .item { padding: 8px 16px; border-bottom: 1px solid #eee; }
</style>
<div class="scroll">
  <div class="label">A</div>
  <div class="item">Apple</div><div class="item">Avocado</div>
  <div class="label">B</div>
  <div class="item">Banana</div><div class="item">Blueberry</div>
  <div class="label">C</div>
  <div class="item">Cherry</div><div class="item">Cranberry</div>
</div>
```

→ 각 라벨이 자기 섹션 동안 *상단에 고정*되다가 다음 라벨이 *밀어냄*.

### 실험 3: 부모 overflow: hidden 함정

```html
<style>
  .wrap { overflow: hidden; }       /* ← 함정 */
  .container { height: 300px; border: 1px solid; }
  .header { position: sticky; top: 0; background: yellow; padding: 8px; }
</style>
<div class="wrap">
  <div class="container">
    <div class="header">안 먹어요 - 부모가 overflow: hidden</div>
    ...
  </div>
</div>
```

→ sticky가 발동 안 함.

### 실험 4: top + bottom 같이

```html
<style>
  .scroll { height: 200px; overflow: auto; border: 1px solid; padding: 8px; }
  .pin { position: sticky; top: 0; bottom: 0; background: orange; padding: 4px; }
</style>
<div class="scroll">
  <div style="height: 600px">
    스크롤하면 pin이 위/아래 어느 끝에 *항상* 머무름
    <div class="pin">PIN</div>
  </div>
</div>
```

---

## ⚡ 성능 임팩트

- sticky는 *paint 단계*에서 위치를 갱신 → reflow 없이 부드럽게 작동.
- 스크롤 핸들러 JS 대비 *훨씬 빠르고 부드러움*.
- 다만 *복합 합성 레이어*가 생겨 메모리 약간 증가. 보통 무시 가능.

---

## 🤔 트레이드오프

| 패턴 | 적합 |
|------|------|
| sticky 헤더 | 자연스러운 흐름 헤더 |
| sticky 사이드바 | 본문 옆에 머무는 TOC |
| fixed 헤더 | 흐름 자리 안 만듦 (overlay 느낌) |
| `<dialog>` + Top Layer | 모달 (sticky가 아님) |

---

## 📌 핵심 정리

```
sticky 사이클
  일반 흐름 → 임계값 도달 시 고정 → 부모 끝 또는 다음 sticky가 밀어내면 해제

5가지 함정
  □ top/bottom 명시 안 함
  □ 부모 height 없음
  □ 부모 overflow != visible
  □ 부모와 sticky 같은 크기 → 움직일 공간 없음
  □ 조상의 contain/transform 효과

top + bottom 함께 → 스크롤 방향별 한쪽만 활성
여러 sticky → 자연스러운 밀어내기 효과
```

---

## 🤔 생각해볼 문제

**Q1.** Modal 안에 sticky 헤더가 있는데 작동 안 합니다. 어떤 디버깅이 필요할까요?

> **해설**: Modal 컨테이너가 *flex* 또는 *overflow: hidden*이면 sticky의 스크롤 컨테이너가 모달이 됨. 그런데 모달 자체 height가 정해져 있어도 *콘텐츠 area*의 overflow 설정과 height를 함께 확인. 모달 본문에 `overflow: auto; height: ...`를 정확히 주고 sticky는 그 안에 두기.

**Q2.** sticky 요소가 viewport에 아주 잘 붙다가 갑자기 사라집니다. 왜?

> **해설**: 부모 컨테이너의 *끝* 도달. sticky는 부모 영역을 벗어나는 순간 해제. 의도가 *부모 끝까지 따라가게*라면 부모 height를 정확히, *전체 viewport까지 따라가게*라면 부모를 충분히 크게 두기.

**Q3.** sticky 요소의 z-index를 9999로 줬는데 다른 요소가 가립니다. 왜?

> **해설**: stacking context 함정(Ch5-04, Ch5-05). sticky 요소의 부모가 *새 stacking context*를 만들면 sticky의 z-index가 그 context 안에 갇혀 외부 요소를 못 이김. `isolation: isolate` 또는 부모의 context 만드는 속성 확인.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-02_absolute의_기준-lightgrey?style=flat-square)](./02-absolute-positioning-ancestor.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-04_Stacking_Context-brightgreen?style=flat-square)](./04-stacking-context-creation.md)

</div>
