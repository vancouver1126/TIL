# FastAPI 학습 정리 (2026-12-02) — 프로젝트 구조와 DB 구축

> **오늘의 목표** · FastAPI에서 요청을 받은 뒤 어느 파일을 거쳐 DB에 닿는지 따라가고, 문서를 GitHub에 올릴 때 로컬 파일과 원격 브랜치를 각각 확인한다.

## 목차

1. [FastAPI 프로젝트의 계층](#1-fastapi-프로젝트의-계층)
2. [실행 파일과 설정 파일](#2-실행-파일과-설정-파일)
3. [SQLAlchemy ORM으로 CRUD 연습하기](#3-sqlalchemy-orm으로-crud-연습하기)
4. [Alembic으로 DB 구조 바꾸기](#4-alembic으로-db-구조-바꾸기)
5. [Git 실습과 트러블슈팅](#5-git-실습과-트러블슈팅)

---

## 1. FastAPI 프로젝트의 계층

[어제 실습](2026-12-01-fastapi.md)에서는 `main.py` 한 파일에 게시물 목록과 조회 함수를 넣었다. 오늘은 팀 과제 자료를 읽으며 요청을 받는 코드, 입력을 검사하는 코드, DB에서 데이터를 꺼내는 코드를 나누면 어디에 두는지 정리했다.

| 위치 | 맡는 일 |
|---|---|
| `app/main.py` | `FastAPI()`로 앱을 만들고 `include_router()`로 라우터를 등록한다. |
| `app/apis/` | `APIRouter`에 `GET`, `POST`, `PATCH`, `DELETE` 같은 HTTP 메서드와 경로를 연결한다. |
| `app/schemas/` | Pydantic으로 요청과 응답의 필드, 자료형, 검증 규칙을 정한다. |
| `app/services/` | 회원 정보 수정 조건처럼 기능에 필요한 규칙을 처리한다. |
| `app/repositories/` | 조회나 저장에 필요한 SQLAlchemy 코드를 모은다. |
| `app/models/` | DB 테이블의 컬럼, 기본 키, 관계를 ORM 모델로 정의한다. |
| `app/core/` | 여러 기능에서 공통으로 쓰는 설정과 DB 연결을 관리한다. |

회원 정보 수정 요청을 예로 들면, 라우터가 `PATCH /users/{user_id}`를 받고 Pydantic이 입력값을 검사한다. 서비스는 수정 규칙을 적용하고, 저장소는 세션으로 해당 회원을 조회하고 변경한다. 라우터는 응답에 필요한 필드를 돌려준다. `main.py`는 앱이 시작할 때 라우터를 연결해 둔다. [FastAPI 공식 문서 · 여러 파일로 구성한 앱](https://fastapi.tiangolo.com/tutorial/bigger-applications/)

팀 과제의 실제 `app/apis/amend.py`에서는 `model_dump(exclude_unset=True)`로 요청에 넣은 항목을 골라 메모리의 `user_list`를 수정한다. 이 파일을 보니 요청을 검증하고 응답을 만드는 부분과, 데이터를 어디에 저장할지를 따로 생각할 수 있었다. 위 표의 서비스와 저장소는 과제 자료에서 공부한 설계다.

## 2. 실행 파일과 설정 파일

| 파일 | 무엇을 담나 |
|---|---|
| `app/main.py` | 앱의 진입점이다. 라우터를 등록하고 정적 파일 경로 등 앱에 필요한 구성을 연결한다. |
| `app/core/config.py` | `Settings`에서 실행 환경에 필요한 값을 읽고 타입을 검사한다. 팀 템플릿은 `pydantic-settings`를 쓴다. |
| `.env` | 로컬 실행에 필요한 환경별 값을 담는다. DB 접속 정보가 든 `.env`는 Git 추적에서 제외하고, 공유할 변수명과 예시는 `.env.example`에 적는다. |
| `pyproject.toml` | 프로젝트가 요구하는 Python 버전과 의존성 등 프로젝트 설정을 선언한다. |
| `uv.lock` | `uv`가 해결한 직접·간접 의존성의 버전과 설치 정보를 기록한다. `uv sync --locked`는 잠금 파일이 최신 상태인지 확인하고 그 내용에 맞춰 환경을 구성한다. |

팀 템플릿의 `app/core/db/databases.py`에는 비동기 엔진과 `AsyncSessionLocal`, `async_get_db()`가 있다. 엔진은 DB 연결을 관리하고, 세션은 조회와 변경을 한 작업 단위로 묶는다. DB가 필요한 라우터는 `Depends(async_get_db)`로 요청 처리에 쓸 세션을 받을 수 있다. [Pydantic 공식 문서 · 환경설정](https://pydantic.dev/docs/validation/latest/concepts/pydantic_settings/), [uv 공식 문서 · 의존성 잠금과 동기화](https://docs.astral.sh/uv/concepts/projects/sync/)

## 3. SQLAlchemy ORM으로 CRUD 연습하기

ORM에서는 테이블에 매핑된 파이썬 객체를 조회하고 수정한다. 예를 들어 `Member` 객체에 `name`을 바꾸면 SQLAlchemy가 세션에 속한 객체의 변경을 추적한다. 아래 코드는 `Member` 모델과 `AsyncSession`이 이미 준비됐을 때 각 연산을 어떻게 쓰는지 적은 복습용 예시다.

| 작업 | SQL | SQLAlchemy 예시 |
|---|---|---|
| 생성 | `INSERT` | `session.add(Member(name="민지"))` 후 `await session.commit()` |
| 조회 | `SELECT` | 단건은 `await session.get(Member, member_id)`, 목록은 `(await session.scalars(select(Member))).all()` |
| 수정 | `UPDATE` | 세션에서 가져온 `member.name`에 새 값을 넣고 `await session.commit()` |
| 삭제 | `DELETE` | 조회한 객체에 `await session.delete(member)`를 호출하고 `await session.commit()` |

`session.get()`은 해당 기본 키가 없으면 `None`을 돌려준다. API에서는 이 값을 보고 `404`를 반환한다. `flush()`는 현재 트랜잭션 안에서 SQL을 보내고, `commit()`은 트랜잭션을 확정한다. 저장 중 오류가 났을 때는 `rollback()`으로 진행 중인 변경을 되돌린다. 저장 후 DB에서 값을 다시 읽어야 할 때는 `refresh()`를 쓴다. [SQLAlchemy 공식 문서 · 세션 사용법](https://docs.sqlalchemy.org/en/20/orm/session_basics.html), [SQLAlchemy 공식 문서 · 비동기 세션](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html)

## 4. Alembic으로 DB 구조 바꾸기

회원 한 명의 이름을 바꾸는 작업은 CRUD다. 기존 회원 테이블에 `nickname` 컬럼을 추가하는 작업은 마이그레이션이다. 팀 템플릿의 `alembic/env.py`는 앱의 DB 연결 URL과 `Base.metadata`를 가져온다. 모델을 불러와야 그 모델의 테이블 정의가 메타데이터에 등록되고, Alembic이 연결된 DB의 현재 구조와 비교할 수 있다.

다음은 모델과 연결을 준비한 뒤 개발 DB에서 따라 해 볼 명령 예시다.

```bash
uv run alembic current
uv run alembic revision --autogenerate -m "add member nickname"
# alembic/versions/에 생긴 파일에서 upgrade()와 downgrade()를 검토한다.
uv run alembic upgrade head
uv run alembic current
```

`revision --autogenerate`는 변경 파일 초안을 만들고, `upgrade head`를 실행하면 DB에 적용한다. 컬럼 이름을 바꾸면 자동 생성 결과가 기존 컬럼 삭제와 새 컬럼 추가로 나올 수 있다. 데이터를 보존하려면 적용 전에 생성된 코드를 확인해야 한다. `current`는 해당 DB에 적용된 리비전을 보여준다. [Alembic 공식 문서 · 마이그레이션 자동 생성](https://alembic.sqlalchemy.org/en/latest/autogenerate.html), [Alembic 공식 문서 · 튜토리얼](https://alembic.sqlalchemy.org/en/latest/tutorial.html)

## 5. Git 실습과 트러블슈팅

### `non-fast-forward`와 `origin` 확인

팀 문서를 올리려던 중 `fastapi` 폴더에서 `git push origin main`을 실행했다. 출력에 찍힌 주소는 개인 TIL 저장소였고, push는 `non-fast-forward`로 거절됐다. Git은 올리려는 커밋이 원격 브랜치의 기존 이력을 포함할 때 브랜치를 앞으로 옮긴다. 이 상황에서는 push 출력에 나온 주소부터 확인해야 했다. 팀 문서는 팀 저장소를 복제한 별도 폴더에서 다뤘다. [Git 공식 문서 · git push](https://git-scm.com/docs/git-push#_note_about_fast_forwards)

```bash
git rev-parse --show-toplevel  # 현재 터미널이 속한 저장소 폴더
git remote -v                 # origin이 가리키는 주소
git branch --show-current     # 현재 작업 중인 브랜치
git status --short --branch   # 현재 브랜치와 파일 상태
```

올리려는 저장소가 맞는데도 같은 오류가 나면 `git fetch origin`으로 원격 정보를 갱신하고, `git log --oneline --left-right HEAD...origin/main`으로 양쪽 커밋을 비교한다. 그런 다음 팀 규칙에 맞춰 이력을 합칠 방법을 정한다.

### 브랜치를 올린 뒤 문서도 올라갔는지 확인하기

팀 저장소의 `docs/day3-project`에서 `git add`를 했을 때 대상 파일이 없었다. `git commit`은 커밋할 사항이 없다고 나왔지만, `git push -u origin docs/day3-project`는 같은 이름의 원격 브랜치를 만들고 추적 관계를 설정했다. 이때 올라간 것은 브랜치였고, 문서 파일은 아직 로컬 `docs/`에도 없었다.

`cp`에서 `No such file or directory`가 나와 다운로드 목록을 확인하니, 복사하려던 원본에 `%EC%9D%BC`처럼 인코딩된 이름이 붙어 있었다. 원본 파일명과 저장할 이름을 각각 지정하면 복사하면서 이름도 정리할 수 있다. `cp -i`는 대상 파일이 이미 있을 때 덮어쓸지 묻는다.

```bash
cp -i \
  "$HOME/Downloads/3%EC%9D%BC%EC%B0%A8_%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8_%EB%9C%AF%EC%96%B4%EB%B3%B4%EA%B8%B0.md" \
  "./docs/3일차_프로젝트_뜯어보기.md"
git status --short
```

정리 시점에 한글 이름으로 복사된 파일은 로컬 `docs/`에 있었고, `git status`에는 `??`로 표시됐다. 문서가 원격에 올라갔는지는 파일을 담은 커밋으로 확인해야 한다. 다음에는 `git add` 뒤 `git diff --cached --name-status`로 커밋에 들어갈 파일을 확인하고, push 뒤 GitHub에서 해당 브랜치의 파일을 열어보면 된다.
