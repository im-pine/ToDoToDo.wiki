# 🧩 Components

본 프로젝트의 컴포넌트는 기능(Core)과 표현(UI)을 분리한 구조로 설계된다.

하나의 컴포넌트는 항상 Core + UI 조합으로 구성되며,

Core는 동일하게 유지한 채 여러 UI 구현체와 결합하여 사용할 수 있다.


## 설계 목적

- 비즈니스 로직과 UI의 명확한 분리
- Core 재사용성을 높이고 UI 변경에 대한 영향 최소화
- 동일한 기능을 서로 다른 UI 스타일로 확장 가능

### 구조 개요

- core
  - 컴포넌트의 핵심 기능과 비즈니스 로직을 담당
  - UI와 무관한 순수 로직
  - 클래스 기반으로 구현
- ui
  - 사용자에게 보여지는 인터페이스
  - core를 의존하여 동작

***

## 🧩 ToDo

ToDo 컴포넌트는 할 일 관리 기능을 제공하는 독립적인 컴포넌트이다.

### Core
Todo 클래스는 ToDo 컴포넌트의 코어 베이스 클래스이다.
모든 ToDo 관련 동작은 이 클래스의 메서드를 통해 수행된다.

- 데이터 조작에 대한 단일 진입점
- UI 또는 외부 로직은 Todo 클래스의 메서드만 호출
- 파생 기능은 기존 CRUD 메서드를 조합하여 구현

#### Core CRUD Functions

Todo 클래스는 다음과 같은 기본 CRUD 메서드를 가진다.

Method | Description
-- | --
create() | 새로운 Todo 생성
read() | Todo 조회
update() | Todo 정보 수정
delete() | Todo 삭제

#### Derived Functions (확장 함수)

Core CRUD를 기반으로 자주 사용하는 확장 함수들을 제작한다.

```
update()
 └─ stateUpdate()
```

### UI
- [Todo 예상 디자인](https://www.figma.com/design/WqAzHZ89oEReYfgQatwY1U/TODOTODO?node-id=30-302&t=FFOTjBqxK76MHKzh-4)