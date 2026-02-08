---
layout: default
title: 바이브코더 생존 가이드
---

# 바이브코더 생존 가이드: AI 시대에 살아남는 개발 기초체력

> "일단 돌아가면 되지" — 더 이상 통하지 않는 이유와, 그래도 바이브코딩을 포기 못하는 당신을 위한 최소한의 무기들

---

## 바이브코딩이란?

Andrej Karpathy가 2025년에 만든 용어다. AI에게 "이거 만들어줘"라고 던지고, 나온 코드가 돌아가면 그대로 쓰는 코딩 방식. 코드를 이해하지 않아도 제품이 나온다.

**문제는 규모다.** 유저 10명일 때 돌아가던 코드가 10만 명이 되면 터진다. AI가 만든 코드를 AI가 수정하는데, 구조가 엉망이면 AI조차 수정할 수 없는 스파게티가 된다.

이 글은 바이브코더가 **"최소한 이것만은 알아야 한다"**는 것들을 정리한 것이다. 전공 수업 수준의 깊이는 필요 없다. 실무에서 진짜 쓰는 것만, 바이브코더의 언어로 설명한다.

---

## 목차

1. [클린 아키텍처 — 코드를 어디에 놓을 것인가](#1-클린-아키텍처--코드를-어디에-놓을-것인가)
2. [자료구조 — 데이터를 어떤 그릇에 담을 것인가](#2-자료구조--데이터를-어떤-그릇에-담을-것인가)
3. [알고리즘 — 문제를 어떤 순서로 풀 것인가](#3-알고리즘--문제를-어떤-순서로-풀-것인가)
4. [디자인 패턴 — 반복되는 문제의 검증된 해법](#4-디자인-패턴--반복되는-문제의-검증된-해법)
5. [AI Agent 시대의 코드 설계](#5-ai-agent-시대의-코드-설계--패턴을-agent가-써먹게-하려면)
6. [컨텍스트 관리 — AI가 규칙을 잊지 않게 하는 법](#6-컨텍스트-관리--ai가-규칙을-잊지-않게-하는-법)

---

## 1. 클린 아키텍처 — 코드를 어디에 놓을 것인가

### 바이브코더의 코드

```typescript
function PostPage() {
  const supabase = createClient()
  const { data } = await supabase.from('posts').select('*')  // DB 직접 호출
  const filtered = data.filter(p => p.status === 'published') // 비즈니스 로직
  return <div>{filtered.map(p => <Card>{p.title}</Card>)}</div> // UI
}
```

하나의 컴포넌트 안에 DB 호출, 필터링, 렌더링이 전부 들어있다. 유저 10명일 때는 문제없다. 하지만 이런 파일이 100개 생기면? DB를 바꾸는 순간 100곳을 수정해야 한다.

### 핵심 원칙 3가지

**원칙 1: 관심사 분리 — "한 파일은 한 가지 일만"**

```
services/posts.ts    → DB 호출 (데이터를 가져오는 법)
hooks/usePosts.ts    → 캐싱/상태관리 (언제, 어떻게 가져올지)
components/PostList  → 렌더링 (화면에 어떻게 보일지)
```

요리할 때 재료 손질, 조리, 플레이팅을 한 도마에서 하면 난장판이다. 각자 공간을 줘야 한다.

**원칙 2: 의존성 규칙 — "안쪽은 바깥쪽을 모른다"**

```
UI (컴포넌트) → hooks → services → DB
     ←←←← 이 방향은 금지 ←←←←
```

| 레이어 | 알아도 되는 것 | 절대 몰라야 하는 것 |
|--------|--------------|-------------------|
| `services/` | Supabase, 타입 | React, Next.js, 쿠키 |
| `hooks/` | services, React Query | Supabase 직접 호출 |
| `components/` | hooks, props | Supabase, SQL |

요리사(service)는 레시피만 안다. 손님이 포크로 먹든 젓가락으로 먹든(React든 React Native든) 상관없다.

**원칙 3: 계약 기반 — "함수의 입출력이 약속"**

```typescript
export async function getPosts(supabase: SupabaseClient): Promise<Post[]> {
  const { data } = await supabase.from('posts').select('*')
  return data ?? []
}
```

안에서 뭘 하든 상관없다. SupabaseClient를 받고 Post[]를 리턴한다는 **계약만 지키면** 호출하는 쪽은 수정할 필요가 없다.

### 실전 비교

| 상황 | 바이브코딩 | 클린 아키텍처 |
|------|-----------|-------------|
| DB 변경 | 100개 파일 수정 | services/ 폴더만 수정 |
| 모바일 앱 추가 | 처음부터 다시 작성 | services/ 그대로 복사 |
| 버그 찾기 | "어디서 DB 호출하지?" | services/posts.ts 열면 끝 |
| 테스트 작성 | 컴포넌트 통째로 mock | 서비스 함수만 단위 테스트 |

### 최소 규칙 4가지

이것만 지켜도 아키텍처의 50%는 된다:

1. **`supabase.from()`은 `services/` 안에서만**
2. **컴포넌트에 `fetch()` 대신 React Query 훅**
3. **타입은 `types/` 폴더에 — `any` 금지**
4. **서비스에 프레임워크 import 금지** (`cookies()`, `headers()` 등)

---

## 2. 자료구조 — 데이터를 어떤 그릇에 담을 것인가

자료구조 = **데이터를 어떤 그릇에 담느냐**. 그릇을 잘못 고르면 성능이 100배 차이 난다.

### Array — 가장 기본

```typescript
const users = ['김철수', '이영희', '박민수']
users[0]       // O(1) 즉시
users.push()   // O(1) 끝에 추가
users.find()   // O(n) 처음부터 끝까지 훑음
```

순서가 중요할 때, 목록 렌더링할 때 사용한다. 대부분의 경우 이것으로 시작한다.

### Map / Object — ID로 빠르게 찾기

```typescript
const userById = new Map(users.map(u => [u.id, u]))
userById.get('abc123')  // O(1) 즉시!
```

**이것이 가장 중요한 최적화다:**

```typescript
// ❌ O(n) × 반복횟수 = 느림
comments.map(c => {
  const post = posts.find(p => p.id === c.postId)  // 매번 전체 검색
})

// ✅ O(1) × 반복횟수 = 빠름
const postMap = new Map(posts.map(p => [p.id, p]))
comments.map(c => {
  const post = postMap.get(c.postId)  // 즉시 찾음
})
```

### Set — 중복 없는 집합

```typescript
// ❌ O(n²)
const unique = arr.filter((item, i) => arr.indexOf(item) === i)

// ✅ O(n)
const unique = [...new Set(arr)]
```

### Stack과 Queue

```
Stack (LIFO): Undo/Redo, 브라우저 뒤로가기
  push()로 넣고 pop()으로 꺼냄 — 마지막에 넣은 게 먼저 나옴

Queue (FIFO): 알림 처리, 작업 대기열
  push()로 넣고 shift()로 꺼냄 — 먼저 넣은 게 먼저 나옴
```

### Tree — 계층 구조

댓글의 대댓글, 카테고리 계층, 파일 탐색기. 재귀로 순회한다.

```typescript
interface Comment {
  id: string
  text: string
  children: Comment[]  // ← 트리!
}
```

### 선택 가이드

| 상황 | 자료구조 | 이유 |
|------|---------|------|
| 목록 렌더링 | Array | 순서 유지, map 가능 |
| ID로 빠르게 찾기 | Map | O(1) 조회 |
| 중복 체크 | Set | has()가 O(1) |
| Undo/Redo | Stack | LIFO 패턴 |
| 작업 대기열 | Queue | FIFO 패턴 |
| 대댓글, 카테고리 | Tree | 계층 구조 |

---

## 3. 알고리즘 — 문제를 어떤 순서로 풀 것인가

### 정렬의 함정

```typescript
[10, 9, 2, 100].sort()
// 결과: [10, 100, 2, 9] ← 문자열 기준!

[10, 9, 2, 100].sort((a, b) => a - b)
// 결과: [2, 9, 10, 100] ← 숫자 기준
```

다중 조건 정렬:
```typescript
posts.sort((a, b) =>
  b.likes - a.likes ||  // 먼저 인기순
  new Date(b.createdAt).getTime() - new Date(a.createdAt).getTime()  // 같으면 최신순
)
```

규칙: 정렬은 직접 구현하지 마라. **`sort()` + 비교함수**가 정답이다.

### 검색: 선형 vs 이진

```
100만 개 데이터에서 검색:
  선형 (find): 최대 1,000,000번 확인
  이진 (정렬된 데이터): 최대 20번 확인
```

이진 검색은 정렬된 데이터에서 반씩 잘라가며 찾는다. 직접 구현할 일은 드물지만, **"데이터가 정렬되어 있으면 검색이 엄청 빨라진다"**는 직감은 필수다.

### 해싱 — Map과 Set이 빠른 이유

```typescript
// 실전: 태그 빈도수 카운팅
const tagCount = new Map<string, number>()
posts.forEach(post => {
  post.tags.forEach(tag => {
    tagCount.set(tag, (tagCount.get(tag) ?? 0) + 1)
  })
})
```

### 디바운스 & 스로틀 — 웹 개발 필수

```typescript
// 디바운스: 입력 멈추면 실행 (검색창)
const debouncedSearch = debounce(searchAPI, 300)
// 타이핑: ㅎ → 하 → 한 → 한글 (300ms 멈춤) → API 호출 1번!

// 스로틀: N초에 한 번만 (스크롤)
window.addEventListener('scroll', throttle(handleScroll, 200))
// 초당 60번 발생 → 200ms마다 1번만 처리
```

| 디바운스 | 스로틀 |
|---------|--------|
| 마지막 이벤트 후 실행 | 일정 간격으로 실행 |
| 검색 입력, 리사이즈 | 스크롤, 마우스 이동 |

### 메모이제이션 — 한 번 계산한 건 기억

```typescript
// React에서의 메모이제이션
const expensive = useMemo(() => {
  return posts.filter(p => p.likes > 100).sort((a, b) => b.likes - a.likes)
}, [posts])  // posts가 바뀔 때만 재계산
```

### 성능 직감

```
n = 데이터 개수

n ≤ 100       → 뭘 해도 됨
n ≤ 1,000     → O(n²)까지 괜찮음
n ≤ 10,000    → O(n²)이면 슬슬 느려짐
n ≤ 100,000   → O(n log n)까지만
n ≤ 1,000,000 → O(n)이나 O(log n)만 가능
```

### 치트시트

```
"목록 정렬해야 해"         → sort() + 비교함수
"뭔가 찾아야 해"           → 적으면 find, 많으면 Map
"중복 제거"                → new Set(arr)
"빈도수 세기"              → Map으로 카운팅
"입력마다 API 호출됨"      → 디바운스
"스크롤 이벤트 폭주"       → 스로틀
"같은 계산 반복"           → useMemo
"이중 for문인데 느림"      → Map/Set으로 O(n)으로
```

---

## 4. 디자인 패턴 — 반복되는 문제의 검증된 해법

GoF 23개를 다 알 필요 없다. 웹 개발에서 **진짜 쓰는 10가지**만 정리한다.

### Singleton — 딱 하나만 존재

```typescript
let instance: SupabaseClient | null = null

export function getSupabase() {
  if (!instance) instance = createClient(url, key)
  return instance
}
```

DB 연결, Stripe 클라이언트처럼 비싼 리소스는 한 번만 만든다.

### Observer — 구독하면 알려줌

이미 매일 쓰고 있다:
- `useState` — 값 변경 시 리렌더링
- `addEventListener` — 이벤트 구독
- Supabase Realtime — DB 변경 구독
- React Query — 서버 상태 구독 + 자동 refetch

### Strategy — 같은 일, 다른 방법

```typescript
// ❌ if-else 지옥
if (sortBy === 'latest') { ... }
else if (sortBy === 'popular') { ... }
else if (sortBy === 'comments') { ... }

// ✅ 전략을 갈아끼움
const sortStrategies = {
  latest:  (a, b) => b.createdAt - a.createdAt,
  popular: (a, b) => b.likes - a.likes,
  comments:(a, b) => b.commentCount - a.commentCount,
}

posts.sort(sortStrategies[sortBy])
```

정렬, 결제 수단, 인증 방식 등 **방법이 여러 개**일 때 사용한다. 새 방법 추가 = 객체에 한 줄 추가. 기존 코드 수정 없음.

### Factory — 타입에 따라 다른 것을 생성

```typescript
const notificationComponents = {
  like:    LikeNotification,
  comment: CommentNotification,
  follow:  FollowNotification,
}

function NotificationItem({ n }) {
  const Component = notificationComponents[n.type] ?? DefaultNotification
  return <Component notification={n} />
}
```

### Adapter — 외부 데이터 변환기

```typescript
// 카카오 로그인 응답 → 우리 앱 타입
function fromKakaoUser(kakao: KakaoUser): AppUser {
  return {
    name: kakao.kakao_account.profile.nickname,
    email: kakao.kakao_account.email,
    avatar: kakao.kakao_account.profile.thumbnail_image_url,
  }
}
```

외부 API가 바뀌어도 어댑터만 수정하면 된다. 컴포넌트는 항상 AppUser만 본다.

### Decorator — 기존 기능에 살 붙이기

```typescript
// 재시도 데코레이터
const robustFetch = withLogging(withRetry(fetchData))
```

### Middleware — 중간에서 가로채기

```typescript
// 인증 → 속도제한 → 실제 로직
export const POST = withAuth(withRateLimit(async (req) => {
  return apiSuccess(result)
}))
```

### Composition — 상속 대신 조합

```typescript
// ❌ 상속 체인
class LargePrimaryIconButton extends LargePrimaryButton { }

// ✅ 조합
<Button variant="primary" size="lg" icon="star">클릭</Button>
```

React에서는 상속을 쓰지 않는다. **Props + Hooks + 합성**이 정답이다.

### State Machine — 상태 전이를 명확하게

```typescript
// ❌ boolean 지옥
const [isLoading, setIsLoading] = useState(false)
const [isError, setIsError] = useState(false)
const [isSuccess, setIsSuccess] = useState(false)
// isLoading이면서 isError? 불가능한 상태 발생!

// ✅ 하나의 상태값
type State = 'idle' | 'submitting' | 'success' | 'error'
const [state, setState] = useState<State>('idle')
```

### Builder — 복잡한 객체를 단계별로

이미 쓰고 있다:

```typescript
supabase
  .from('posts')
  .select('id, title')
  .eq('status', 'published')
  .order('created_at', { ascending: false })
  .limit(20)
```

### 5줄 요약

1. **if-else가 5개 넘으면** → Strategy나 Factory
2. **같은 코드가 3곳이면** → 함수로 추출
3. **클래스 상속 쓰고 싶으면** → Composition 먼저
4. **boolean 3개 이상이면** → State Machine
5. **외부 API 데이터 직접 쓰면** → Adapter로 변환

---

## 5. AI Agent 시대의 코드 설계 — 패턴을 Agent가 써먹게 하려면

여기서부터가 이 글의 진짜 본론이다. 위의 1~4는 사람을 위한 지식이었다면, 5장은 **AI Agent가 그 지식을 활용하게 만드는 설계**에 관한 것이다.

### AI Agent는 코드를 다르게 읽는다

```
사람:     경험 + 직감 + 문맥 파악 → "이 프로젝트는 이런 스타일이구나"
AI Agent: 파일 탐색 + 패턴 매칭 + 명시적 규칙 → "규칙에 따라 여기에 이렇게"
```

핵심 전환: **암묵지(implicit knowledge)를 형식지(explicit knowledge)로** 바꿔야 한다.

### 전략 1: Registry 패턴 — AI가 발견할 수 있는 지도

AI Agent의 가장 큰 약점: **"이 프로젝트에서 어디에 뭘 추가해야 하지?"**

```typescript
// ❌ 흩어진 패턴 — Agent가 4곳을 찾아야 함
src/components/notifications/LikeNotification.tsx
src/lib/services/notifications.ts  // switch문 안에 분기
src/types/notification.ts
src/i18n/messages/ko.json

// ✅ 중앙 레지스트리 — Agent가 이 파일 하나만 보면 전체 파악
export const notificationRegistry = {
  like: {
    component: LikeNotification,
    icon: 'heart',
    i18nKey: 'notification.like',
    handler: handleLikeNotification,
  },
  comment: {
    component: CommentNotification,
    icon: 'message',
    i18nKey: 'notification.comment',
    handler: handleCommentNotification,
  },
} as const satisfies Record<string, NotificationConfig>
```

**효과**: "알림 추가해줘" → 레지스트리 1개 + 컴포넌트 1개만 수정. 놓치는 곳이 없다.

### 전략 2: Convention File — AI를 위한 설명서

CLAUDE.md(또는 프로젝트 규칙 파일)에 패턴 규칙을 명시적으로 적는다:

```markdown
## 새 API 엔드포인트 추가 시
1. src/lib/services/{도메인}.ts — 서비스 함수
2. src/app/api/{도메인}/route.ts — API 라우트
3. src/lib/queries/{도메인}.ts — React Query 훅
4. src/types/{도메인}.ts — 타입 정의
5. src/i18n/messages/ — 번역 키

참고 구현: src/lib/services/posts.ts
```

AI Agent는 "참고 파일"이 있으면 패턴을 정확히 복제할 수 있다.

### 전략 3: Record + satisfies — AI가 가장 잘 다루는 패턴

```typescript
export const sortStrategies = {
  latest:  { label: 'Latest', compareFn: (a, b) => b.createdAt - a.createdAt },
  popular: { label: 'Popular', compareFn: (a, b) => b.likes - a.likes },
} as const satisfies Record<string, SortConfig>
```

왜 AI-Friendly한가:
- 한 파일에 모여있어 **컨텍스트 윈도우 절약**
- `satisfies`로 **빠진 항목을 TypeScript가 에러로 잡음**
- 기존 항목 **복사 → 수정**이라는 단순한 작업

### 전략 4: Contract-First — 인터페이스가 곧 명세서

```typescript
export interface FeatureContract<T, CreateInput, UpdateInput> {
  service: {
    getAll:  (supabase: SupabaseClient) => Promise<T[]>
    getById: (supabase: SupabaseClient, id: string) => Promise<T | null>
    create:  (supabase: SupabaseClient, input: CreateInput) => Promise<T>
    update:  (supabase: SupabaseClient, id: string, input: UpdateInput) => Promise<T>
    delete:  (supabase: SupabaseClient, id: string) => Promise<void>
  }
}
```

AI Agent에게 "게시판 기능 만들어줘" → Contract 보고 구현. 빠뜨리는 메서드 없음.

### 전략 5: 검증 안전망 — 규칙을 못 읽어도 잡아냄

```
Agent가 코드 작성
  → 아키텍처 스캐너 (위반 체크)
  → TypeScript (타입 에러)
  → ESLint (코드 스타일)
  → 테스트 (동작 검증)
  → 위반 발견 시 Agent가 자동 수정
```

사람도 코딩 컨벤션 100페이지를 외울 수 없어서 ESLint를 쓴다. AI Agent도 마찬가지다.

### AI-Agent-Optimized 설계의 3대 원칙

```
1. 발견 가능성 (Discoverability)
   → Registry, Index 파일, 명시적 진입점

2. 복제 가능성 (Replicability)
   → "이거 보고 따라 만들어"가 가능한 참조 구현

3. 검증 가능성 (Verifiability)
   → TypeScript + CI 스캐너로 자동 차단
```

---

## 6. 컨텍스트 관리 — AI가 규칙을 잊지 않게 하는 법

5장의 전략을 실행하려면 규칙 파일에 규칙을 적어야 한다. 그런데 규칙이 많아지면 **AI가 중간 규칙을 빠뜨린다.**

### Lost in the Middle 문제

LLM은 긴 입력을 처리할 때 **앞부분과 끝부분에 집중하고 중간을 놓치는** 경향이 있다.

```
시스템 프롬프트 위치별 주의력:

[앞부분] ████████████ 높음
[중간]   ████░░░░░░░░ 낮음 ← 규칙이 여기 있으면 무시됨
[끝부분] █████████░░░ 보통
```

글로벌 규칙 파일이 600줄이 되면, 중간에 있는 규칙의 준수율은 체감상 50% 이하로 떨어진다.

### 해결 1: 계층적 규칙 파일

```
~/.claude/CLAUDE.md                    ← 전역: 에이전트 설정만
~/project/CLAUDE.md                    ← 프로젝트: 핵심 원칙 3가지만
~/project/src/lib/services/CLAUDE.md   ← 폴더별: 해당 영역 규칙만
~/project/src/components/CLAUDE.md     ← 폴더별: 해당 영역 규칙만
```

AI Agent가 `services/` 안에서 작업하면 `services/CLAUDE.md`가 자동 로딩된다. 전역에 모든 규칙을 넣을 필요가 없다.

### 해결 2: 글로벌은 "목차"로

```markdown
# Project Rules

## 3대 원칙 (이것만 기억)
1. supabase.from()은 services/ 안에서만
2. 컴포넌트에서 fetch() 금지 → React Query
3. 모든 UI 문자열은 i18n

## 상세 규칙
→ 서비스: src/lib/services/CLAUDE.md
→ 컴포넌트: src/components/CLAUDE.md
→ 새 기능 추가: docs/NEW_FEATURE_CHECKLIST.md
```

시스템 프롬프트가 짧으면 핵심 규칙의 주의력이 올라간다.

### 해결 3: Just-In-Time 규칙 주입

파일 편집 시점에 관련 규칙만 hook으로 주입하는 방법이다:

```javascript
// Hook: 파일 경로에 따라 관련 규칙 3줄만 출력
if (filePath.includes('services/')) {
  console.log('[RULE] 첫 번째 인자는 SupabaseClient, Next.js import 금지')
} else if (filePath.includes('components/')) {
  console.log('[RULE] supabase.from() 금지, useTranslations()로 i18n')
}
```

600줄을 미리 로딩하는 대신, **수정 시점에 3줄만 주입**. 가장 최근 컨텍스트라 주의력이 높다.

### 해결 4: 검증으로 보완

```
기억에 의존하지 말고 자동 검증에 의존해라.

사람: 컨벤션 100페이지 못 외움 → ESLint가 잡아줌
AI:   규칙 600줄 못 기억함    → 스캐너가 잡아줌
```

### 컨텍스트 관리 공식

```
규칙 준수율 ∝ 1 / (규칙 수 × 규칙 깊이)
```

규칙을 줄이고, 얕게 만들고, 자동 검증으로 보완하는 것이 정답이다.

---

## 마치며

바이브코딩은 나쁜 것이 아니다. AI 시대에 프로토타이핑 속도를 극대화하는 합리적인 방법이다.

다만 **기초체력 없는 바이브코딩**은 기술 부채의 시한폭탄이다.

이 글에서 다룬 내용을 한 문장씩으로 줄이면:

| 주제 | 한 문장 |
|------|--------|
| 클린 아키텍처 | DB 호출은 services에, UI는 components에 |
| 자료구조 | find() 반복이면 Map으로 바꿔라 |
| 알고리즘 | sort()에 비교함수, 이벤트엔 디바운스 |
| 디자인 패턴 | if-else 5개 넘으면 Strategy로 바꿔라 |
| AI Agent 설계 | Registry + 참조구현 + 자동검증 |
| 컨텍스트 관리 | 규칙은 짧게, 검증은 자동으로 |

AI가 코드를 대신 짜주는 시대다. 하지만 **"어디에 무엇을 왜 놓아야 하는지"**를 아는 사람만이 AI를 제대로 부릴 수 있다. 바이브코딩의 속도와 기초체력의 방향성. 둘 다 가진 개발자가 이 시대의 승자다.

---

*이 글은 실제 프로덕션 프로젝트(Next.js 15 + Supabase + TypeScript)를 AI Agent와 함께 개발하면서 얻은 경험을 바탕으로 작성되었습니다.*
