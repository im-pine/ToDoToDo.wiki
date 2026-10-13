본 프로젝트는 Next.js 기반의 풀스택 웹 애플리케이션으로,
프론트엔드와 백엔드를 단일 코드베이스에서 구성한 ToDo 서비스입니다.

포트폴리오 목적의 프로젝트로,
기능의 복잡도보다는 Core(로직)와 UI(표현)를 분리한 코드 구조를 보여주는 데 중점을 두었습니다.

[ToDoToDo 사이트](https://todo.im-pine.com/)

## ✍️ 작업 범위

작업 구간에 따라 직접 개발한 부분과 Claude Code(AI)를 활용해 구현한 부분이 나뉩니다.

구간 | 내용 | 담당
-- | -- | --
2026-01-02 ~ 2026-01-07 | 초기 설계·구조, Todo CRUD API/Core(`_core.tsx`)/UI, Prisma 스키마·마이그레이션, 단위 테스트, 이 Wiki의 초기 설계 문서 | 본인 (AI 미사용)
2026-09-21 | 카카오 로그인·로그아웃·세션 처리, 비회원 로컬 저장 → 로그인 시 서버 동기화, 서브태스크(Depth 중첩), 추가 UI 컴포넌트(카드·배지·진행도·모달·폼) | Claude Code

- 2026-01-08 ~ 2026-09-20 사이에는 저장소에 커밋이 없습니다.
- 9월 21일 작업은 Figma Make로 생성한 디자인과 필요한 폴더·컴포넌트 구조(이 Wiki의 FrontEnd‐Components 문서)를 본인이 지정하고, 그 위의 구현은 Claude Code가 진행했습니다.

***


# 🖥️ FrontEnd

- 🎨 [Colors](https://github.com/im-pine/ToDoToDo/wiki/FrontEnd%E2%80%90Colors)
- ✏️ [Design](https://github.com/im-pine/ToDoToDo/wiki/FrontEnd%E2%80%90Design)
- 🧩 [Components](https://github.com/im-pine/ToDoToDo/wiki/FrontEnd%E2%80%90Components)
  - [ToDo](https://github.com/im-pine/ToDoToDo/wiki/FrontEnd%E2%80%90Components#-todo)
  - [TodoModal](https://github.com/im-pine/ToDoToDo/wiki/FrontEnd%E2%80%90Components#-todomodal)
  - [TodoForm](https://github.com/im-pine/ToDoToDo/wiki/FrontEnd%E2%80%90Components#-todoform)

# ⚙️ BackEnd

- 🗃️ [Data](https://github.com/im-pine/ToDoToDo/wiki/BackEnd%E2%80%90Data)
  -  [ToDo](https://github.com/im-pine/ToDoToDo/wiki/BackEnd%E2%80%90Data#%EF%B8%8F-todo)
  -  [User](https://github.com/im-pine/ToDoToDo/wiki/BackEnd%E2%80%90Data%E2%80%90User)
