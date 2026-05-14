# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 목적

React 19 + TypeScript + Vite 기반 노트 앱 **실습 프로젝트**. 강의용 코드베이스로, 기능을 점진적으로 추가하는 방식으로 진행된다. (예: `tags` 필드는 아직 미구현 — `src/types/note.ts` 주석 참고)

## 개발 명령어

```bash
npm run dev        # 프론트(5173) + JSON Server(3001) 동시 실행
npm run server     # JSON Server만 단독 실행
npm run build      # tsc + vite build
npm run lint       # ESLint (--fix 포함)
npm run format     # Prettier
npm test           # Vitest 단발 실행
npm run test:watch # Vitest 감시 모드
```

- 앱: http://localhost:5173
- API: http://localhost:3001/notes

## 아키텍처

```
src/
├── api/notes.ts          # fetch 래퍼 (CRUD) — 모든 HTTP 호출 집중
├── context/NotesContext.tsx  # 전역 상태 + API 호출 오케스트레이션
├── components/           # UI만 담당, 상태는 useNotes()로 주입
│   ├── Layout.tsx        # sidebar / main 슬롯 레이아웃
│   ├── NoteList.tsx      # 노트 목록 + 삭제
│   ├── NoteEditor.tsx    # 생성/편집 폼
│   └── NoteItem.tsx      # 개별 노트 행
└── types/note.ts         # Note 인터페이스 단일 정의
```

**데이터 흐름**: `api/` → `NotesContext` (낙관적 업데이트) → 컴포넌트  
컴포넌트는 직접 fetch하지 않고 `useNotes()` 훅만 사용한다.

**선택 상태**: `App.tsx`가 `selectedNoteId` / `isCreating`을 관리하고 `NoteList` ↔ `NoteEditor`에 prop으로 전달한다.

## 구현 패턴

### 컴포넌트
- **named export** 사용 (`export function ComponentName`). `default export`는 `App.tsx`만 예외.
- Props 인터페이스는 컴포넌트 파일 내부에 정의: `interface {ComponentName}Props { ... }`
- `loading` / `error` 상태는 early return으로 처리 후 정상 렌더 작성.

### 상태관리
- **전역(서버) 상태**: `NotesContext` — `useState` + API 호출 오케스트레이션. 외부 라이브러리 없음.
- **쓰기 후 동기화**: API 성공 응답값으로 `setNotes` 직접 갱신 (낙관적 업데이트 아님 — 서버 응답 후 반영).
- **UI 선택 상태** (`selectedNoteId`, `isCreating`): `App.tsx`가 소유하고 `NoteList` / `NoteEditor`에 prop으로 전달.
- 에러 처리 분리: **읽기 오류**는 Context가 `error` state로 관리, **쓰기 오류**는 호출 컴포넌트에서 `try/catch`로 처리.

### API 호출
- `src/api/notes.ts`에 모든 `fetch` 집중. 컴포넌트나 Context가 직접 `fetch`하지 않음.
- 각 함수는 실패 시 `throw new Error('...')`, 반환 타입 명시 (`Promise<Note>`, `Promise<void>` 등).
- `createdAt` / `updatedAt` 타임스탬프는 **클라이언트**에서 `new Date().toISOString()`으로 생성 (json-server 자동 생성 아님).

### 네이밍
| 대상 | 규칙 | 예시 |
|------|------|------|
| 컴포넌트 파일·함수 | PascalCase | `NoteItem`, `NoteEditor` |
| 훅 | `use` prefix | `useNotes` |
| API 함수 | `동사 + 명사` | `fetchNotes`, `createNote`, `deleteNote` |
| Context 액션 | `동사 + 명사` | `createNote`, `updateNote`, `deleteNote` |
| 콜백 prop | `on` prefix | `onSelect`, `onDelete`, `onDone` |
| 일반 파일 | camelCase | `notes.ts`, `note.ts` |

---

> **일관성 불일치 (주의)**
>
> - **에러 처리 위치 비대칭**: 초기 fetch 에러는 Context의 `error` state로 흘러가지만, `createNote`/`updateNote`/`deleteNote`의 실패는 Context를 거치지 않고 컴포넌트 레벨 `console.error`로만 처리됨. 쓰기 실패가 UI에 표시되지 않음.

---

## 데이터 저장소

`db.json` — json-server가 REST API로 노출. `id`는 문자열(자동 생성).  
`Note` 타입: `id`, `title`, `content`, `createdAt`, `updatedAt` (ISO 8601).

## 테스트 설정

- 프레임워크: Vitest + Testing Library
- 환경: jsdom (`vite.config.ts` > `test.environment`)
- 셋업 파일: `src/test-setup.ts` (`@testing-library/jest-dom` 임포트)

## 스타일

Tailwind CSS v4 (Vite 플러그인 방식). CSS 변수로 `--foreground`, `--muted-foreground`, `--card`, `--border`, `--muted` 등 토큰 사용.
