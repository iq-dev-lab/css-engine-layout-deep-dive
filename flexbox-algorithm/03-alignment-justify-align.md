# Flex 정렬 — justify-content / align-items / align-self / align-content

---

## 🎯 핵심 질문

- 각 정렬 속성이 *어느 축*에 작용하고 *어디부터 어디까지* 다루는가?
- `space-between` / `space-around` / `space-evenly`의 분배 차이는?
- 한 줄 Flex와 여러 줄 Flex(`flex-wrap`)에서 `align-content`가 어떻게 다른가?
- `align-items: stretch`(기본값)가 자식 height에 미치는 영향은?
- `align-self`는 *언제* 부모 `align-items`를 덮는가?

---

## 🔍 왜 이게 존재하는가

분배가 끝난 *후* 남은 공간(또는 cross 축의 공간)을 *어디로 몰지*가 정렬입니다. Flex에서는 main 축은 `justify-*`, cross 축은 `align-*`로 명확히 분리되어 있습니다.

---

## 😱 흔한 오해

### 오해 1: "`justify-content`는 가로 정렬"

main 축 정렬입니다. `flex-direction: column`이면 *세로* 정렬이 됩니다.

### 오해 2: "`align-items: center`만 알면 충분"

`baseline` 정렬도 자주 필요(예: 라벨+input). `stretch`가 기본값이라 *명시적으로 다른 값*을 안 주면 자식이 컨테이너 cross size로 늘어남.

### 오해 3: "`align-content`는 여러 줄일 때만 의미 있다"

맞습니다. 한 줄 Flex에서 `align-content`는 무시됩니다. 여러 줄(`flex-wrap: wrap` + 줄바꿈 발생)에서만 의미.

---

## ✨ 올바른 이해

### 정렬 속성 요약표

| 속성 | 대상 | 축 | 적용 시점 |
|------|------|---|---------|
| `justify-content` | 컨테이너 | main | 모든 아이템 |
| `align-items` | 컨테이너 | cross | 각 *행* 안의 아이템 |
| `align-self` | 아이템 | cross | 자기만 (align-items 덮어쓰기) |
| `align-content` | 컨테이너 | cross | *여러 행* 간 |

### justify-content 7가지

```
flex-start  : 시작에 몰기 (기본)
flex-end    : 끝에 몰기
center      : 가운데 묶음
space-between : 사이에만 균등 (양 끝 0)
space-around  : 각 아이템 주위 균등 (양 끝 = 절반)
space-evenly  : 모든 간격 동일 (양 끝 = 사이)
stretch       : (max-width 없을 때) 늘려서 채우기
```

### space-* 분배 차이

```
아이템 3개, 컨테이너 가로 400, 아이템 합 = 100

space-between → |[A 80] [B 80] [C 80]|   gap=80, 양 끝 0
space-around  → | 40 [A] 80 [B] 80 [C] 40 |
space-evenly  → | 60 [A] 60 [B] 60 [C] 60 |
```

---

## 🔬 내부 동작 원리

### 단계: 분배 후 정렬

```
1. flex-basis 기반 hypothetical size
2. grow/shrink로 main size 확정 (Ch3-02)
3. 남은 공간 처리: justify-content 적용
4. cross 축 처리: align-items(또는 align-self) 적용
5. 여러 줄이면 align-content로 행 간격 조정
```

### baseline 정렬

```
align-items: baseline
  각 아이템의 *첫 줄 baseline*을 정렬
  
사용처:
  라벨(텍스트) + input(인라인 박스) 정렬
  서로 다른 폰트 크기의 헤더와 메타 정보
```

### stretch 동작

```
align-items: stretch (기본값)
  cross 축에서 명시 size가 없는 아이템을 컨테이너 cross size로 늘림
  
명시 size 있으면 stretch 무시
  height: 50px 인 자식은 컨테이너 height와 무관
```

---

## 💻 실험으로 확인하기

### 실험 1: justify-content 6가지

```html
<style>
  .flex { display: flex; width: 400px; height: 60px; border: 1px solid; margin: 4px 0; }
  .flex > div { background: lightblue; padding: 8px; }
</style>
<div class="flex" style="justify-content: flex-start">  <div>A</div><div>B</div><div>C</div></div>
<div class="flex" style="justify-content: center">      <div>A</div><div>B</div><div>C</div></div>
<div class="flex" style="justify-content: space-between"><div>A</div><div>B</div><div>C</div></div>
<div class="flex" style="justify-content: space-around"> <div>A</div><div>B</div><div>C</div></div>
<div class="flex" style="justify-content: space-evenly"> <div>A</div><div>B</div><div>C</div></div>
```

### 실험 2: align-items 5가지

```html
<style>
  .flex { display: flex; height: 100px; border: 1px solid; gap: 4px; margin: 4px 0; }
  .flex > div { background: lightblue; padding: 8px; }
</style>
<div class="flex" style="align-items: stretch">  <div>A</div><div style="height:30px">B</div><div>C</div></div>
<div class="flex" style="align-items: center">    <div>A</div><div style="height:30px">B</div><div>C</div></div>
<div class="flex" style="align-items: baseline">  <div style="font-size:20px">A</div><div style="font-size:10px">B</div><div style="font-size:30px">C</div></div>
```

### 실험 3: align-self가 align-items 덮기

```html
<style>
  .flex { display: flex; height: 100px; align-items: flex-start; border: 1px solid; gap: 4px; }
  .flex > div { background: lightblue; padding: 8px; }
</style>
<div class="flex">
  <div>A (flex-start)</div>
  <div style="align-self: center">B (center)</div>
  <div style="align-self: flex-end">C (flex-end)</div>
</div>
```

### 실험 4: align-content (여러 줄)

```html
<style>
  .flex { display: flex; flex-wrap: wrap; width: 200px; height: 200px; border: 1px solid; gap: 4px; }
  .flex > div { background: lightblue; width: 80px; height: 30px; }
</style>
<div class="flex" style="align-content: space-between">
  <div>1</div><div>2</div><div>3</div><div>4</div><div>5</div><div>6</div>
</div>
```

→ 줄들이 위/아래 끝에 붙고 가운데에 빈 공간.

---

## ⚡ 성능 임팩트

- alignment 계산 자체는 가볍습니다.
- 다만 *기본 stretch* + 자식 *콘텐츠 측정*이 필요한 경우 *추가 measurement* 발생.
- `align-items: stretch`가 cross size 측정에 의존하지 않게 *명시적 height*를 주면 더 빠름.

---

## 🤔 트레이드오프

| 패턴 | 적합 |
|------|------|
| `justify-content: space-between` | 네비게이션 좌/우 분리 |
| `justify-content: center` + `flex: 1` 양 옆 | 중앙 메인, 양 옆 자동 균형 |
| `align-items: baseline` | 라벨+input, 폰트 다른 헤더 |
| `align-items: stretch` | 카드 행 — 모두 같은 height |
| `align-self`로 예외 | 한두 개만 다르게 |

---

## 📌 핵심 정리

```
정렬 4종
  justify-content    main 축, 모든 아이템
  align-items        cross 축, 각 줄 안 (기본 stretch)
  align-self         아이템이 align-items를 덮어씀
  align-content      여러 줄일 때 줄 간격

space-* 차이
  space-between: 양 끝 0, 사이만
  space-around : 양 끝 = 절반 사이
  space-evenly : 양 끝 = 사이

한 줄에서 align-content는 무시됨
```

---

## 🤔 생각해볼 문제

**Q1.** Flex 컨테이너에 `justify-content: center`를 줬는데 가운데 정렬이 안 됩니다. 가능한 원인은?

> **해설**: (a) 아이템 합이 컨테이너 폭과 같거나 큰 경우(남은 공간 0 또는 음수). (b) 자식 중 `flex: 1` 등이 *남은 공간을 다 먹어서* justify-content가 의미 없어진 경우. (c) `flex-direction: column`이면 *세로 가운데*가 됨.

**Q2.** 가로 카드 행에서 모든 카드를 같은 높이로 만들고 싶다면?

> **해설**: 아무것도 안 해도 됩니다 — `align-items: stretch`가 기본값이라 cross size가 같아집니다. 단 자식에 `height` 명시가 있으면 stretch가 무력화. 명시 height을 없애야 함.

**Q3.** `justify-content: center` + 자식 `flex: 1`을 동시에 쓰면 모순인가요?

> **해설**: `flex: 1`은 *남은 공간을 다 차지*하므로 *남은 공간 0*이 되어 justify-content가 영향을 못 줍니다. 한 가지만 의도에 맞춰 쓰는 게 일반적. 가운데 정렬과 grow를 같이 원하면 *양 옆에 빈 spacer*를 두는 패턴(`margin: auto`도 가능 — Ch3-04).

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-02_공간_분배-lightgrey?style=flat-square)](./02-space-distribution-grow-shrink-basis.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-04_자동_마진과_함정-brightgreen?style=flat-square)](./04-auto-margin-min-width-auto.md)

</div>
