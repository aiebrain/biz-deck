---
name: biz-deck
description: "VRL 스타일 비즈니스 프레젠테이션(HTML) 생성. 사용자가 조사한 자료를 입력하면 VRL 디자인 시스템으로 프로페셔널 발표자료를 자동 생성. '발표자료', '기획서', '제안서', '비즈덱', 'biz-deck', 'PPT 만들어줘' 트리거."
---

# Biz-Deck: VRL 스타일 비즈니스 프레젠테이션

사용자가 조사한 자료/메모/텍스트를 입력하면, VRL 디자인 시스템을 적용하여 프로페셔널 HTML 프레젠테이션으로 변환합니다.

## 핵심 목적

**사용자가 조사한 자료 → 그대로 VRL 디자인으로 PPT화**
- 내용을 수정/창작하지 않음
- 사용자 원본 텍스트를 디자인 시스템에 배치만 함
- 구조화가 필요하면 사용자에게 확인 후 진행

---

## 디자인 시스템: VRL Corporate

> 레퍼런스: "기업 AI 전환(AX) 전략" (VRL, 19페이지, 720x405)

### 캔버스
- 비율: **16:9** (720x405 기준, 실제 렌더링은 100vw × 100vh)
- 배경: `#fafbfc` (밝은 화이트-그레이)
- 다크 배경 슬라이드 (섹션 구분자): `#1a1a2e`

### 색상 팔레트
```css
:root {
  /* 배경 */
  --bg-light: #fafbfc;
  --bg-dark: #1a1a2e;
  --bg-card: #ffffff;
  --bg-card-alt: #f1f5f9;
  
  /* 메인 컬러 */
  --accent: #2563eb;           /* 파란색 — 섹션 넘버, 강조 */
  --accent-light: #3b82f6;
  --accent-bg: #eff6ff;        /* 파란 배경 (카드) */
  
  /* 보조 컬러 */
  --orange: #f97316;           /* 주의/강조 */
  --green: #10b981;            /* 긍정/성공 */
  --red: #ef4444;              /* 부정/실패 */
  
  /* 텍스트 */
  --text-primary: #0f172a;     /* 제목 — 거의 검정 */
  --text-body: #334155;        /* 본문 */
  --text-secondary: #64748b;   /* 보조/설명 */
  --text-muted: #94a3b8;       /* 흐린 텍스트 */
  --text-on-dark: #f1f5f9;     /* 다크 위 텍스트 */
  
  /* 구조 */
  --border: #e2e8f0;
  --shadow-sm: 0 1px 3px rgba(0,0,0,0.04);
  --shadow-md: 0 4px 16px rgba(0,0,0,0.06);
  --shadow-lg: 0 8px 32px rgba(0,0,0,0.08);
  --radius: 12px;
}
```

### 타이포그래피
```css
/* 폰트: Pretendard (CDN) + 시스템 폴백 */
@import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css');

:root {
  --font-main: 'Pretendard', -apple-system, BlinkMacSystemFont, system-ui, sans-serif;
  
  /* 크기 — 모두 clamp() */
  --size-section-num: clamp(3rem, 8vw, 6rem);      /* 섹션 넘버 01, 02 */
  --size-title: clamp(1.5rem, 3.5vw, 2.5rem);       /* 슬라이드 제목 */
  --size-subtitle: clamp(0.85rem, 1.8vw, 1.25rem);  /* 부제/설명 */
  --size-body: clamp(0.7rem, 1.4vw, 1rem);          /* 본문 */
  --size-small: clamp(0.6rem, 1vw, 0.85rem);        /* 작은 텍스트 */
  --size-label: clamp(0.55rem, 0.9vw, 0.75rem);     /* 라벨/캡션 */
  
  /* 두께 */
  --weight-bold: 700;
  --weight-semibold: 600;
  --weight-regular: 400;
}
```

### 레이아웃 구조 (VRL 패턴 6가지)

모든 슬라이드는 아래 6가지 중 하나를 따릅니다.

---

#### 패턴 A: 섹션 구분자 (Section Divider)

다크 배경. 섹션 번호 + 제목만. 새 파트 시작을 알림.

```
┌─────────────────────────────────────────────┐
│ (배경: --bg-dark)                            │
│                                              │
│     01                          ← 대형 넘버   │
│                                 (반투명 30%)  │
│     배경                        ← 섹션 제목   │
│                                 (굵은 흰색)   │
│                                              │
│                              VRL ──── 페이지  │
└─────────────────────────────────────────────┘
```

CSS 특징:
- 배경: `var(--bg-dark)`
- 섹션 넘버: `var(--size-section-num)`, `opacity: 0.3`, `var(--accent-light)`
- 제목: `var(--size-title)` × 1.5, `var(--text-on-dark)`, `font-weight: 700`
- 좌측 50% 영역에 텍스트 배치

---

#### 패턴 B: 제목 + 핵심 메시지 (Hero Statement)

밝은 배경. 큰 메시지 하나 전달. 좌측에 섹션 넘버+제목, 우측에 핵심 내용.

```
┌─────────────────────────────────────────────┐
│ 01  제목                     ← 좌상단 헤더    │
│                                              │
│                                              │
│          핵심 메시지 1줄        ← 중앙 또는    │
│          강조 텍스트 2줄            우측 배치   │
│                                              │
│                              VRL ──── 페이지  │
└─────────────────────────────────────────────┘
```

CSS 특징:
- 헤더: `var(--accent)` 넘버 + `var(--text-primary)` 제목, 좌상단
- 핵심 메시지: `var(--size-title)`, `font-weight: 700`, 우측 60%
- 부가 설명: `var(--size-subtitle)`, `var(--text-secondary)`

---

#### 패턴 C: 좌우 비교 (Split Comparison)

두 개 영역을 나란히. Before/After, 문제/해결, A vs B.

```
┌─────────────────────────────────────────────┐
│ 01  제목                                     │
│     부제                                     │
│ ┌───────────────────┐ ┌───────────────────┐  │
│ │ (음영 or 빨강톤)    │ │ (밝은 or 파랑톤)   │  │
│ │ 라벨              │ │ 라벨              │  │
│ │ · 항목 1          │ │ · 항목 1          │  │
│ │ · 항목 2          │ │ · 항목 2          │  │
│ │ · 항목 3          │ │ · 항목 3          │  │
│ └───────────────────┘ └───────────────────┘  │
│ 하단 핵심 메시지 (볼드)                        │
│                              VRL ──── 페이지  │
└─────────────────────────────────────────────┘
```

CSS 특징:
- 두 카드: `display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem;`
- 왼쪽 카드: `background: var(--bg-card-alt)`, 테두리 `var(--red)` or 무채색
- 오른쪽 카드: `background: var(--accent-bg)`, 테두리 `var(--accent)`
- 카드 내부: 라벨(볼드) + 항목 리스트(불릿 또는 번호)
- 하단: `background: var(--accent-bg)`, `padding: 0.8rem`, `border-left: 3px solid var(--accent)`

---

#### 패턴 D: 카드 그리드 (Card Grid)

2~4개 카드를 가로 배치. 카테고리, 유형, 단계 소개.

```
┌─────────────────────────────────────────────┐
│ 01  제목                                     │
│     부제                                     │
│ ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐     │
│ │ 아이콘│  │ 아이콘│  │ 아이콘│  │ 아이콘│     │
│ │ 제목  │  │ 제목  │  │ 제목  │  │ 제목  │     │
│ │ 설명  │  │ 설명  │  │ 설명  │  │ 설명  │     │
│ │ 상세  │  │ 상세  │  │ 상세  │  │ 상세  │     │
│ └──────┘  └──────┘  └──────┘  └──────┘     │
│                              VRL ──── 페이지  │
└─────────────────────────────────────────────┘
```

CSS 특징:
- `display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 200px), 1fr));`
- 각 카드: `background: var(--bg-card)`, `border-radius: var(--radius)`, `box-shadow: var(--shadow-sm)`
- 카드 상단: 아이콘/이모지 (큰 사이즈) 또는 번호 원형 (`var(--accent)` 배경)
- 카드 제목: `font-weight: 600`
- 카드 설명: `var(--text-secondary)`, `var(--size-small)`

---

#### 패턴 E: 프로세스 플로우 (Process Flow)

단계별 흐름. 화살표로 연결. 최대 5단계.

```
┌─────────────────────────────────────────────┐
│ 03  제목                                     │
│     부제                                     │
│                                              │
│  ①────→②────→③────→④────→⑤               │
│  제목    제목    제목    제목    제목            │
│  설명    설명    설명    설명    설명            │
│                                              │
│ 핵심 메시지 (하단 박스)                         │
│                              VRL ──── 페이지  │
└─────────────────────────────────────────────┘
```

CSS 특징:
- `display: flex; align-items: flex-start; gap: 0;`
- 각 단계: 원형 넘버(`var(--accent)` 배경 + 흰 텍스트) + 제목 + 설명
- 화살표: CSS `::after` 또는 별도 `→` 요소 (색: `var(--text-muted)`)
- 하단 핵심 박스: `border-left: 3px solid var(--accent)`, 배경 `var(--accent-bg)`

---

#### 패턴 F: 결론 수식 (Conclusion Formula)

A + B + C = 결론. 마지막 슬라이드에 사용.

```
┌─────────────────────────────────────────────┐
│ 핵심 결론 | CONCLUSION                       │
│                                              │
│     요소 A  설명                              │
│              +                               │
│     요소 B  설명                              │
│              +                               │
│     요소 C  설명                              │
│              =                               │
│     ★ 최종 결론 (큰 텍스트)                    │
│                              VRL ──── 페이지  │
└─────────────────────────────────────────────┘
```

CSS 특징:
- 각 요소: 좌측 파란 블록(제목) + 우측 회색 텍스트(설명)
- `+` 기호: `var(--accent)`, 크게, 중앙 배치
- `=` 기호: `var(--accent)`, 더 크게
- 최종 결론: `var(--size-title)`, `font-weight: 800`, `var(--accent)`

---

### 공통 요소

#### 슬라이드 헤더 (모든 콘텐츠 슬라이드)
```
좌상단: [섹션번호]  [슬라이드 제목]
         (파랑)     (검정 볼드)
바로 아래: [부제/설명] (회색, 작은 크기)
```

#### 슬라이드 푸터 (모든 슬라이드)
```
좌하단: [브랜드명]
우하단: [페이지 번호]
색상: var(--text-muted)
크기: var(--size-label)
```

#### 하단 핵심 메시지 박스
```
배경: var(--accent-bg)
좌측 보더: 3px solid var(--accent)
패딩: 0.6rem 1rem
라벨: "핵심" (볼드, 파랑)
내용: (본문 크기, 진한 텍스트)
```

---

## 워크플로우

### Phase 1: 자료 수집

사용자에게 질문:

1. **자료**: "발표할 내용/자료를 공유해주세요. 텍스트, 메모, PDF 아무거나 됩니다."
2. **브랜드**: "발표자 또는 회사 이름은? (슬라이드 하단에 표시됩니다)"
3. **슬라이드 수**: "대략 몇 장 정도? (15~25장 추천)"

**핵심 규칙: 사용자가 준 내용을 수정하지 않는다. 디자인만 입힌다.**

### Phase 2: 구조 매핑

1. 사용자 자료에서 **섹션(파트)** 구분 (보통 3~5개)
2. 각 섹션 안에서 **슬라이드 단위** 분할
3. 각 슬라이드에 **패턴(A~F)** 매핑:

| 내용 유형 | 패턴 |
|---|---|
| 새 파트 시작 | A (섹션 구분자) |
| 핵심 메시지 1개 | B (Hero Statement) |
| A vs B 비교 | C (좌우 비교) |
| 카테고리/유형 나열 | D (카드 그리드) |
| 단계별 프로세스 | E (프로세스 플로우) |
| 최종 결론/요약 | F (결론 수식) |

4. 사용자에게 구조 확인: "이렇게 나눠볼까요? [구조 표]"

### Phase 3: HTML 생성

1. **viewport-base.css 읽기**: `~/.claude/skills/frontend-slides/viewport-base.css` 전체 인라인 포함
2. **VRL 색상/폰트** 적용
3. **패턴별 HTML 생성**
4. **네비게이션 JS** 포함

#### 필수 포함 JS:
```javascript
// 키보드: ←→, 스페이스, Home, End, F(전체화면)
// 모바일: 터치 스와이프 (deltaX > 50px)
// 마우스 휠: 디바운스 800ms
// 프로그레스바: 하단 고정
// 슬라이드 번호: 우하단 (현재/전체)
```

### Phase 4: 검증 체크리스트

- [ ] 모든 슬라이드 100vh, overflow: hidden
- [ ] 모든 폰트 clamp() 사용
- [ ] 1슬라이드 = 1메시지 (밀도 초과 → 분할)
- [ ] 패턴 A~F 중 하나에 해당
- [ ] 사용자 원본 텍스트 변형 없음
- [ ] 섹션 넘버링 일관성
- [ ] 모바일 반응형 (600px 이하 → 단일 컬럼)
- [ ] 브랜드명 + 페이지 번호 모든 슬라이드

---

## 애니메이션 (비즈니스 톤 — 절제)

```css
/* 슬라이드 전환: 부드러운 fade */
.slide { transition: opacity 0.4s ease; }

/* 요소 등장: 아래에서 올라옴 */
.reveal { 
  opacity: 0; transform: translateY(20px);
  transition: all 0.5s ease;
}
.reveal.active { opacity: 1; transform: translateY(0); }

/* 카운트업 (숫자 슬라이드) */
/* JS: requestAnimationFrame으로 0→목표값, easeOutCubic, 1.5초 */

/* 체크리스트 순차 등장 */
.check-item { opacity: 0; transform: translateX(-10px); }
.check-item:nth-child(1) { transition-delay: 0.3s; }
.check-item:nth-child(2) { transition-delay: 0.6s; }
/* ... */

/* 카드 hover (데스크톱) */
.card:hover { transform: translateY(-4px); box-shadow: var(--shadow-lg); }
```

**원칙: 과하지 않게. 비즈니스 프레젠테이션은 신뢰감이 우선.**

---

## 슬라이드 밀도 제한 (절대 규칙)

| 유형 | 최대 |
|---|---|
| 섹션 구분자 (A) | 넘버 + 제목 + 부제 |
| Hero (B) | 제목 + 핵심 2줄 + 부가 1줄 |
| 비교 (C) | 제목 + 카드 2개 (각 4항목) + 하단 1줄 |
| 그리드 (D) | 제목 + 카드 최대 4개 |
| 프로세스 (E) | 제목 + 단계 최대 5개 + 하단 1줄 |
| 결론 (F) | 요소 3개 + 결론 1줄 |

**초과 → 자동 분할. 절대 욱여넣지 않음.**

---

## 참조 파일 (생성 시 반드시 읽기)

1. `~/.claude/skills/frontend-slides/viewport-base.css` → 전체 인라인 포함
2. `~/.claude/skills/frontend-slides/animation-patterns.md` → 애니메이션 참고 (필요 시)

---

## 예시 프롬프트

- "이 자료로 발표자료 만들어줘" (텍스트/PDF 첨부)
- "기업 AI 전환 전략 발표자료 20장"
- "이 메모를 비즈니스 PPT로"
- "컨설팅 제안서 프레젠테이션"
- "이 조사 내용을 VRL 스타일 발표자료로"
