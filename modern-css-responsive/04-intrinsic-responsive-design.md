# 본질적 반응형(Intrinsic Web Design) — 콘텐츠 기반 사고로의 전환

---

## 🎯 핵심 질문

- "extrinsic"(미디어쿼리 기반)과 "intrinsic"(콘텐츠 기반) 디자인 철학은 무엇이 다른가?
- 미디어쿼리 없는 반응형은 *왜* 더 견고한가?
- `auto-fit + minmax + clamp + min()/max()`의 조합 패턴은?
- Every Layout의 핵심 레이아웃(Stack, Cluster, Sidebar, Switcher) 알고리즘 이해
- 컴포넌트가 *부모와 자손 모두로부터* 독립적이 되는 것의 의미

---

## 🔍 왜 이게 존재하는가

```
extrinsic(전통):
  뷰포트 폭 N 이하면 이렇게, N 이상이면 저렇게
  → 모든 컴포넌트가 *같은 단절점*에서 분기
  → 디자인 시스템 컴포넌트가 사이드바·메인에 *같은 모양*으로 강제

intrinsic(본질적):
  컴포넌트가 *자기와 콘텐츠*만 보고 결정
  → 어디에 두든 *그 환경에 맞게* 자동 적응
  → 컨테이너 쿼리(Ch6-02)와 같은 철학
```

---

## 😱 흔한 오해

### 오해 1: "미디어쿼리는 구식이다"

전체 페이지 레이아웃 변경에는 여전히 필수. *컴포넌트 레벨*에서 미디어쿼리 의존을 줄이자는 게 intrinsic의 주장.

### 오해 2: "intrinsic은 완벽한 자동화"

여전히 *디자이너의 의도*가 필요. 단지 *조건 분기 방식*이 다를 뿐.

### 오해 3: "Flex/Grid를 알면 intrinsic 디자인"

도구일 뿐. *철학*은 "컨테이너 의존 최소화 + 콘텐츠 우선".

---

## ✨ 올바른 이해

### Every Layout의 핵심 레이아웃

#### 1. Stack — 수직 간격 일관성

```css
.stack > * + * { margin-block-start: var(--space, 1rem); }
```

또는 모던하게:
```css
.stack { display: flex; flex-direction: column; gap: 1rem; }
```

#### 2. Box — 컨테이너 자체

```css
.box {
  padding: var(--s1, 1rem);
  border: var(--border, 1px solid);
}
```

#### 3. Center — 중앙 + 최대 폭

```css
.center {
  max-inline-size: 60ch;
  margin-inline: auto;
  padding-inline: var(--s1, 1rem);
}
```

#### 4. Cluster — 인라인 아이템 묶음(태그, 액션)

```css
.cluster {
  display: flex; flex-wrap: wrap;
  gap: 1rem;
  align-items: center;
}
```

#### 5. Sidebar — 사이드와 본문, 폭 임계값에서 자동 wrap

```css
.sidebar {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}
.sidebar > :first-child { flex-basis: 250px; flex-grow: 1; }
.sidebar > :last-child  { flex-basis: 0; flex-grow: 999; min-width: 50%; }
```

→ 컨테이너가 좁으면 두 자식이 *세로로 wrap*. 미디어쿼리 없음.

#### 6. Switcher — N개 자식이 폭에 따라 가로/세로 자동 전환

```css
.switcher {
  display: flex; flex-wrap: wrap;
  gap: 1rem;
}
.switcher > * {
  flex-grow: 1;
  flex-basis: calc((30rem - 100%) * 999);
}
```

`(30rem - 100%)`가 음수가 되면(컨테이너가 30rem 이상) basis는 *큰 음수 × 999 = 매우 음수* → 0으로 클램프, 자식들이 한 줄. 그 외엔 *각자 100%로 wrap*.

#### 7. Cover — 풀스크린 + 콘텐츠 중앙

```css
.cover {
  display: flex; flex-direction: column;
  min-block-size: 100vh;
}
.cover > * { margin-block: auto; }
```

#### 8. Grid — 카드 갤러리(Ch4-05의 auto-fit)

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(200px, 100%), 1fr));
  gap: 1rem;
}
```

### Frame — aspect-ratio 보장

```css
.frame {
  aspect-ratio: 16/9;
  overflow: hidden;
}
.frame > img, .frame > video {
  width: 100%; height: 100%; object-fit: cover;
}
```

---

## 🔬 내부 동작 원리

### Switcher의 트릭 분석

```
flex-basis: calc((30rem - 100%) * 999)

컨테이너 폭 = W
100% = W (flex item의 basis 계산에서 % = container)

case 1: W < 30rem
  (30rem - W) = 양수
  basis = (양수) × 999 = 매우 큰 값 → 사실상 무한대 → 100%로 클램프
  → 각 아이템이 100% basis → wrap 발동 → 세로 정렬

case 2: W >= 30rem
  (30rem - W) = 음수
  basis = (음수) × 999 = 매우 큰 음수 → 0으로 클램프
  → 각 아이템 basis 0 → free space에서 grow 1로 균등 → 한 줄
```

→ 미디어쿼리 한 줄 없이 *임계값 동작*.

### Sidebar의 trick 분석

```
:last-child {
  flex-basis: 0;
  flex-grow: 999;     /* 압도적으로 큰 grow */
  min-width: 50%;     /* 콘텐츠 영역이 컨테이너 50% 이상이어야 함 */
}

컨테이너 충분히 넓을 때:
  사이드 (250px) + 본문 (남은 공간 — 매우 큼)
  
좁아져서 본문이 50% 미만이 되려는 순간:
  flex-wrap: wrap가 발동
  → 사이드와 본문이 세로로 분리
```

---

## 💻 실험으로 확인하기

### 실험 1: Sidebar 패턴

```html
<style>
  .sidebar { display: flex; flex-wrap: wrap; gap: 1rem; border: 1px solid; padding: 8px; }
  .sidebar > :first-child { flex-basis: 250px; flex-grow: 1; background: lightblue; padding: 16px; }
  .sidebar > :last-child  { flex-basis: 0; flex-grow: 999; min-width: 50%; background: lightyellow; padding: 16px; }
</style>

<div class="sidebar">
  <aside>Sidebar 250px (자동 wrap)</aside>
  <main>Main 본문 — 좁으면 wrap.</main>
</div>
```

브라우저 폭을 줄였다 늘렸다 해보면 *부드럽게 wrap*. 미디어쿼리 0줄.

### 실험 2: Switcher

```html
<style>
  .switcher { display: flex; flex-wrap: wrap; gap: 1rem; border: 1px solid; padding: 8px; }
  .switcher > * { flex-grow: 1; flex-basis: calc((30rem - 100%) * 999); background: lightblue; padding: 12px; }
</style>

<div class="switcher">
  <div>A</div><div>B</div><div>C</div>
</div>
```

→ 30rem(약 480px) 임계값에서 *자동으로 가로/세로 전환*.

### 실험 3: Cluster (태그)

```html
<style>
  .cluster { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; padding: 8px; border: 1px solid; }
  .cluster > * { background: lightblue; padding: 4px 8px; border-radius: 999px; }
</style>

<ul class="cluster">
  <li>JavaScript</li><li>TypeScript</li><li>React</li>
  <li>CSS</li><li>HTML</li><li>WebGL</li>
</ul>
```

### 실험 4: Center 패턴

```html
<style>
  .center {
    max-inline-size: 60ch;
    margin-inline: auto;
    padding-inline: 1rem;
    border: 1px dashed;
  }
</style>

<article class="center">
  <h1>제목</h1>
  <p>본문이 65자(ch) 이상 가지 않도록 자연스럽게 제한. 가독성 보호.</p>
</article>
```

---

## ⚡ 성능 임팩트

- *미디어쿼리 비교*가 줄어들어 스타일 무효화가 *지속적으로 조금씩*. 큰 도약 없음.
- 컴포넌트 격리가 잘 되어 *부분 reflow* 가능성 증가.
- 디자인 시스템 컴포넌트의 *재사용성*이 높아 코드 양 감소.

---

## 🤔 트레이드오프

| 방식 | 장점 | 단점 |
|------|------|------|
| Extrinsic (미디어쿼리) | 명시적, 디버깅 쉬움 | 컴포넌트가 컨테이너 인식 못 함 |
| Intrinsic (Every Layout) | 컴포넌트 독립성, 적은 코드 | 트릭이 *읽기 어려움* |
| Container Queries (Ch6-02) | 명시적 컴포넌트 분기 | 컨테이너 등록 필요 |

→ 셋을 *섞어서* 쓰는 게 현실. 큰 그림은 미디어쿼리, 컴포넌트는 CQ + intrinsic 패턴.

---

## 📌 핵심 정리

```
Intrinsic = 콘텐츠와 자기 폭만 보고 결정. 미디어쿼리 의존 최소화

Every Layout 핵심
  Stack    : 수직 간격
  Box      : 컨테이너
  Center   : 중앙 + 최대 폭(60ch 등)
  Cluster  : 태그·액션 묶음
  Sidebar  : 사이드와 본문 wrap
  Switcher : N개 자식 가로/세로 자동 전환
  Cover    : 풀스크린 + 중앙
  Grid     : auto-fit + minmax + min()

도구
  Flex + flex-wrap + gap
  Grid + auto-fit/fill + minmax
  clamp / min / max
  CQ + 논리 속성
```

---

## 🤔 생각해볼 문제

**Q1.** Sidebar 트릭의 `flex-grow: 999`는 왜 큰 숫자인가요?

> **해설**: 본문이 *압도적으로* 남은 공간을 가져가게 하여 사이드가 *고정 폭에 가까이* 유지되도록. 일반적인 1:1 비율이면 본문이 사이드 폭만큼 작아질 때마다 둘 다 같이 줄어들어 의도와 어긋남.

**Q2.** Switcher의 30rem 임계값을 컴포넌트별로 다르게 두려면?

> **해설**: CSS 변수: `--threshold: 30rem; flex-basis: calc((var(--threshold) - 100%) * 999)`. 컴포넌트별로 *임계값을 토큰화*. 매우 강력한 패턴.

**Q3.** Intrinsic 디자인의 *한계*는?

> **해설**: (a) 디자인이 컨테이너 폭이 아닌 *복합 조건*(예: viewport orientation + 사용자 설정)에 따라 갈리는 경우. (b) 큰 그림 페이지 레이아웃은 여전히 미디어쿼리가 자연스러움. (c) 트릭이 *팀 컨벤션 없으면 읽기 어려움*. 토큰화·문서화 필수.

---

<div align="center">

[![◀ 이전](https://img.shields.io/badge/◀_이전-03_모던_함수-lightgrey?style=flat-square)](./03-modern-functions.md) [![📚 목차](https://img.shields.io/badge/📚_목차-README-blue?style=flat-square)](../README.md) [![다음 ▶](https://img.shields.io/badge/다음_▶-05_contain-brightgreen?style=flat-square)](./05-contain-content-visibility.md)

</div>
