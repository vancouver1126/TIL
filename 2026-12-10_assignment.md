# FastAPI 기반 AI 웹 서비스 개발: End-to-End 학습 및 기술 비교 가이드

> **학습 기간:** 2026-11-30 ~ 2026-12-09 (팀 프로젝트 8일차) · 2026-12-09 ~ 2026-12-10 (LLM 및 Docker 확장 학습)  
> **작성 기준:** 2026-12-10  
> **학습 목표:** 학습된 AI 모델을 웹 API로 제공하고, 데이터베이스·인증·프론트엔드·실행 환경을 통합하여 재현 가능한 서비스를 설계하는 데 필요한 기술을 이해한다.

이 문서는 FastAPI 사용법만 나열하지 않는다. 각 기술이 해결하는 문제, 작동 방식, 유사 기술과의 공통점 및 차이점, 적용 사례, 실무에서의 선택 기준을 연결한다. 프로젝트에서 구현된 기능과 이후 확장 실습 및 향후 설계 예시는 구분한다.

**현행 기술의 판단 기준:** 공식 문서와 공개 적용 사례를 바탕으로 지원 상태와 적합한 사용처를 평가한다. 공식 문서가 존재한다는 사실만으로 시장 점유율이나 모든 기업의 채택 현황을 추정하지 않는다. 기술이 오래되었다는 사실과 공식적으로 deprecated(사용 중단 권고)되었다는 사실은 다르다. 버전별 API와 보안 정책은 설치 버전 및 운영 조건에 따라 달라질 수 있다.

## 목차

1. [전체 목표와 8일간의 학습 흐름](#1-전체-목표와-8일간의-학습-흐름)
2. [웹 통신: HTTP, API, REST, JSON](#2-웹-통신-http-api-rest-json)
3. [FastAPI와 웹 프레임워크](#3-fastapi와-웹-프레임워크)
4. [개발 환경, 설정 관리 및 Git 협업](#4-개발-환경-설정-관리-및-git-협업)
5. [프로젝트 계층과 Pydantic](#5-프로젝트-계층과-pydantic)
6. [DB, ERD 및 SQLAlchemy ORM](#6-db-erd-및-sqlalchemy-orm)
7. [Alembic과 데이터베이스 마이그레이션](#7-alembic과-데이터베이스-마이그레이션)
8. [Session, DI, 트랜잭션 및 비동기 처리](#8-session-di-트랜잭션-및-비동기-처리)
9. [인증, 인가 및 User API](#9-인증-인가-및-user-api)
10. [환자 관리, 진료기록 및 파일 업로드](#10-환자-관리-진료기록-및-파일-업로드)
11. [AI Model Serving과 모델 평가](#11-ai-model-serving과-모델-평가)
12. [Frontend 통합 및 테스트](#12-frontend-통합-및-테스트)
13. [LLM, 토큰 및 로컬 추론](#13-llm-토큰-및-로컬-추론)
14. [LLM API, Structured Outputs 및 Streaming](#14-llm-api-structured-outputs-및-streaming)
15. [동시성, Queue 및 확장 가능한 추론](#15-동시성-queue-및-확장-가능한-추론)
16. [Docker, Shell 및 배포](#16-docker-shell-및-배포)
17. [재현 실습: 최소 CRUD API](#17-재현-실습-최소-crud-api)
18. [적용 사례와 기술 선정](#18-적용-사례와-기술-선정)
19. [운영 확장, 기술 현황 요약 및 복습](#19-운영-확장-기술-현황-요약-및-복습)
20. [참고 자료](#20-참고-자료)

---

## 1. 전체 목표와 8일간의 학습 흐름

### 1.1. AI 연구와 AI 서비스의 차이

모델 개발은 데이터를 이용하여 모델 파라미터를 학습하고 예측 성능을 평가하는 과정이다. 모델 서빙(Model Serving)은 학습이 완료된 모델을 호출 가능한 형태로 제공한다. 서비스 개발은 모델 서빙 외에도 사용자 인증, 입력 검증, 데이터 저장, 오류 처리, 웹 화면, 운영 및 배포를 포함한다.

| 구분 | AI 모델 개발 | AI 서비스 개발 |
|---|---|---|
| 핵심 질문 | 모델이 정확하게 예측하는가? | 사용자가 안전하고 편리하게 모델을 이용할 수 있는가? |
| 입력 | 학습·검증·테스트 데이터 | 사용자 요청 및 파일 |
| 주요 작업 | 전처리, 학습, 평가 | API 설계, DB, 인증, 추론, 결과 저장, UI |
| 도구 예시 | PyTorch, scikit-learn, Jupyter | FastAPI, SQLAlchemy, JavaScript, Docker |
| 평가 | Accuracy, Recall, F1, AUROC 등 | Latency, Throughput, 오류율, 가용성, 보안, 모델 품질 |
| 산출물 | 모델 가중치와 평가 결과 | 접근 가능한 웹 서비스와 운영 체계 |

### 1.2. 팀 프로젝트: 흉부 X-ray 기반 폐렴 환자 관리 백오피스

의료진의 계정과 권한을 관리하고 환자 및 진료기록을 등록하며, 등록된 X-ray 영상에 대한 AI 폐렴 예측 및 결과 조회를 지원하는 교육용 웹 애플리케이션이다. 임상적 유효성, 규제 적합성 또는 실제 의료기관 운영을 입증한 제품은 아니다.

```mermaid
flowchart TD
    U[의료진 및 관리자] <-->|HTTP 요청·응답| F[Frontend: HTML CSS JavaScript]
    F <-->|REST API / JSON / 파일 업로드| A[FastAPI Router]
    A --> D[인증·인가 / 입력 검증]
    D --> S[Service: 비즈니스 로직]
    S --> R[Repository: SQLAlchemy]
    R <--> DB[(SQLite)]
    S <--> FS[파일 저장소: X-ray]
    S --> M[PyTorch CNN 추론]
    M --> S
```

### 1.3. 실제 일차별 진행 순서

| 일차 | 날짜 | 주제 | 학습 및 프로젝트 산출물 |
|---|---|---|---|
| 1 | 11/30 | 팀 구성 및 규칙 | 협업 원칙 및 커밋 규칙 |
| 2 | 12/01 | FastAPI 기초 및 Git 브랜치 | 게시물 조회 API, 브랜치 전략 |
| 3 | 12/02 | 프로젝트 구조 분석 | 계층 구조, 설정, ORM 및 API 흐름 정리 |
| 4 | 12/03 | DB 구축 | ERD, SQLAlchemy 모델, Alembic migration |
| 5 | 12/04 | User API | 회원가입, 로그인, 권한 및 마이페이지 API |
| 6 | 12/07 | Patient/Medical Record API | 환자 CRUD, 진료기록 및 X-ray 등록 |
| 7 | 12/08 | AI 예측 API | PyTorch 모델 연결, 예측 이력 및 평가 |
| 8 | 12/09 | Frontend Integration | 20개 API의 웹 화면 연결 및 통합 점검 |
| 추가 | 12/09~10 | LLM 및 Docker | GGUF 모델, 대화 이력, 토큰, OpenAI API, SSE, 동시성, Docker, Bash |

위 순서는 프로젝트 문서의 일차 제목과 학습 기록의 날짜를 바탕으로 구성하였다. 모든 개념이 해당 날짜에 처음 등장했다는 의미는 아니다. 이후 장은 의존 관계를 중심으로 재구성한다. 팀 원본은 [프로젝트 문서 디렉터리](https://github.com/cmj172033/Oz_codingSchool/tree/dev/docs)를 참고한다.

### 1.4. 학습 로드맵과 실제 개발 프로세스

학습 순서는 개념의 의존 관계를 따라 구성한 것이며 실제 개발은 요구사항에 따라 반복·병렬로 수행된다. AI 모델은 서비스 목적에 따라 선택하며 LLM은 필수 구성 요소가 아니다.

~~~mermaid
flowchart TD
    P[문제 정의 및 요구사항] --> A[아키텍처 및 기술 선정]
    A --> D[ERD · API 계약 · UI · 보안 설계]
    D --> E[Git · 실행 환경 · 테스트 기반]
    E --> F[Frontend]
    E --> B[Backend]
    E --> M[AI 모델 검증 및 서빙]
    F --> I[통합 테스트]
    B --> I
    M --> I
    I --> R[배포 및 운영]
    R --> P
~~~

| 접근 | 주요 특징 | 적합한 상황 |
|---|---|---|
| Waterfall | 단계별 산출물과 순차적 진행 | 요구사항과 승인 절차가 명확한 경우 |
| Agile | 작은 기능 단위로 반복 개발 및 피드백 | 요구사항 변화와 빠른 검증이 필요한 경우 |
| API-first / Contract-first | 구현 전 API 요청·응답 계약을 합의 | 프론트와 백엔드의 병렬 개발 및 계약 검증 |

위 접근들은 상호 배타적이지 않다. 의료·연구 시스템에서는 반복 개발 중에도 요구사항 추적, 데이터 무결성, 보안 및 검증 기록을 유지해야 한다.

## 2. 웹 통신: HTTP, API, REST, JSON

### 2.1. 목적과 기본 흐름

API(Application Programming Interface)는 프로그램 사이의 기능 및 데이터 교환 계약이다. HTTP(Hypertext Transfer Protocol)는 네트워크를 통한 요청과 응답 규약이며, JSON(JavaScript Object Notation)은 데이터 표현 형식이다. REST(Representational State Transfer)는 리소스를 중심으로 인터페이스를 설계하는 아키텍처 스타일이다. 서로 동일한 기술이나 대체재가 아니다.

예를 들어 브라우저가 `GET /patients/101`을 요청하면 서버는 해당 환자를 조회하고 JSON 응답을 보낸다. API는 외부 계약이고 DB는 실제 저장 계층이다.

```http
GET /patients/101 HTTP/1.1
Host: localhost:8000
Accept: application/json
```

```json
{"id": 101, "name": "Sample Patient"}
```

### 2.2. HTTP Method와 CRUD

| Method | 목적 | 예시 | 주의점 |
|---|---|---|---|
| GET | 리소스 조회(Read) | `/patients/101` | 조회 요청에 상태 변경을 숨기지 않는다. |
| POST | 생성 또는 처리 요청(Create/Action) | `/patients` | 반복 요청 시 중복 생성 가능, 필요하면 멱등성 설계 |
| PUT | 지정 리소스의 전체 표현 교체(일반적 용례) | `/patients/101` | 부분 변경과 구분, HTTP 의미상 멱등 |
| PATCH | 부분 변경(Update) | `/patients/101` | 누락 필드와 명시적 null 구분, 항상 멱등인 것은 아님 |
| DELETE | 리소스 삭제(Delete) | `/patients/101` | 삭제 범위 및 권한 검증, HTTP 의미상 멱등 |

CRUD는 DB/데이터 작업 분류이며 HTTP Method와 일대일로 고정되는 개념은 아니다. AI 추론 같은 처리 요청에는 POST를 사용할 수 있다.

| 요청 입력 | 역할 | 예시 |
|---|---|---|
| Path Parameter | 리소스 식별 | `/patients/101` |
| Query Parameter | 검색, 필터, 페이지 조건 | `/patients?name=Kim&limit=10` |
| Request Body | 생성·수정에 필요한 데이터 | `{"name":"Sample"}` |
| Header | 메타데이터, 인증, 콘텐츠 형식 | `Authorization: Bearer ...` |
| Cookie | 브라우저가 서버에 전달하는 상태 정보 | 세션 ID, refresh token |

### 2.3. REST, GraphQL, gRPC, SOAP 비교

공통점은 서로 다른 애플리케이션이 정해진 인터페이스를 통해 통신하도록 한다는 것이다. REST는 아키텍처 스타일, GraphQL은 쿼리 언어와 실행 모델, gRPC는 RPC 프레임워크, SOAP는 메시지 프로토콜이므로 동일한 계층의 완전한 동의어는 아니다.

| 기술 | 요청 모델 및 데이터 | 강점 | 고려사항 및 적용 |
|---|---|---|---|
| REST/HTTP | URL 리소스 + Method, 흔히 JSON | 브라우저·HTTP 도구 호환, 명확한 CRUD | 복잡한 연관 데이터 조회에서 다수 요청이 필요할 수 있음; 외부 API 및 관리 서비스 |
| GraphQL | 스키마 기반 필드 선택 | 클라이언트가 필요한 필드 선택, 복잡한 관계 조회 | 쿼리 비용·권한·캐싱 설계 필요; 여러 화면에 맞춘 조회 |
| gRPC | 원격 함수 호출, 보통 HTTP/2와 Protobuf | 타입 계약과 코드 생성, 스트리밍 | 일반 브라우저 직접 호출에는 추가 계층이 필요할 수 있음; 내부 서비스 통신 |
| SOAP | XML 메시지, WSDL 계약을 함께 사용하는 경우가 많음 | 엄격한 계약 및 기존 기업 시스템 연동 | 비교적 무거운 메시지 구조; 기존 금융·기업 통합에서 유지될 수 있음 |

REST가 GraphQL이나 gRPC로 일괄 대체된 것은 아니다. GitHub는 [REST API](https://docs.github.com/en/rest)와 [GraphQL API](https://docs.github.com/en/graphql/overview/about-the-graphql-api)를 모두 공식 제공한다. [gRPC 공식 소개](https://grpc.io/about/)는 Square의 도입 사례를 소개한다. 이는 공개된 적용 사례이지 모든 API가 현재 해당 방식으로 운영된다는 증거는 아니다.

**가상 적용 사례:** 환자 관리 CRUD는 REST, 여러 환자·진료기록의 중첩 데이터 조회가 많은 서비스는 GraphQL 검토, 내부 추론 서비스 간 타입 계약 및 고성능 통신에는 gRPC를 검토할 수 있다. 하나의 서비스에서 병행 사용도 가능하다.

### 2.4. HTTP 상태 코드 및 디버깅

| 코드 | 의미 | 확인 사항 |
|---|---|---|
| 200 | OK | 요청 성공 |
| 201 | Created | 생성 성공, 신규 리소스 식별 정보 |
| 204 | No Content | 성공했으나 응답 본문 없음 |
| 400 | Bad Request | 요청 구문 또는 애플리케이션의 요청 조건 |
| 401 | Unauthorized | 유효한 인증 정보 부족 |
| 403 | Forbidden | 접근 권한 부족 등 |
| 404 | Not Found | 등록되지 않은 경로 또는 존재하지 않는 리소스 |
| 409 | Conflict | 중복 등록 등 현재 리소스 상태와 충돌 |
| 422 | Unprocessable Content | FastAPI에서는 일반적으로 요청 검증 실패 |
| 429 | Too Many Requests | 요청 제한 초과 |
| 500 | Internal Server Error | 서버 내부 오류 |
| 503 | Service Unavailable | 일시적으로 서비스 제공 불가 |

서버 연결 자체가 실패하는 경우와 HTTP 404 응답을 받은 경우는 다르다. 404 응답을 받았다면 적어도 해당 HTTP 서버와의 통신은 이루어진 것이다.

## 3. FastAPI와 웹 프레임워크

### 3.1. 목적과 원리

FastAPI는 Python 함수에 HTTP 경로를 연결하고, 요청값을 검증하며, 결과를 응답으로 전송하는 웹 프레임워크이다. Starlette의 ASGI 기반 웹 기능과 Pydantic의 데이터 모델 기능을 활용한다.

```python
from fastapi import FastAPI, Path

app = FastAPI(title="Study API")
posts = [{"id": 1, "title": "First"}, {"id": 2, "title": "Second"}]

@app.get("/posts")
def get_posts():
    return posts

@app.get("/posts/{post_id}")
def get_post(post_id: int = Path(ge=1, le=2)):
    return posts[post_id - 1]
```

```bash
python3 -m venv .venv
source .venv/bin/activate  # macOS / Linux
python -m pip install "fastapi[standard]"
fastapi dev main.py
```

`http://127.0.0.1:8000/posts`는 목록, `/posts/2`는 상세 조회, `/docs`는 Swagger UI를 제공한다. 위 코드는 최초 학습용 예시로서 리스트 순서와 ID가 일치하는 경우에만 유효하다. 실제 API에서는 ID 자체로 조회하며 존재하지 않는 리소스는 404로 처리한다.

### 3.2. FastAPI, Flask, Django, Node.js 비교

| 기술 | 공통 기능 | 차이 및 장점 | 적합한 상황 |
|---|---|---|---|
| FastAPI | 라우팅, HTTP 요청 처리 | Python 타입 기반 검증·OpenAPI 문서, ASGI 지원 | AI 모델 API, 데이터 서비스, API 중심 백엔드 |
| Flask | 라우팅, HTTP 요청 처리 | 경량 WSGI 프레임워크, 확장 라이브러리 선택 자유 | 작은 앱, 기존 Flask 서비스, 단순 API |
| Django | 라우팅, HTTP 요청 처리 | ORM·인증·관리자·템플릿 등 통합 제공, ASGI/WSGI 지원 | 관리 기능이 많은 업무 서비스, 콘텐츠·계정 중심 서비스 |
| Express / NestJS | 라우팅, HTTP 요청 처리 | JavaScript/TypeScript 기반, NestJS는 구조와 DI를 제공 | 프론트엔드와 언어 통일, Node.js 중심 조직 |

Flask와 Django가 FastAPI에 의해 폐기된 것은 아니다. Flask의 [비동기 공식 문서](https://flask.palletsprojects.com/en/stable/async-await/)는 WSGI 환경의 async view가 요청당 워커를 점유하는 제약을 설명한다. Django의 [비동기 공식 문서](https://docs.djangoproject.com/en/6.0/topics/async/)는 ASGI 실행과 비동기 기능 및 제한을 설명한다. 새로운 API를 선택할 때는 프레임워크 이름보다 팀의 언어, 필요한 기능, 동시 I/O 패턴 및 유지보수 비용을 고려한다.

FastAPI 공식 사이트는 Netflix의 Dispatch 공개 사례를 소개한다. 이는 특정 프로젝트에서의 활용 사례이며 Netflix의 전체 서비스 기술 스택을 의미하지 않는다. [FastAPI 공식 사이트](https://fastapi.tiangolo.com/)

### 3.3. WSGI, ASGI, Uvicorn과 NGINX

| 용어 | Full Name | 역할 |
|---|---|---|
| WSGI | Web Server Gateway Interface | Python 웹 서버와 애플리케이션 사이의 전통적 호출 규약 |
| ASGI | Asynchronous Server Gateway Interface | 비동기 이벤트 및 장시간 연결 등을 지원하는 호출 규약 |
| Uvicorn | ASGI 서버 구현 | FastAPI 애플리케이션을 네트워크 요청과 연결 |
| Gunicorn | 프로세스 기반 Python 웹 서버/관리 도구 | 주로 WSGI, ASGI 배포에는 지원하는 워커 구성 등을 검토 |
| NGINX | 웹 서버 및 reverse proxy | TLS 종료, 요청 전달, 정적 콘텐츠, 부하 분산 등 |

WSGI와 ASGI는 프레임워크 자체가 아니라 서버와 앱 사이의 인터페이스이다. WSGI도 여러 워커나 스레드로 동시 요청을 처리할 수 있다. ASGI는 I/O가 많은 서비스와 WebSocket 등에서 유리할 수 있으나 CPU 연산의 병렬화를 자동 제공하지 않는다. 기존 WSGI 서비스는 계속 운영할 수 있으며 신규 비동기 API에는 ASGI를 검토한다.

`fastapi dev`는 개발용 자동 reload를 제공하는 실행 방식이다. `fastapi run`은 배포에 가까운 실행 명령이지만, 실제 운영에는 별도의 보안·프로세스 관리·헬스체크·배포 설정이 필요하다.

## 4. 개발 환경, 설정 관리 및 Git 협업

### 4.1. Python 환경의 구성

| 도구 | 목적 | 유사 도구와 차이 |
|---|---|---|
| Python | 인터프리터·표준 라이브러리 | Python 언어의 실행 기반 |
| pip | 패키지 설치 | 가상환경이나 Python 버전 전체를 관리하는 도구는 아님 |
| venv / `.venv` | 프로젝트별 Python 패키지 격리 | 기존 Python 설치 기반, OS 의존성 전체를 격리하지 않음 |
| uv | Python 버전, 의존성, 프로젝트 실행 및 잠금 관리 | pip/venv의 기능 일부를 통합, `pyproject.toml`과 `uv.lock` 활용 |
| Conda | Python 및 비Python 패키지와 환경 관리 | 과학 계산·시스템 라이브러리 의존성 관리에 유용 |
| Poetry | Python 프로젝트 의존성 및 패키징 | 자체 프로젝트·lock 관리 방식 |
| Docker | 컨테이너 단위의 실행 환경 | Python뿐 아니라 사용자 공간 및 시스템 의존성까지 패키징 |

`pip`와 `venv`는 여전히 Python 표준적인 학습 및 개발 도구이다. `uv`가 이를 모든 상황에서 대체한 것은 아니며 팀의 lockfile과 도구 선택에 맞춰 사용한다. 공식 자료: [Python venv](https://docs.python.org/3/library/venv.html), [uv locking and syncing](https://docs.astral.sh/uv/concepts/projects/sync/).

```bash
uv sync --locked
uv run alembic upgrade head
uv run fastapi run app/main.py
```

`pyproject.toml`은 의존성 및 프로젝트 설정을 선언하며 `uv.lock`은 의존성 해결 결과를 기록한다. TOML은 Tom's Obvious, Minimal Language의 약자이다. 패키지 잠금은 환경 재현에 도움이 되지만 OS, CPU 아키텍처, 외부 서비스, 모델 데이터 버전까지 자동으로 일치시키지는 않는다.

### 4.2. 환경변수와 민감 정보

```dotenv
# .env.example — 공유 가능한 예시 (실제 값 금지)
OPENAI_API_KEY=
SECRET_KEY=
DATABASE_URL=sqlite+aiosqlite:///./study.db
```

```gitignore
.env
.env.*
!.env.example
.venv/
__pycache__/
*.db
```

```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    openai_api_key: str
    model_config = SettingsConfigDict(env_file=".env")

settings = Settings()
```

`.env`는 로컬 개발에서 설정값을 읽기 편하게 하지만 암호화 저장소가 아니다. 운영에서는 환경변수 주입, 클라우드 Secret Manager, Vault 등 접근 제어 및 키 회전이 가능한 방법을 검토한다. 이미 Git에서 추적 중인 파일은 `.gitignore`만 추가해도 추적 해제되지 않는다. `git rm --cached .env`로 인덱스에서 제외하고, 원격에 노출된 비밀은 폐기·재발급한다. 이력 정리만으로 유출된 키가 안전해지지는 않는다.

`.env`의 상대 경로는 일반적으로 실행 작업 디렉터리를 기준으로 한다. `settings = Settings()`는 클래스 정의 밖에 위치해야 한다. 실제 키는 소스, GitHub, 로그, 캡처에 포함하지 않는다.

### 4.3. Git과 GitHub

Git은 분산 버전 관리 시스템이고 GitHub는 Git 저장소를 호스팅하고 협업 기능을 제공하는 플랫폼이다. GitLab과 Bitbucket 등은 호스팅 플랫폼의 대안이지 Git 자체와 동일하지 않다. SVN(Subversion)은 중앙집중형 버전 관리 방식의 예로, 기존 환경에서 유지될 수 있다.

```mermaid
flowchart LR
    M[main: 검증된 기준] --> D[dev: 통합]
    D --> A[feat/mypage]
    D --> B[feat/patients]
    A -->|PR 및 리뷰| D
    B -->|PR 및 리뷰| D
    D -->|통합 검증 후 병합| M
```

| 전략 | 공통 목표 | 차이점 |
|---|---|---|
| GitHub Flow | 안전한 변경과 리뷰 | main에서 짧은 기능 브랜치 분기 후 PR 병합, 단순한 흐름 |
| Git Flow | 안전한 변경과 릴리스 관리 | develop, feature, release, hotfix 등 여러 브랜치 관리 |
| Trunk-based development | 지속적인 통합 | 작은 변경을 자주 trunk에 통합, 테스트와 feature flag가 중요 |
| 팀 프로젝트 방식 | 안전한 변경과 리뷰 | main/dev/feature 3단계, dev에서 개별 기능 통합 후 main 반영 |

팀 방식은 Git Flow에서 일부 개념을 차용한 방식이며 정식 Git Flow의 모든 브랜치를 사용한 것은 아니다. GitHub Flow와 trunk-based development도 현재 적용 가능한 전략으로, 릴리스 빈도와 검증 체계에 따라 선택한다.

```bash
git switch dev
git pull --ff-only origin dev
git switch -c feat/mypage
# 파일 수정 후
git status
git diff
git add app/apis/me.py
git commit -m "feat: implement mypage API"
git push -u origin feat/mypage
```

PR(Pull Request)은 변경 검토 및 병합 요청이다. `git fetch`는 원격 추적 정보를 갱신하고, `git pull`은 가져온 변경을 현재 브랜치에 통합한다. 같은 파일을 수정하더라도 다른 줄이면 자동 병합될 수 있지만 같은 함수의 의미가 충돌할 수 있으므로 통합 테스트가 필요하다. push 거절 시 강제 푸시하기 전에 `git remote -v`, `git status`, `git log`로 원인을 확인한다.

### 4.4. 실제 협업과 API 계약을 먼저 확인하는 이유

기존 HTML·JavaScript 템플릿이 제공된 교육용 프로젝트에서는 화면이 기대하는 URL, HTTP method, body 형식, Enum 값, 응답 구조를 먼저 확인한 뒤 백엔드를 구현하였다. 신규 프로젝트에서는 OpenAPI 계약과 Mock 응답을 먼저 설계하여 양쪽을 병렬 개발할 수 있다.

공통 라우터·인증·스키마 등 의존성이 큰 기반 코드를 먼저 통합하고, 개별 기능은 작은 브랜치에서 구현 후 리뷰·테스트한다. 같은 파일을 수정하더라도 충돌이 반드시 생기는 것은 아니나 공통 import·함수·설정 변경은 사전에 조율한다. 병합 후 각자 최신 코드를 받아 의존성을 동기화하고 마이그레이션을 적용한다.

~~~bash
git switch dev
git pull --ff-only origin dev
uv sync
uv run alembic upgrade head
~~~

SQLite 파일을 각 PC에서 생성하면 스키마와 코드가 같아도 데이터는 서로 다를 수 있다. Compose로 같은 버전의 MySQL을 실행하더라도 컨테이너 또는 볼륨이 각자 로컬에 있다면 DB 데이터는 자동으로 공유되지 않는다. 공통 테스트 데이터가 필요하면 비식별화한 seed 데이터 또는 별도의 접근 제어가 적용된 테스트 DB를 사용한다.

## 5. 프로젝트 계층과 Pydantic

### 5.1. 관심사의 분리(Separation of Concerns)

프로젝트 규모가 커지면 모든 기능을 `main.py` 한 곳에 작성하는 구조는 중복과 충돌이 증가한다. 역할별 분리는 변경 범위를 제한하고 테스트와 협업을 용이하게 한다.

```text
app/
├── main.py             # 앱 초기화, 라우터 등록
├── apis/               # HTTP 엔드포인트
├── schemas/            # API 입력·출력 계약
├── services/           # 비즈니스 규칙
├── repositories/       # DB 조회·저장
├── models/             # DB 테이블 매핑
└── core/               # 설정, 보안, DB, 공통 의존성
alembic/                # DB 스키마 변경 이력
static/                 # HTML, CSS, JavaScript
media/                  # 파일 저장 영역 (팀 실습)
worker/                 # AI 모델 및 추론 코드
```

```mermaid
flowchart LR
    C[Client] --> A[API Router]
    A -. 입력·출력 검증 .-> P[Pydantic Schema]
    A --> S[Service]
    S --> R[Repository]
    R --> M[ORM Model]
    M --> DB[(Database)]
    S --> I[Inference Worker]
```

Schema는 실제 요청을 순차 전달하는 독립 실행 계층이라기보다 경계에서 사용하는 데이터 계약이다. 모든 프로젝트에 service/repository 분리가 필수는 아니다. 작은 앱은 라우터에서 간단한 CRUD를 수행할 수 있고, 복잡한 정책이나 테스트·재사용 요구가 생기면 분리하는 것이 합리적이다.

| 설계 | 공통점 | 차이 |
|---|---|---|
| Layered Architecture | 책임 분리 | API, service, repository 등 기술적 계층에 따라 구성 |
| MVC (Model-View-Controller) | 데이터·표현·제어 분리 | UI를 포함한 앱 구조에서 자주 사용, FastAPI 계층과 일대일 대응하지 않음 |
| Clean/Hexagonal Architecture | 변경 영향 최소화 | 도메인 로직이 인프라 구현에 직접 의존하지 않도록 경계를 강화 |
| Microservices | 기능의 책임 분리 | 네트워크로 분리 배포하는 아키텍처이며 폴더 분리와 다른 문제 |

### 5.2. Pydantic과 데이터 검증

```python
from pydantic import BaseModel, ConfigDict, Field

class PatientCreate(BaseModel):
    name: str = Field(min_length=1, max_length=100)

class PatientResponse(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    name: str
```

| 방법 | 역할 | 적합한 상황 |
|---|---|---|
| dict | 키-값 구조 저장 | 간단한 내부 처리, 별도 검증 로직 필요 |
| dataclasses | 타입 선언 기반 Python 데이터 클래스 | 내부 도메인 객체, 기본 dataclass는 자동 런타임 검증을 제공하지 않음 |
| Pydantic | 데이터 검증·변환·직렬화·JSON Schema 생성 | API 경계, 외부 데이터, 설정 관리 |
| Marshmallow | 스키마 기반 검증 및 직렬화 | Flask 및 다른 스택의 데이터 변환 |
| SQLAlchemy ORM | DB 레코드와 Python 객체 매핑 | 데이터베이스 접근, API 입력 검증과 별도 책임 |

Pydantic 모델과 ORM 모델은 서로 대체할 관계가 아니다. SQLModel처럼 두 개념을 연계하는 도구도 있지만 저장 규칙과 응답 필드의 분리는 여전히 필요하다. `Field(description=...)`는 필드 설명이며 길이·범위를 강제하려면 `min_length`, `max_length`, `ge`, `le` 등의 제약을 별도 설정한다. Pydantic은 타입 변환을 허용할 수 있으므로 엄격한 입력 검증에는 strict 설정과 도메인 검증을 검토한다.

Pydantic v2에서는 `model_dump()`와 `model_validate()`가 현행 인터페이스이다. v1의 `.dict()`와 `parse_obj()` 등은 v2에서 호환 또는 deprecated 상태인 항목이 있으므로 신규 코드에서는 v2 방식에 맞춘다. [Pydantic Models](https://pydantic.dev/docs/validation/latest/concepts/models/)

## 6. DB, ERD 및 SQLAlchemy ORM

### 6.1. 데이터를 영속적으로 저장하는 이유

Python 리스트에 보관한 환자 정보는 프로세스 종료 시 사라질 수 있다. 데이터베이스는 데이터를 영속 저장하고, 여러 데이터 사이의 관계와 무결성, 조회 및 트랜잭션을 지원한다.

| 기술 | 구조 | 강점 및 선택 기준 |
|---|---|---|
| CSV / JSON 파일 | 파일 기반 데이터 | 단순 데이터 교환·실험 산출물, 동시 변경과 관계 관리에 한계 |
| SQLite | 임베디드 관계형 DB | 별도 DB 서버 없이 파일로 관리, 로컬 앱·실습·소규모 서비스에 적합 |
| PostgreSQL | 서버형 관계형 DB | 동시성, 제약, 복합 쿼리, JSONB 등 기능, 운영·백업 필요 |
| MySQL/MariaDB | 서버형 관계형 DB | 관계형 데이터 및 웹 서비스, 기존 인프라와 운영 경험 고려 |
| MongoDB | 문서 지향 DB | 유연한 문서 구조, 관계·트랜잭션·쿼리 요구를 별도 검토 |
| Redis | 메모리 중심 데이터 저장소 | 캐시, TTL, 빠른 상태 접근, 영속 저장·내구성 요구에 맞춰 구성 |

SQLite는 오래된 기술이지만 구식이거나 테스트에서만 쓰는 DB가 아니다. [SQLite 공식 사용처](https://www.sqlite.org/whentouse.html)는 로컬 저장과 서버형 DB의 목적 차이를 설명하며, [공식 사용 사례](https://www.sqlite.org/famous.html)는 Chrome, Android, Firefox 등에서의 적용을 소개한다. 쓰기가 많은 다중 서버 서비스에서는 PostgreSQL/MySQL 같은 서버형 DB를 검토한다. SQLite는 DB 파일 단위 쓰기 동시성 제약과 파일 공유 환경의 제한을 고려해야 한다. NoSQL이 SQL을 일괄 대체한 것도 아니다.

### 6.2. ERD(Entity Relationship Diagram)

팀 프로젝트는 users, patients, medical_records, xray_images, ai_analysis_results 등으로 데이터를 분리하였다. 다음은 주요 관계를 학습용으로 단순화한 모델이다. 실제 컬럼·FK·유일성·삭제 규칙은 팀 명세와 구현을 우선한다.

```mermaid
erDiagram
    PATIENTS ||--o{ MEDICAL_RECORDS : has
    MEDICAL_RECORDS ||--o{ XRAY_IMAGES : contains
    MEDICAL_RECORDS ||--o{ AI_ANALYSIS_RESULTS : produces
    USERS o|--o{ XRAY_IMAGES : uploads
    PATIENTS {
        int id PK
        string name
    }
    MEDICAL_RECORDS {
        int id PK
        int patient_id FK
    }
    XRAY_IMAGES {
        int id PK
        string file_path
    }
    AI_ANALYSIS_RESULTS {
        int id PK
        string model_name
        float score
    }
    USERS {
        int id PK
        string hashed_password
        string role
    }
```

- PK(Primary Key): 행을 고유하게 식별한다.
- FK(Foreign Key): 다른 테이블을 참조하고 참조 무결성을 관리한다.
- UNIQUE: 이메일·식별 코드 중복을 제한한다.
- NOT NULL: NULL 저장을 제한한다.
- Index: 검색 성능 향상에 도움을 주지만 저장 및 쓰기 비용이 발생한다.
- 정규화(Normalization): 중복과 갱신 이상을 줄이도록 테이블 구조를 구성한다. 조회 성능을 위해 의도적으로 비정규화하는 경우에는 일관성 유지 방법이 필요하다.

정수 자동 증가 PK와 UUID(Universally Unique Identifier)는 모두 식별자이다. 정수는 작고 단순하며, UUID는 분산 환경에서 ID를 생성하기 유용하다. UUIDv7은 시간 기반 정렬 특성을 제공하지만 ID를 추측하기 어렵게 만드는 것만으로 접근 권한 검사를 대체할 수 없다.

### 6.3. SQL, ORM, SQLAlchemy

ORM(Object Relational Mapping)은 Python 객체와 관계형 테이블을 연결한다. ORM을 사용해도 내부적으로 SQL이 실행되므로 SQL 지식과 실행 계획 이해가 필요하다.

```sql
SELECT id, name FROM patients WHERE id = 101;
```

```python
from sqlalchemy import select
stmt = select(Patient).where(Patient.id == 101)
patient = (await session.execute(stmt)).scalar_one_or_none()
```

| 방법 | 특징 | 유리한 상황 |
|---|---|---|
| Raw SQL | SQL을 직접 작성 | 복잡한 집계·DB 특화 쿼리·정밀 최적화 |
| SQLAlchemy Core | Python 식으로 SQL 구성 | SQL 제어가 중요하고 객체 상태 관리가 불필요한 경우 |
| SQLAlchemy ORM | 객체 매핑, 관계, Unit of Work | 일반적인 업무 CRUD 및 도메인 객체 관리 |
| Django ORM | Django의 통합 데이터 계층 | Django 중심 서비스 |
| SQLModel | SQLAlchemy/Pydantic 개념 연결 | FastAPI에서 모델 정의 중복을 줄이는 방식 검토 |

Raw SQL은 ORM보다 오래되었으나 대체된 기술이 아니다. 복잡한 분석 쿼리에서는 직접 SQL이 적절할 수 있다. 사용자 입력을 문자열로 이어 붙이지 않고 바인딩된 파라미터를 사용하여 SQL injection 위험을 줄인다. ORM도 잘못된 Raw SQL 조합까지 자동 보호하는 것은 아니다.

SQLAlchemy 2.x 스타일은 `select()`와 `Session.execute()` / `scalars()`를 이용한다. 과거 `Session.query()`는 2.x에서 레거시 인터페이스로 남아 있으나 새로운 코드에는 2.x 스타일을 적용하는 것이 합리적이다. [SQLAlchemy 2.0 migration guide](https://docs.sqlalchemy.org/en/20/changelog/migration_20.html)

## 7. Alembic과 데이터베이스 마이그레이션

### 7.1. 목적

CRUD가 레코드 내용을 변경하는 작업이라면 migration은 DB 스키마 자체를 변경하는 작업이다. ORM 모델에 컬럼을 추가한다고 기존 DB에 자동 반영되는 것은 아니다.

```mermaid
flowchart LR
    A[ORM Model 수정] --> B[revision --autogenerate]
    C[(현재 DB schema)] --> B
    B --> D[Migration 스크립트 검토]
    D --> E[upgrade head]
    E --> F[(변경된 DB schema)]
```

```bash
uv run alembic current
uv run alembic revision --autogenerate -m "add blood type"
# alembic/versions/의 upgrade / downgrade 검토
uv run alembic upgrade head
uv run alembic current
uv run alembic heads
```

| 방법 | 역할 | 실무 적용 |
|---|---|---|
| `Base.metadata.create_all()` | 존재하지 않는 테이블 생성 | 초기 실습 DB, 임시 테스트 DB; 일반적인 스키마 변경 이력 관리 아님 |
| Alembic | 버전별 migration 생성·적용 | SQLAlchemy 기반 서비스 |
| Django migrations | Django 모델과 DB 변경 관리 | Django 프로젝트 |
| Flyway / Liquibase | DB migration 관리 | 다양한 언어 및 조직의 SQL migration 관리 |
| 수동 DDL | SQL로 DB 구조 변경 | 특수 데이터 변환 등; 버전·검토·배포 절차가 없으면 추적 어려움 |

Alembic의 autogenerate는 완성된 변경안이 아니라 후보 스크립트를 생성한다. 컬럼 이름 변경이나 데이터 변환, 일부 제약 등은 수동 검토가 필요하다. 운영 DB에서는 백업, 데이터 손실 가능성, 변경 시간, 이전 코드와의 호환성을 확인한다. downgrade도 항상 데이터 복구를 보장하지 않는다. [Alembic autogenerate](https://alembic.sqlalchemy.org/en/latest/autogenerate.html)

Git은 코드 이력, Alembic은 DB 스키마 변경 이력을 관리한다. Git에서 과거 커밋으로 이동한다고 DB가 자동으로 돌아가지는 않는다.

## 8. Session, DI, 트랜잭션 및 비동기 처리

### 8.1. DB 연결 구성 요소

| 용어 | 역할 |
|---|---|
| Engine | DB 연결 획득 및 SQL 실행 기반, dialect/pool 등 관리 |
| Session | ORM 객체 및 트랜잭션 작업 단위 관리 |
| AsyncSession | 비동기 I/O 환경에서 ORM 세션 사용 |
| Session Factory | 요청별 새 세션을 생성 |
| Dependency Injection(DI) | 필요한 세션 및 인증 객체를 외부에서 주입 |

```python
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker
engine = create_async_engine("sqlite+aiosqlite:///./study.db")
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)

async def get_db():
    async with SessionLocal() as session:
        yield session
```

라우터에 `Depends(get_db)`를 지정하면 요청에 필요한 세션을 전달받는다. `AsyncSession`은 상태를 보유하는 작업 단위이므로 서로 다른 동시 작업에서 하나의 세션을 공유하지 않는다.

| 작업 | 비동기 ORM 코드 | 의미 |
|---|---|---|
| Create | `session.add(obj)` | ORM 객체를 세션에 등록 |
| Read | `await session.get(Patient, id)` | PK로 객체 조회 |
| Update | `obj.name = "New"` | 객체의 변경을 추적 |
| Delete | `await session.delete(obj)` | 삭제 예약 및 관련 작업 |
| Flush | `await session.flush()` | 현재 트랜잭션에 SQL 반영 |
| Commit | `await session.commit()` | 트랜잭션 확정 |
| Rollback | `await session.rollback()` | 미확정 변경 취소 |
| Refresh | `await session.refresh(obj)` | DB에서 객체 값 다시 읽기 |

`select()`와 `add()`는 비동기 함수가 아니므로 `await`를 붙이지 않는다. SQLAlchemy가 이미 반환한 결과의 `scalars()`도 일반적으로 즉시 호출한다. 실제 I/O를 수행하는 awaitable에 `await`를 붙인다. `flush`는 `commit`과 다르다.

트랜잭션의 ACID는 Atomicity(원자성), Consistency(일관성), Isolation(격리성), Durability(지속성)를 의미한다. 환자와 진료기록을 함께 저장하는 경우 중간 실패가 불완전한 데이터를 남기지 않도록 작업 경계를 설계한다. DB와 외부 파일 저장소를 함께 변경하는 경우에는 단일 DB 트랜잭션만으로 두 자원의 원자성을 보장할 수 없으므로 정리·재시도·보상 작업 등을 고려한다.

### 8.2. 동기, 비동기, 병렬 처리

| 방식 | 동작 | 적합한 예시 |
|---|---|---|
| 동기 함수 `def` | 호출 결과를 받은 후 이어서 수행 | 동기 SDK, 단순한 작업 |
| 비동기 함수 `async def` | await 지점에서 다른 coroutine 실행 가능 | DB, 외부 HTTP, 네트워크 I/O |
| Thread | 같은 프로세스의 여러 실행 흐름 | blocking I/O, GIL을 해제하는 네이티브 연산 등 |
| Process | 독립 프로세스, 일반적으로 주소 공간 분리 | CPU 집중 작업, 격리; 메모리 복제 고려 |
| GPU batch | 여러 연산을 가속 장치에서 수행 | AI 추론 및 대규모 텐서 연산 |

비동기는 CPU 계산을 자동 병렬화하지 않는다. FastAPI는 일반 `def` 핸들러를 스레드풀에서 처리할 수 있으며, `async def` 안에서 blocking 함수를 직접 호출하면 이벤트 루프를 막을 수 있다. Python GIL의 효과는 런타임 빌드와 연산 구현에 따라 다르다. 무조건 async로 바꾸기보다 실제 라이브러리와 I/O 특성에 맞춘다. [FastAPI async/await](https://fastapi.tiangolo.com/async/), [SQLAlchemy async](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html)

### 8.3. 코루틴, Event Loop 및 asyncio

Coroutine(코루틴)은 실행을 중단하고 이후 재개할 수 있는 실행 단위이다. Python에서 일반적인 `async def` 코루틴 함수를 호출하면 코루틴 객체가 만들어지며, 이를 await하거나 이벤트 루프에 스케줄링해야 본문이 실행된다. Event Loop는 실행 가능한 작업을 관리하고 I/O 대기 중 다른 작업을 진행한다.

~~~python
import asyncio

async def fetch_value(name: str) -> str:
    await asyncio.sleep(1)  # 네트워크 I/O 대기를 모사
    return name

async def main():
    result = await asyncio.gather(
        fetch_value("A"),
        fetch_value("B"),
    )
    print(result)  # ["A", "B"]

if __name__ == "__main__":
    asyncio.run(main())
~~~

두 작업이 각각 1초 동안 비동기 대기를 한다면 이상적인 경우 전체 대기 시간이 약 1초로 겹친다. 이는 실측 결과가 아니라 I/O 동시성을 설명하는 예시이다. `asyncio.run()`은 독립 스크립트의 이벤트 루프 진입점이며 이미 실행 중인 FastAPI 이벤트 루프 내부에서 다시 호출하지 않는다. `asyncio.gather()`는 여러 awaitable을 동시에 진행하고 결과를 입력 순서대로 반환한다. Python 3.11 이상에서는 구조화된 동시성 및 오류 전파 정책을 위해 `asyncio.TaskGroup`도 검토할 수 있다.

| 방식 | 공통 목적 및 차이 |
|---|---|
| await | 비동기 작업 완료를 기다리고 결과를 받음 |
| asyncio.gather | 여러 awaitable의 동시 진행 및 결과 수집 |
| asyncio.TaskGroup | 작업 그룹 생명주기 관리, 실패 시 관련 작업 취소 등 |
| Thread Pool | 블로킹 동기 함수를 다른 스레드에서 실행 |
| Process Pool | 독립 프로세스에서 CPU 작업을 실행; IPC·메모리 비용 고려 |

### 8.4. FastAPI의 스레드풀과 run_in_threadpool

FastAPI의 일반 `def` 경로 함수는 스레드풀에서 실행되며 `async def` 경로 함수는 이벤트 루프에서 실행된다. 비동기 함수 안에서 블로킹 함수(예: `time.sleep()`, 동기 파일 I/O, 긴 추론)를 직접 호출하면 해당 이벤트 루프의 다른 작업까지 지연될 수 있다.

~~~python
from starlette.concurrency import run_in_threadpool

async def run_prediction(image_path):
    # predict_image는 이미 정의된 동기 추론 함수로 가정한다.
    return await run_in_threadpool(predict_image, image_path)
~~~

교육용 폐렴 예측 서비스는 동기 CNN 추론을 `run_in_threadpool()`로 호출한 사례이다. 이를 통해 이벤트 루프가 추론 완료를 기다리는 동안 다른 요청을 처리할 수 있다. 단, 스레드풀은 계산량 자체를 줄이거나 모델의 스레드 안전성을 보장하지 않는다. 스레드풀 포화, CPU 경쟁, GPU 메모리, 공유 모델 상태 및 요청 제한은 별도로 관리한다. Python의 `asyncio.to_thread()`도 블로킹 함수를 스레드로 넘기는 방법이나 실행 환경과 스레드풀 관리 방식이 다를 수 있다.

~~~mermaid
sequenceDiagram
    participant A as FastAPI async handler
    participant T as Thread pool
    participant M as CNN model
    A->>T: await run_in_threadpool
    T->>M: predict_image
    Note over A: 다른 I/O 요청 처리 가능
    M-->>T: 예측 결과
    T-->>A: 결과 반환
~~~

참고: [Python asyncio Tasks](https://docs.python.org/3/library/asyncio-task.html), [FastAPI async](https://fastapi.tiangolo.com/async/), [Starlette Thread Pool](https://www.starlette.io/threadpool/).

### 8.5. Middleware와 응답시간 측정

Middleware(미들웨어)는 요청과 응답의 공통 처리 경로에서 로깅, CORS, 추적 ID, 보안 헤더, 처리시간 등을 처리하는 구성 요소이다. Dependency Injection이 개별 API에 필요한 DB 세션이나 인증 객체를 제공하는 것과 달리 미들웨어는 적용 범위 내의 HTTP 요청을 감싸는 방식이다.

~~~python
import time
from fastapi import FastAPI, Request

app = FastAPI()

@app.middleware("http")
async def add_process_time_header(request: Request, call_next):
    start = time.perf_counter()
    response = await call_next(request)
    response.headers["X-Process-Time"] = str(
        time.perf_counter() - start
    )
    return response
~~~

교육용 프로젝트에서는 비기능 요구사항(NFR)의 응답시간을 확인하기 위해 `X-Process-Time` 헤더를 사용하였다. 단위는 초이다. 스트리밍 응답에서는 이 값이 마지막 바이트 전송 완료 시간과 같지 않을 수 있다. 사용자 체감 응답시간은 네트워크·대기열·브라우저 렌더링까지 포함할 수 있으므로 측정 위치를 명시한다. 운영에서는 지표 집계(p95/p99), 로그 마스킹, 분산 추적을 추가로 고려한다.

참고: [FastAPI Middleware](https://fastapi.tiangolo.com/tutorial/middleware/).

## 9. 인증, 인가 및 User API

### 9.1. 인증·인가·비밀번호 보호

Authentication은 사용자 신원을 확인하고, Authorization은 해당 사용자의 접근 가능 범위를 검증한다. RBAC(Role-Based Access Control)는 역할 단위로 권한을 부여하는 방식이고, ABAC(Attribute-Based Access Control)는 사용자·리소스·환경 속성 등을 이용하여 정책을 판단한다. 로그인 여부만 확인해서는 환자 단위 접근 제어를 충분히 구현할 수 없다.

| 기술 | 목적 | 차이점 |
|---|---|---|
| Hashing | 원본을 직접 저장하지 않고 검증 가능한 값 생성 | 일반적으로 역복원 목적이 아님 |
| Encryption | 비밀 정보를 키로 암호화·복호화 | 복원이 필요한 데이터 보호 |
| Encoding | 데이터를 다른 표현 형식으로 변환 | Base64 등은 비밀 보호가 아님 |
| Argon2id / bcrypt / scrypt | 비밀번호 저장용 느린 해시 | 적절한 salt와 비용 설정 필요 |
| SHA-256 단독 해시 | 범용 해시 | 비밀번호 저장에 단독 적용하기에는 빠른 대입 공격에 취약 |

팀 프로젝트는 Argon2 기반 비밀번호 해싱을 사용하였다. 비밀번호 변경 시 현재 비밀번호 검증, 새 비밀번호 정책 및 기존 인증 토큰의 처리 규칙을 설계한다. [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

### 9.2. JWT와 Session 인증 비교

JWT(JSON Web Token)는 토큰 표현 형식이다. 일반적인 서명형 JWT는 Header, Payload, Signature로 이루어지며 서명은 위변조 확인에 사용한다. Payload는 기본적으로 암호화되어 있지 않다. Session 인증에서는 서버 측 세션 저장소에 상태를 저장하고 클라이언트가 세션 ID를 전달하는 방식이 대표적이다.

| 방법 | 공통점 | 차이 및 적용 |
|---|---|---|
| 서버 측 Session | 로그인 상태 확인 | 즉시 폐기하기 쉽고 브라우저 중심 앱에 편리, 세션 저장소 운영 필요 |
| 서명형 JWT Access Token | 로그인 상태/권한 정보 전달 | 서비스 간 검증 유리, 만료 전 폐기 및 권한 변경 반영 정책 필요 |
| API Key | 호출자 또는 애플리케이션 식별 | 외부 API 인증에 유용, 사용자 로그인이나 세밀한 권한을 자동 구현하지 않음 |
| OAuth 2.0 | 접근 권한 위임 | 토큰 발급 및 권한 위임의 프레임워크, JWT와 같은 데이터 형식이 아님 |
| OIDC | OAuth 2.0 기반 사용자 신원 계층 | 로그인·SSO, ID Token과 Access Token의 목적 구분 |

Cookie는 브라우저의 저장·전달 수단이며 JWT도 Cookie에 담을 수 있다. Session과 Cookie, JWT를 서로 배타적인 개념으로 볼 수 없다. JWT는 모든 서비스를 더 안전하게 만드는 최신 대체재가 아니다. 전통적 서버 세션도 현재 유효한 인증 방식이다.

OAuth 2.0의 최신 보안 권고인 [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html)은 Resource Owner Password Credentials grant를 사용하지 않도록 요구한다. 외부 IdP와 연동하는 신규 로그인에는 Authorization Code + PKCE 및 OIDC를 검토한다. 팀 과제의 자체 로그인 API와 Swagger의 OAuth2PasswordBearer 의존성은 교육용 설계이며, 이를 최신 OAuth 위임 로그인 흐름과 동일하다고 해석하면 안 된다.

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as FastAPI
    participant D as User DB
    B->>A: POST /users/login
    A->>D: 계정 조회 및 비밀번호 해시 검증
    D-->>A: 계정 정보
    A-->>B: Access token + refresh cookie (팀 설계)
    B->>A: GET /users/me + Bearer token
    A->>A: 서명·만료·토큰 유형·권한 검증
    A->>D: 현재 계정 상태 확인
    A-->>B: 공개 가능한 UserResponse
```

Access Token은 API 접근, Refresh Token은 새로운 Access Token 발급에 사용한다. 팀 명세는 Refresh Token을 7일 만료 HttpOnly cookie로 전달하는 방식을 사용했다. 운영에서는 HTTPS, Secure·HttpOnly·SameSite 속성, CSRF 대응, token rotation/revocation, 로그 마스킹 등을 검토한다. Access Token의 TTL 및 저장 위치는 환경과 위험에 따라 결정한다.

### 9.3. 팀 User API (10개)

| Method | Endpoint (prefix `/api/v1`) | 기능 |
|---|---|---|
| POST | `/users/signup` | 회원가입 |
| POST | `/users/login` | 로그인 |
| POST | `/users/refresh` | 토큰 갱신 |
| POST | `/users/logout` | 로그아웃 |
| GET | `/admin/users` | 관리자 회원 목록 |
| PATCH | `/admin/users/role` | 회원 권한 변경 |
| GET | `/users/me` | 본인 정보 조회 |
| PATCH | `/users/me` | 본인 정보 수정 |
| PATCH | `/users/me/password` | 비밀번호 변경 |
| DELETE | `/users/me` | 회원 탈퇴 |

마이페이지 API는 `CurrentUser` 등 공통 인증 의존성을 재사용하여 인증 코드를 중복하지 않고, `UserResponse`로 필요한 정보만 반환한다.

```python
@router.get("/me", response_model=UserResponse)
async def get_me(current_user: CurrentUser):
    return current_user
```

위 코드는 팀 구현 원리를 나타내는 발췌형 예시이며 전체 import와 의존성 구현은 생략하였다. 비밀번호 해시를 API 응답에 포함하지 않고, 권한 변경 및 계정 삭제의 영향을 검토해야 한다. 팀 명세: [5일차 User API](https://github.com/cmj172033/Oz_codingSchool/blob/dev/docs/5%EC%9D%BC%EC%B0%A8_USER_API_%EC%84%A4%EA%B3%84.md).

### 9.4. JWT 발급 시각, 버전 및 무효화

JWT 서명과 만료 시각을 검증하더라도 발급 후 계정 상태가 변경될 수 있다. 예를 들어 로그아웃 시 브라우저에서 토큰을 삭제하는 것만으로는 복사된 기존 access token이 만료 전에 사용되는 것을 막지 못한다.

| 항목 | 역할 |
|---|---|
| sub (Subject) | 토큰의 주체 식별 |
| exp (Expiration Time) | 만료 시각 |
| iat (Issued At) | 발급 시각 |
| jti (JWT ID) | 토큰 고유 식별자(선택) |
| ver | 프로젝트가 정의한 사용자별 토큰 버전 Claim(표준 등록 Claim이 아님) |

회고 기록에서는 계정 삭제 후 식별자가 재사용될 때 과거 토큰이 새 계정에 연결될 수 있는 위험을 확인하고 `iat`와 계정 생성 시각을 비교하는 검증을 적용하였다. 발급·생성 시각의 정밀도, UTC 기준 및 clock skew를 고려해야 하며, 계정 식별자 자체가 재사용되지 않도록 설계하는 것이 우선이다.

`token_version`은 사용자 테이블에 정수를 보관하고 JWT 발급 시 해당 값을 Claim에 포함시키는 방식이다. 토큰 인증 시 DB의 현재 버전과 비교하며 로그아웃 또는 비밀번호 변경 때 원자적으로 증가시키면 이전 버전의 토큰을 무효화할 수 있다. 회고 기록상 8일차에 추가되었다.

~~~mermaid
sequenceDiagram
    participant C as Client
    participant A as Auth API
    participant D as Database
    C->>A: 로그인
    A->>D: 현재 token_version 조회
    D-->>A: 3
    A-->>C: JWT ver=3
    C->>A: 로그아웃
    A->>D: token_version 원자적 증가
    D-->>A: 4
    A-->>C: 응답 및 refresh 쿠키 삭제
    C->>A: 이전 JWT ver=3
    A->>D: 현재 버전 조회
    D-->>A: 4
    A-->>C: 401 (버전 불일치)
~~~

| 무효화 방식 | 선택 기준 |
|---|---|
| 짧은 access token TTL | 구현 단순; 만료 전 즉시 무효화는 어려움 |
| 사용자별 token_version | 전체 사용자 세션을 일괄 무효화; 인증 시 상태 조회 필요 |
| jti 기반 denylist | 개별 토큰 무효화; 저장 공간 및 만료 정리 필요 |
| 서버 세션 저장소 | 세션 단위 제어; 저장소 가용성 및 쿠키 보안 고려 |

로그아웃 정책은 현재 기기만 종료할지 모든 세션을 종료할지 먼저 결정한다. refresh token도 버전·만료·서명을 검증해야 하며, 운영에서는 회전(rotation), 재사용 탐지 및 세션 단위 제어를 고려한다.

### 9.5. 인증 갱신 및 첫 관리자 설정

교육용 서비스의 명세와 회고 기록은 access token 30분, refresh token 7일(HttpOnly Cookie), 로그인 form의 `username` 필드에 이메일을 전달하는 방식을 사용한다. 이는 해당 프로젝트의 계약이며 범용 권장 만료시간은 아니다. 기존 password grant 형태의 로그인 예제를 신규 OAuth 설계의 모범으로 일반화하지 않는다.

토큰 갱신 실패 시 로그아웃 요청에서 다시 401을 받아 갱신을 반복하는 오류를 막기 위해, 프론트는 로그인·갱신·로그아웃 요청 자체를 자동 갱신 대상에서 제외하고 재시도 횟수를 제한한다. 로그아웃은 이미 종료된 세션에도 안전하게 호출할 수 있도록 설계할 수 있다. 인증되지 않은 요청이 다른 사용자의 토큰 버전을 변경할 수 있어서는 안 된다.

첫 관리자 계정은 초기 배포 시 seed 또는 제한된 관리자 CLI로 생성할 수 있다. 실습용 SQLite에서 직접 권한 값을 수정할 경우 SQLAlchemy Enum의 이름/값 저장 방식에 따라 실제 DB 표현을 확인해야 한다. WHERE 조건 누락, 권한 상승 우회, 운영 DB 직접 변경을 방지한다. 일반 가입자는 승인 전 제한된 권한을 부여받도록 설계할 수 있다.

참고: [RFC 7519 JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519), [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html).

## 10. 환자 관리, 진료기록 및 파일 업로드

### 10.1. 비즈니스 로직의 구현

회원 인증이 서비스 접근 조건이라면, 환자 및 진료기록 API는 실제 업무 기능이다. 팀 프로젝트의 6일차 API는 다음과 같이 구성되었다.

| Method | Endpoint (prefix `/api/v1`) | 기능 |
|---|---|---|
| POST | `/patients` | 환자 등록 |
| GET | `/patients` | 환자 목록 및 검색·필터 |
| GET | `/patients/{patient_id}` | 환자 상세 조회 |
| PATCH | `/patients/{patient_id}` | 환자 정보 수정 |
| DELETE | `/patients/{patient_id}` | 환자 삭제 |
| POST | `/medical-records` | 진료기록 등록 및 X-ray 업로드 |
| GET | `/patients/{patient_id}/medical-records` | 환자별 진료기록 목록 |
| GET | `/medical-records/{record_id}` | 진료기록 상세 조회 |

### 10.2. PATCH와 부분 수정

```python
# patient는 기존 ORM 객체, payload는 수정용 Pydantic 모델이라고 가정한다.
changes = payload.model_dump(exclude_unset=True)
for key, value in changes.items():
    setattr(patient, key, value)
await session.commit()
await session.refresh(patient)
```

`exclude_unset=True`는 전송하지 않은 필드를 제외한다. 명시적으로 `null`을 전송한 경우에는 해당 값이 포함되므로 nullable 여부를 별도로 검증한다. 수정 허용 필드를 요청 스키마에 명확히 제한하며 권한, 고유성, 관계 및 상태 제약을 검증한다. PUT은 일반적으로 리소스의 전체 표현을 교체하는 방식이고 PATCH는 부분 변경에 적합하다.

### 10.3. 파일 업로드 및 저장 방식

```mermaid
flowchart TD
    U[브라우저] -->|multipart/form-data| A[FastAPI UploadFile]
    A --> V[파일 크기·형식·권한 검증]
    V --> F[비공개 파일/객체 저장소]
    V --> DB[(DB: 파일 식별자·메타데이터)]
```

| 방식 | 공통점 | 차이 및 선택 기준 |
|---|---|---|
| JSON + Base64 | HTTP로 파일 전달 | 문자열로 인코딩, 크기 증가 및 메모리 부담; 작은 데이터에 제한적으로 고려 |
| multipart/form-data | HTTP로 파일 전달 | 바이너리 파일과 다른 폼 값을 함께 제출, FastAPI UploadFile 활용 |
| DB BLOB | 파일의 영속 저장 | DB 내 일관된 관리 가능, DB 크기·백업 부담 증가 가능 |
| 로컬 파일 시스템 | 파일의 영속 저장 | 간단한 단일 서버 환경, 다중 서버에서 공유 및 백업 문제 |
| 객체 저장소(S3 등) | 파일의 영속 저장 | 대용량·분산 접근에 유용, 별도 접근 정책과 객체 수명 관리 |
| Presigned URL | 객체 저장소에 직접 접근 | 제한된 권한·만료 시간으로 업로드/다운로드, 서버의 파일 중계 부담 감소 |

파일의 MIME type이나 확장자만 신뢰하지 않고 파일 내용과 크기를 검증한다. 파일명 충돌 및 경로 탈출을 방지하고, 의료 영상은 권한이 확인된 요청에만 제공한다. 민감 정보가 포함된 파일을 공개 static 경로로 그대로 제공하면 안 된다. DICOM은 의료영상 교환 및 메타데이터 표준으로, 일반 PNG/JPEG와 목적과 구조가 다르다. 실제 의료 시스템에서는 PACS, DICOMweb 등과의 연계 및 비식별화 정책이 추가로 필요할 수 있다.

### 10.4. 데이터 삭제 정책

회원 탈퇴와 환자 삭제는 서로 다른 업무 규칙이다. 팀 설계에서는 환자와 진료기록 등의 의료 데이터 보존 정책 및 업로더 참조 처리와 회원 계정 삭제를 구분하였다. 삭제 메시지가 실제 삭제 범위를 과장하지 않도록 API 명세, 백엔드, UI를 일치시켜야 한다.

| 정책 | 의미 | 고려사항 |
|---|---|---|
| Hard Delete | 행 자체 삭제 | 복구 어려움, FK 및 연관 파일 정책 검토 |
| Soft Delete | 삭제 플래그/시간 기록 | 조회 필터 일관성, 개인정보 파기와 동일하지 않음 |
| CASCADE | 참조 대상 삭제 시 관련 행 함께 삭제 | 의도치 않은 연쇄 삭제 방지 |
| SET NULL | 참조 대상 삭제 시 FK를 NULL로 변경 | NULL 허용 필요, 기록 보존에 활용 가능 |
| RESTRICT/NO ACTION | 참조 관계가 남으면 삭제 제한 | 사전 정리 및 도메인 정책 필요 |

실제 의료 서비스는 보존 의무, 정보주체 권리, 감사 추적 및 접근 제어를 별도로 검토해야 한다. 교육용 코드에서 적용한 정책을 실제 의료기관의 운영 규칙으로 일반화할 수 없다.

팀 명세: [6일차 환자 관리·진료기록 API](https://github.com/cmj172033/Oz_codingSchool/blob/dev/docs/6%EC%9D%BC%EC%B0%A8_%ED%99%98%EC%9E%90%EA%B4%80%EB%A6%AC_API_%EC%84%A4%EA%B3%84.md)

### 10.5. 파일 저장과 DB 트랜잭션의 일관성

DB 트랜잭션과 파일 시스템의 쓰기는 서로 다른 자원이다. DB `rollback()`이 파일을 자동으로 삭제하지 않으므로 파일 저장 후 DB commit에 실패하면 DB 참조 없이 파일만 남는 Orphan File(고아 파일)이 발생할 수 있다.

회고 기록의 진료기록 등록 흐름은 권한 확인, 입력 검증, 환자 존재 확인, 차트 번호 중복 확인, 실제 이미지 검증, 파일 저장, 진료기록 및 이미지 메타데이터 저장 순서이다. DB 확정 전 실패 시 rollback 및 해당 요청에서 생성한 파일 정리 작업을 수행하는 형태이다.

~~~mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant F as File storage
    participant D as Database
    C->>A: multipart/form-data
    A->>A: 인증 및 파일·입력 검증
    A->>D: 환자 및 차트 번호 확인
    A->>F: 고유 이름으로 이미지 저장
    A->>D: 진료기록과 이미지 정보 저장
    alt DB commit 성공
        D-->>A: 저장 완료
        A-->>C: 201 Created
    else DB commit 확정 전 실패
        A->>D: rollback
        A->>F: 해당 요청의 신규 파일 정리
        A-->>C: 오류 응답
    end
~~~

| 고려 사항 | 이유 |
|---|---|
| UNIQUE 제약 | 사전 중복 조회만으로는 동시 요청 간 경쟁 상태를 방지할 수 없음 |
| 실제 파일 검증 | 확장자 또는 Content-Type만으로 파일 안전성을 보장할 수 없음 |
| 파일 경로 및 크기 제한 | 경로 조작, 저장 공간 고갈 등 방지 |
| 보상 작업 및 정리 재시도 | DB와 파일 시스템 사이의 원자성을 자동 보장할 수 없음 |
| commit 결과 불명확 시 재확인 | 실제 commit 성공 여부를 확인하지 않고 파일을 삭제하면 정상 기록이 손상될 수 있음 |

이는 보상 작업(Compensating Action)의 예시이다. 장기적인 운영에서는 임시 업로드 상태, 정리 작업의 재시도, 정합성 검사, 모니터링 및 보존 정책을 고려한다. 환자 이미지 등 민감한 파일은 인증 없이 공개 정적 파일로 제공하지 않는다.

## 11. AI Model Serving과 모델 평가

### 11.1. 학습된 모델의 서비스화

Training은 모델 파라미터를 학습하는 과정이고 Inference는 학습된 모델을 사용하여 새로운 입력에 대한 출력을 계산하는 과정이다. Serving은 API, 전처리, 추론, 후처리, 결과 전달 및 운영 관리를 포함한다. 모델 파일만 저장했다고 서비스가 완성되는 것은 아니다.

```mermaid
flowchart LR
    A[학습 데이터] --> B[Training]
    B --> C[모델 가중치]
    C --> D[서버 Startup / 모델 로딩]
    E[사용자 X-ray] --> F[전처리]
    F --> G[Inference]
    D --> G
    G --> H[후처리]
    H --> I[예측 결과·메타데이터 저장]
    I --> J[API 응답 / 웹 화면]
```

팀 프로젝트에서는 SimpleCNN 구조와 학습된 가중치를 로딩하고 X-ray 이미지를 흑백 1채널, 128×128 크기로 변환하여 추론하는 방식을 사용하였다. 정확한 정규화 방식, 판정 임계값, 모델 구조는 팀 구현 및 모델 학습 설정을 기준으로 확인한다.

```python
import torch

# SimpleCNN 클래스가 정의되어 있다고 가정한다.
model = SimpleCNN()
state_dict = torch.load("model_state_dict.pth", map_location="cpu", weights_only=True)
model.load_state_dict(state_dict)
model.eval()

# input_tensor는 학습 시 사용한 전처리와 입력 shape에 맞춰 생성한다.
with torch.inference_mode():
    output = model(input_tensor)
```

`model.eval()`은 Dropout 및 BatchNorm 등의 평가 동작을 전환하며, `torch.inference_mode()`는 추론 중 autograd 관련 비용을 줄인다. 둘은 대체 관계가 아니다. 신뢰하지 않는 모델 파일을 역직렬화할 때 발생할 수 있는 보안 위험도 고려한다.

### 11.2. 모델 파일 형식 및 실행 엔진 비교

| 형식/기술 | 역할 | 특징 및 사용처 |
|---|---|---|
| `.pth` / `.pt` | PyTorch 파일에 흔히 사용되는 확장자 | 확장자만으로 전체 모델 객체인지 state_dict인지 알 수 없음 |
| PyTorch `state_dict` | 모델 파라미터와 버퍼 저장 | 동일 구조 코드가 필요, PyTorch 실험·서비스에 유효 |
| PyTorch 전체 모델 저장 | 모델 객체 직렬화 | Python 클래스 구조에 의존, 일반적으로 state_dict가 이식·유지보수에 유리 |
| safetensors | 텐서 저장 형식 | 가중치 로딩 및 공유, 모델 구조와 실행 로직은 별도 필요 |
| ONNX | 신경망 연산 그래프 교환 형식 | 프레임워크·실행 환경 간 이식성, 연산자 지원 및 출력 일치 검증 필요 |
| ONNX Runtime | ONNX 모델 실행 엔진 | CPU/GPU/모바일 등 실행 환경 검토 |
| GGUF | 가중치와 메타데이터를 포함하는 파일 형식 | llama.cpp 생태계의 양자화 LLM 실행에 활용 |
| TensorRT | NVIDIA 중심 추론 최적화 런타임/도구 | 지원 하드웨어와 모델 변환·정확도 검증 필요 |
| Triton Inference Server | 추론 서버 | 여러 백엔드, 모델 서빙 및 스케줄링 기능 |
| vLLM | LLM 추론 엔진 | 생성형 모델의 KV cache, 배치 및 분산 추론 최적화 |

ONNX와 GGUF는 같은 용도의 범용 대체재가 아니다. PyTorch 직접 추론도 여전히 유효하며, 변환 또는 전용 엔진이 항상 더 빠르거나 더 정확한 것은 아니다. 모델 크기, 변환 비용, 하드웨어, 지원 연산, 배포 규모에 맞춰 선택한다. [PyTorch 모델 저장·로딩](https://docs.pytorch.org/tutorials/beginner/saving_loading_models.html), [ONNX Runtime](https://onnxruntime.ai/docs/), [vLLM](https://docs.vllm.ai/en/stable/)

### 11.3. Lifespan 및 모델 재사용

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.model = load_model()  # 모델 로딩 함수는 별도 정의
    try:
        yield
    finally:
        # 실제 모델·연결 자원에 맞춘 종료 처리
        app.state.model = None

app = FastAPI(lifespan=lifespan)
```

`lifespan`은 서버 시작과 종료에 수행하는 작업을 정의한다. 모델을 요청마다 반복 로딩하지 않고 프로세스별로 재사용한다. 워커 프로세스 수를 늘리면 모델 복제에 필요한 메모리도 증가할 수 있다. `@app.on_event("startup")`/`shutdown`은 기존 코드에서 볼 수 있는 이벤트 방식으로, FastAPI 공식 문서는 신규 코드에 lifespan을 권장한다. [Lifespan 공식 문서](https://fastapi.tiangolo.com/advanced/events/)

### 11.4. 팀 예측 API와 결과 재사용

| Method | Endpoint | 역할 |
|---|---|---|
| POST | `/api/v1/medical-records/{record_id}/predict` | 예측 실행 또는 해당 기록·모델의 기존 결과 반환 |
| GET | `/api/v1/medical-records/{record_id}/analyses` | 예측 결과 목록 조회 |

팀 프로젝트에서는 같은 진료기록·같은 모델에 대한 결과를 저장하고 재사용한다. 단순 DB 결과 재사용도 캐시처럼 중복 계산을 줄일 수 있으나 모델 업데이트, 이미지 변경, 전처리 및 임계값 변경 시 캐시 키와 무효화 정책을 고려해야 한다. 동시 중복 요청에 대해서는 DB 유일성 제약과 트랜잭션 등 추가 보호가 필요할 수 있다.

공통 응답 스키마에서는 빈 히트맵 URL을 JSON `null`로 직렬화하였다.

```python
from pydantic import BaseModel, field_serializer

class AnalysisResponse(BaseModel):
    heatmap_url: str | None

    @field_serializer("heatmap_url")
    def empty_heatmap_to_none(self, value: str | None) -> str | None:
        return None if value == "" else value
```

Python의 `None`은 JSON의 `null`로 변환되며 빈 문자열 `""`과 구별된다. 이는 화면에 이미지가 없는 경우를 일관되게 표현하기 위한 응답 계약의 일부이다.

### 11.5. 모델 성능과 서비스 성능

학습 기록에 제시된 수업용 테스트 데이터는 정상 234장, 폐렴 390장으로 총 624장이다. 아래 수치는 기록된 평가 결과를 재정리한 것이며 이 문서 작성 과정에서 모델 평가를 다시 실행하지 않았다.

| 실제 \ 예측 | 정상 | 폐렴 |
|---|---:|---:|
| 정상 | 90 (TN) | 144 (FP) |
| 폐렴 | 7 (FN) | 383 (TP) |

| 지표 | 계산 및 결과 | 과제 목표 |
|---|---|---|
| Recall / Sensitivity | TP / (TP + FN) = 383 / 390 = 98.21% | 90% 이상: 충족 |
| Accuracy | (TP + TN) / 전체 = 473 / 624 = 75.80% | 80% 이상: 미달 |
| Specificity | TN / (TN + FP) = 90 / 234 = 38.46% | 별도 비교 지표 |
| Precision | TP / (TP + FP) = 383 / 527 = 72.68% | 별도 비교 지표 |

민감도가 높더라도 위양성률이 높으면 정확도·특이도가 낮을 수 있다. 별도 평가 기록과의 수치 차이가 있어 데이터셋, 모델 버전 및 판정 규칙을 반드시 명시해야 한다(11.6절 참고). 모델의 출력 점수는 보정된 임상 확률이 아닐 수 있으며 모델 평가와 실제 환자 대상 임상적 유효성은 구분한다.

| 평가 영역 | 지표 예시 | 목적 |
|---|---|---|
| 모델 성능 | Recall, Accuracy, Precision, Specificity, AUROC | 예측 품질 |
| API 성능 | latency, p95/p99 latency, throughput, 오류율 | 서비스 응답과 안정성 |
| 운영 성능 | 가용성, 리소스 사용량, queue length | 운영 가능성과 병목 |
| 임상 유효성 | 외부 검증, 대상군 성능, 임상 워크플로 검증 | 실제 의료 사용의 근거 |

팀의 7일차 문서는 API 응답시간 요구사항과 모델 평가 요구사항을 별도로 다루며, 모델 목표 일부는 미달한 것으로 기록한다. [12/08 모델 서빙 학습 기록](https://github.com/vancouver1126/TIL/blob/main/2026-12-08-fastapi-model-serving.md), [팀 7일차 예측 API 설계](https://github.com/cmj172033/Oz_codingSchool/blob/dev/docs/7%EC%9D%BC%EC%B0%A8_%ED%8F%90%EB%A0%B4%EC%98%88%EC%B8%A1_API_%EC%84%A4%EA%B3%84.md)

### 11.6. 평가 기록의 불일치 및 서비스 성능 측정 사례

별도의 12월 10일 프로젝트 회고 문서에서는 Kaggle test 이미지 624장 평가에 대해 Recall 80.00%, Accuracy 79.49%가 기록되어 있다. 앞 절의 평가 기록과 수치가 다르므로 동일 실험으로 합치거나 한쪽을 최신 정답으로 단정하지 않는다.

| 출처 구분 | Recall | Accuracy | 해석 |
|---|---:|---:|---|
| 기존 학습 가이드의 혼동행렬 기록 | 98.21% | 75.80% | Recall 목표 충족, Accuracy 미달 |
| 12/10 프로젝트 회고의 평가 기록 | 80.00% | 79.49% | 두 목표 미달로 기록 |

두 기록의 정확한 모델 가중치 버전, 데이터 분할·전처리, 클래스 인덱스, 판정 임계값, 평가 스크립트 커밋 및 실행 결과는 대조가 필요하다. 두 기록 모두 표본 수가 624장이므로 서로 다른 데이터셋이라는 사실은 확정할 수 없다. 혼동행렬을 제공하지 않은 두 번째 기록에 대해 임의로 TP/FP를 역산하여 추가하지 않는다.

회고 문서에는 새 예측 최대 0.0147초, 결과 재사용 0.0040초, 통합 테스트 10/10 통과가 보고되어 있다. 해당 측정 환경·샘플·부하 범위에서 기록된 수치이며 동시 사용자 부하, 운영 SLA 및 임상 성능을 입증하지 않는다. 이 문서 보완 과정에서 재실행하거나 독립 검증한 수치는 아니다.

## 12. Frontend 통합 및 테스트

### 12.1. 브라우저와 Backend의 연결

HTML은 화면의 구조, CSS는 스타일, JavaScript는 상태 변경·이벤트 처리·API 호출을 담당한다. DOM(Document Object Model)은 브라우저가 문서 내용을 표현하고 코드로 접근하도록 제공하는 구조 및 인터페이스이다.

```mermaid
sequenceDiagram
    actor U as 사용자
    participant F as JavaScript
    participant A as FastAPI
    participant DB as Database
    U->>F: 환자 상세 클릭
    F->>A: GET /api/v1/patients/{id}
    A->>A: 인증·인가, Path 검증
    A->>DB: 환자 조회
    DB-->>A: DB 객체
    A-->>F: 200 / JSON
    F->>F: 응답 확인 및 DOM 업데이트
    F-->>U: 환자 정보 표시
```

```html
<span id="patientName"></span>
```

```javascript
async function getPatient(patientId, accessToken) {
    const response = await fetch(
        `/api/v1/patients/${encodeURIComponent(patientId)}`,
        {
            headers: { Authorization: `Bearer ${accessToken}` }
        }
    );
    if (!response.ok) {
        throw new Error(`Patient request failed: ${response.status}`);
    }
    const patient = await response.json();
    document.querySelector("#patientName").textContent = patient.name;
}
```

`fetch()`는 네트워크 오류 등의 경우 reject되지만 HTTP 404, 500 응답 자체는 보통 정상적으로 Response를 반환하므로 `response.ok`를 별도로 검사한다. 204 응답에는 본문이 없으므로 무조건 `response.json()`을 호출하면 안 된다. 에러 상태와 성공 상태를 명확하게 구분한다.

### 12.2. 프론트엔드 기술의 비교

| 기술 | 공통점 | 특징 및 선택 기준 |
|---|---|---|
| Vanilla JavaScript | 웹 화면 제어 | 의존성이 작고 동작 이해에 좋음; 복잡한 상태·컴포넌트 관리 비용 증가 |
| React / Vue / Svelte | 사용자 인터페이스 개발 | 컴포넌트 기반 UI, 상태 관리 및 생태계; 빌드 도구와 팀 역량 고려 |
| SSR (Server-Side Rendering) | HTML 화면 제공 | 서버에서 HTML 생성, 초기 화면·SEO 및 서버 부하 고려 |
| CSR/SPA (Client-Side Rendering / Single-Page Application) | 화면 제공 | 브라우저에서 UI 상태와 페이지 전환, API 호출 중심; 초기 로딩 및 라우팅 고려 |
| Fetch API | HTTP 요청 | 브라우저 표준 인터페이스, 상태 코드 직접 처리 |
| Axios | HTTP 요청 | 라이브러리 기반, interceptor 및 요청 설정 등의 편의 기능 |
| Streamlit / Gradio | Python 기반 UI 제공 | 데이터·AI 데모의 빠른 구현, 복잡한 업무 UI·권한·운영 구조에는 별도 검토 |

Vanilla JavaScript와 서버 렌더링은 폐기된 방식이 아니다. React는 JavaScript를 대체하는 언어가 아니라 UI 개발 라이브러리이다. SSR과 SPA도 함께 사용할 수 있다. 팀 프로젝트처럼 기존 HTML과 JavaScript 템플릿이 있는 경우 프레임워크 도입 없이 API 연결을 개선하는 것이 합리적일 수 있다.

### 12.3. 명세서·Backend·Frontend의 일치

| 비교 항목 | 확인 사항 |
|---|---|
| Path/Method | 명세와 실제 라우터 및 호출 주소 일치 |
| Request | Body/Query/Path/Header 및 자료형, null 허용 여부 |
| Response | 스키마, 필드 의미, 상태 코드, 오류 형식 |
| 인증/인가 | 로그인, 역할, 만료·재발급, 로그아웃 동작 |
| UI 표시 | 빈 값, 로딩, 오류, 삭제 범위 등의 표현 일치 |

성별 필드에 `null`이 올 수 있는 API에서 `gender === 'male' ? '남성' : '여성'`을 사용하면 미등록 값이 여성으로 표시된다. 아래는 값의 의미를 구분하는 수정 예시이다.

```javascript
const genderLabel = patient.gender === "male" ? "남성"
    : patient.gender === "female" ? "여성"
    : "미등록";
```

팀 문서에서는 8일차에 20개 API의 화면 연동을 점검하였다. 일부 항목에는 경고가 기록되어 있으므로 모든 정상·실패 경로가 완전히 검증되었다고 해석하지 않는다. [8일차 실행화면 및 점검표](https://github.com/cmj172033/Oz_codingSchool/blob/dev/docs/8%EC%9D%BC%EC%B0%A8_%EC%95%B1_%EC%8B%A4%ED%96%89%ED%99%94%EB%A9%B4.md)

### 12.4. 테스트 도구와 방법

| 구분 | 도구/방법 | 검증 목적 |
|---|---|---|
| 수동 API 테스트 | Swagger UI, curl, Postman | 요청 형식 및 응답 확인 |
| Unit Test | pytest | 개별 함수·규칙 검증 |
| API/Integration Test | pytest, TestClient, HTTPX | API 및 DB/의존성 연계 검증 |
| E2E (End-to-End) | Playwright, Selenium | 실제 브라우저 사용자 흐름 |
| Performance Test | Locust, k6 | 부하에 따른 응답시간·처리량·실패율 |
| Contract Test | OpenAPI 기반 검증 등 | 소비자와 제공자의 데이터 계약 유지 |

Swagger UI는 OpenAPI 명세를 바탕으로 요청을 실행할 수 있는 인터페이스이며 테스트 자동화 도구의 완전한 대체재가 아니다. OpenAPI는 API 계약의 표준 형식이고 Swagger UI는 이를 표시하는 도구이다. 실제 브라우저 개발자 도구의 Network 탭에서 요청 주소, HTTP method, Status, Request Payload, Response를 확인하면 프론트 오류와 백엔드 오류를 분리할 수 있다. 토큰 및 민감 정보는 캡처에서 제거한다.

### 12.5. 실제 프로젝트에서 확인된 계약 불일치와 보안 개선

기존 화면이 이미 제공된 경우 API 명세는 화면의 기대 동작과 서버의 실제 동작을 함께 검증해야 한다. 회고 문서의 문제와 해결 방향을 일반화하면 다음과 같다.

| 문제 | 대응 또는 설계 기준 |
|---|---|
| 로그인 방식 불일치 | JSON과 form 요청 방식의 차이를 확인하고 API 계약 통일 |
| 응답 키 불일치 | message/detail 등 오류 형식을 일관되게 정의 |
| 현재 비밀번호 불일치와 정책 위반 혼동 | 프로젝트에서 403과 400을 구분; 범용 필수 규칙은 아님 |
| 빈 PATCH 및 허용하지 않은 필드 | 각각 400, 422로 처리한 프로젝트 계약; 스키마에서 수정 가능 필드 제한 |
| 차트 번호 중복 | 409 처리 및 DB 유일성 제약 검토 |
| 사용자 탈퇴와 의료기록 보존 | 업로더 참조를 SET NULL로 변경하고 기록 보존 정책 별도 적용 |
| 토큰 갱신·로그아웃 반복 | 재시도 횟수 제한 및 인증 엔드포인트 예외 처리 |
| 예측 버튼 연속 클릭 | 버튼 잠금·진행 표시와 서버 측 중복 요청 방지 |
| 시간 표시 불일치 | 저장 기준(예: UTC)과 화면 표시 타임존 분리 |
| HTML에 사용자 입력 삽입 | 안전한 DOM API, 출력 인코딩 또는 검증된 sanitizer 사용 |

XSS(Cross-Site Scripting)는 신뢰하지 않는 데이터가 실행 가능한 스크립트로 해석되는 문제이며 CORS(Cross-Origin Resource Sharing)는 브라우저의 cross-origin 요청/응답 접근 정책이다. CORS가 XSS를 차단하거나 서버 인증을 대체하지는 않는다. CSRF(Cross-Site Request Forgery)는 사용자의 인증 정보가 자동으로 포함되는 요청을 악용하는 문제로, 쿠키 기반 인증에서 별도의 방어가 필요하다.

~~~javascript
// 신뢰하지 않는 값을 문자열로 표시하는 학습 예시
const name = document.querySelector("#patientName");
name.textContent = patient.name;
// innerHTML에 환자 입력값을 그대로 연결하지 않는다.
~~~

통합 테스트에서는 UI 결과만 확인하지 않고 개발자 도구 Network의 실제 method, URL, 응답 코드·본문도 대조한다. 테스트 데이터에는 실제 환자 정보와 인증 토큰을 포함하지 않는다.

참고: [OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html), [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS).

## 13. LLM, 토큰 및 로컬 추론

이 장부터는 팀 폐렴 웹 애플리케이션과 별도의 LLM 확장 학습이다. 폐렴 예측 서비스에 LLM이 통합되었다는 의미는 아니다.

### 13.1. CNN과 LLM의 서빙 특성

| 구분 | CNN 기반 분류 모델 (프로젝트 실습) | 생성형 LLM (확장 실습) |
|---|---|---|
| 입력 | 이미지 텐서 | 토큰으로 변환된 텍스트 |
| 출력 | 클래스·점수 | 텍스트 토큰 시퀀스 |
| 추론 특성 | 보통 단일 forward 기반 분류 | 초기 입력 처리 후 토큰별 autoregressive 생성 |
| 주요 자원 | 모델 가중치, 활성값, 입력 배치 | 모델 가중치, 활성값, KV Cache, 컨텍스트 |
| API 형태 | 일반 JSON 응답 | 일반 JSON 또는 Streaming |
| 운영 평가 | 이미지별 latency, 정확도 | TTFT, tokens/s, 동시 시퀀스, 응답 품질 |

LLM(Large Language Model)은 대규모 언어 모델이다. GPT(Generative Pre-trained Transformer)와 같은 decoder-only Transformer는 앞선 문맥을 기반으로 다음 토큰의 분포를 계산하는 방식으로 텍스트를 생성한다. Transformer 전체가 모두 같은 구조나 생성 방식을 사용하는 것은 아니다.

```mermaid
flowchart LR
    A[입력 텍스트] --> B[Tokenizer]
    B --> C[Token IDs]
    C --> D[Embedding]
    D --> E[Transformer]
    E --> F[다음 토큰 확률 분포]
    F --> G[Sampling / Decoding]
    G --> H[출력 토큰]
    H -->|생성 반복| E
```

Attention은 입력의 관계를 기반으로 정보를 조합한다. Query, Key, Value는 관련도 계산과 정보 집계에 사용되는 벡터이다. Self-Attention에서는 같은 시퀀스에서 Q/K/V를 생성한다. [Vaswani et al., Attention Is All You Need (2017)](https://arxiv.org/abs/1706.03762)

### 13.2. 하드웨어 및 양자화

| 용어 | Full Name | 역할 |
|---|---|---|
| CPU | Central Processing Unit | 일반 연산 및 제어 |
| GPU | Graphics Processing Unit | 대규모 병렬 연산 |
| RAM | Random Access Memory | 실행 중 데이터 및 모델 저장 |
| VRAM | Video Random Access Memory | GPU가 사용하는 메모리 |
| HBM | High Bandwidth Memory | 높은 메모리 대역폭 제공 |
| SSD | Solid State Drive | 모델 파일 및 데이터의 지속 저장 |
| UMA | Unified Memory Architecture | Apple Silicon 등에서 CPU/GPU가 통합 메모리를 활용하는 구조 |

용량(Capacity), 대역폭(Bandwidth), 지연시간(Latency)은 다른 성능 지표이다. 저장 용량이 충분하다고 연산 또는 전송 속도가 항상 빠른 것은 아니다. LLM 추론의 병목은 모델과 실행 환경에 따라 메모리 대역폭·용량·계산량 등에서 발생할 수 있다.

가중치만 저장할 때의 이론적 크기(십진 GB)는 다음과 같다.

`파라미터 수 × 파라미터당 비트 수 ÷ 8`

| 파라미터 수 | FP32 (32-bit) | FP16/BF16 (16-bit) | 8-bit | 4-bit |
|---|---:|---:|---:|---:|
| 1B | 4 GB | 2 GB | 1 GB | 0.5 GB |
| 7B | 28 GB | 14 GB | 7 GB | 3.5 GB |

실제 양자화 파일은 혼합 정밀도, 메타데이터, 양자화 보조 데이터 등을 포함하며 추론 중 KV Cache 및 작업 버퍼도 필요하다. Quantization은 표현 정밀도를 줄이는 방법으로 메모리와 전송량을 절감할 수 있지만 품질 저하 또는 하드웨어별 성능 차이가 발생할 수 있다. Distillation(지식 증류)은 교사 모델의 지식을 더 작은 학생 모델에 학습시키는 방식이며 Pruning(가지치기)은 모델의 일부 연결이나 구조를 제거하는 방식이다. 이들은 양자화와 목표가 일부 겹치지만 작동 원리가 다르다.

### 13.3. Local LLM의 실행

```python
from llama_cpp import Llama

llm = Llama(
    model_path="./models/Llama-3.2-1B-Instruct-Q4_K_M.gguf",
    n_ctx=4096,
    n_threads=2,
    verbose=False,
    chat_format="llama-3",
)
```

실습 모델은 Llama 3.2 1B Instruct의 GGUF 양자화 모델이다. `n_ctx`는 컨텍스트 예산, `n_threads`는 주요 CPU 추론 스레드 수, `chat_format`은 대화 메시지의 입력 변환 형식을 의미한다. 실제 모델의 템플릿 및 runtime 설정에 맞춰 확인해야 한다.

| 도구 | 역할 | 적용 기준 |
|---|---|---|
| llama.cpp / llama-cpp-python | GGUF 모델 추론 / Python 바인딩 | 로컬·엣지·개발 환경의 직접 실행 |
| Ollama | 로컬 모델 관리 및 API | 다운로드·실행·API 이용의 편의성 |
| Transformers | 모델 로딩 및 추론·학습 라이브러리 | 모델 실험, 다양한 모델 및 프레임워크 |
| vLLM | 전용 LLM 추론 엔진 | 동시 요청과 GPU 추론 처리량이 중요한 서비스 |
| Managed LLM API | 원격 모델 호출 | 모델 인프라 직접 운영을 줄일 수 있으나 비용·데이터 전송·정책 고려 |

llama.cpp가 vLLM으로 대체된 것은 아니다. 소형 로컬 추론과 대규모 동시 GPU 추론의 목적이 다르다. Apple Silicon의 네이티브 Metal 가속을 활용하는 경우 로컬 환경이 적합할 수 있다.

### 13.4. Token Management, Context Window, KV Cache 및 RAG

토큰은 모델이 처리하는 텍스트 단위로 JWT 인증 토큰과 다르다. 토큰 수는 문자 수와 같지 않으며 모델의 tokenizer와 언어에 따라 달라진다.

```python
count = len(llm.tokenize("Python이란 무엇인가?".encode("utf-8")))
```

실습 컨텍스트 4096, 최대 생성 토큰 256의 경우 입력 예산은 이론적으로 최대 3840 토큰이다. 실제 입력에는 시스템 프롬프트, 대화 이력, 현재 질문과 채팅 템플릿의 특수 토큰이 포함된다. 출력의 실제 토큰 수는 256보다 작을 수 있지만 최대 길이를 확보하려면 예산을 미리 관리한다.

| 기술 | 해결 문제 | 차이점 |
|---|---|---|
| Context Window | 한 번에 처리할 수 있는 문맥 범위 | 모델·엔진 설정에 의존 |
| Sliding Window (대화 이력 관리) | 오래된 대화를 제거하여 입력 제한 | 단순하고 비용 예측 가능, 문맥 손실 |
| Summarization | 이전 대화 압축 | 일부 의미 손실 및 요약 오류 가능 |
| KV Cache (Key-Value Cache) | 이전 토큰의 attention K/V 재계산 감소 | 추론 엔진 내부 캐시, 사용자 대화 저장과 별개 |
| Prefix/Prompt Cache | 동일 접두 입력 처리의 재사용 | 실제 지원 방식과 적중 조건에 따라 비용·속도 개선 |
| RAG (Retrieval-Augmented Generation) | 관련 외부 지식 검색 및 입력 제공 | 모델 가중치를 변경하지 않으며 검색 정확도·문서 출처 중요 |
| Fine-tuning | 모델의 파라미터를 학습으로 조정 | 학습 데이터 및 평가 필요, 최신 정보 조회의 직접 대체재 아님 |

단순 전역 `context` 리스트를 다중 사용자에게 공유하면 대화 내용이 섞이거나 노출될 수 있다. 사용자 및 대화별 세션을 관리하며 같은 대화에 대한 동시 요청 순서도 제어한다. 긴 입력, 대화 취소, 추론 실패, 이력 만료 및 보존 정책을 함께 설계한다.

```python
# 단일 사용자 학습용 대화 횟수 제한 예시.
# 시스템 메시지 + 정상적으로 교대하는 user/assistant 메시지 + 현재 질문을 가정한다.
MAX_HISTORY = 5
if len(context) > 2 * MAX_HISTORY + 2:
    context[:] = [context[0]] + context[-(2 * MAX_HISTORY + 1):]
```

이는 대화 횟수 기준이며 정확한 토큰 제한은 보장하지 않는다. 실제 토큰 계산에는 모델에 전달되는 전체 채팅 템플릿을 반영해야 한다.

### 13.5. Context와 장기 Memory

Context는 현재 추론 요청에 모델이 참고할 수 있는 입력 정보이고, 장기 Memory는 여러 세션에 걸쳐 저장하고 선택적으로 검색·활용하는 정보이다. 모델 가중치, 대화 기록, KV cache, 외부 메모리 저장소는 서로 다른 구성 요소이다.

| 구성 요소 | 의미 |
|---|---|
| 대화 이력 | user/assistant 메시지의 기록 |
| Context Window | 한 추론에서 처리할 수 있는 토큰 범위 |
| 장기 Memory | 사용자 또는 업무 정보의 지속 저장 및 필요 시 검색 |
| KV Cache | 추론 중 이전 토큰의 K/V 연산 재사용 |
| RAG | 외부 자료를 검색하여 관련 정보를 현재 입력으로 제공 |

대화 이력을 전역 리스트 하나로 저장하면 다중 사용자 간 정보 유출 및 동시성 문제가 생긴다. 사용자·대화 ID 단위의 저장, 접근 권한, 이력 만료 및 삭제 정책을 분리하고, 요약이나 검색으로 필요한 맥락을 구성한다. 장기 Memory가 반드시 모든 기록을 그대로 모델에 넣는 것을 의미하지 않는다.

## 14. LLM API, Structured Outputs 및 Streaming

### 14.1. 로컬 추론과 원격 API

| 구분 | Local LLM | Remote LLM API |
|---|---|---|
| 추론 위치 | 자체 컴퓨터 또는 서버 | API 제공자의 서버 |
| 자원 관리 | 모델·하드웨어 직접 관리 | 제공자 인프라 사용 |
| 비용 | 하드웨어·전력·운영 비용 | 요청량 및 모델 등에 따른 API 비용 |
| 지연 | 로컬 처리 및 모델 성능 영향 | 모델 처리 및 네트워크 지연 |
| 데이터 | 자체 환경에서 관리할 수 있음 | 외부 전송 및 공급자 정책 검토 |
| 선택 | 오프라인·보안·제어 요구 | 빠른 서비스 개발, 모델 관리 부담 절감 |

로컬 실행도 서버 운영·로그·데이터 보안이 자동으로 보장되는 것은 아니다. 원격 API 사용 시 환자 정보 및 연구 기밀을 그대로 외부로 전달하지 않도록 비식별화, 계약 및 정책 검토가 필요하다.

### 14.2. OpenAI API 구조와 SDK

FastAPI는 브라우저에 대해서는 서버이지만 외부 OpenAI API에 대해서는 클라이언트이다.

```mermaid
sequenceDiagram
    participant B as Browser
    participant F as FastAPI
    participant O as Remote LLM API
    B->>F: POST /chat-gpt
    F->>O: 모델·프롬프트·API 인증
    O-->>F: Structured JSON 또는 stream 이벤트
    F-->>B: 응답 또는 SSE
```

Responses API는 OpenAI가 신규 통합에 권장하는 API이다. Chat Completions API도 문서화되어 있으며 기존 코드와 호환되는 상황에서 사용될 수 있다. `llama_cpp.create_chat_completion()`과 원격 OpenAI API의 호출 형태가 비슷해도 서로 다른 SDK와 실행 환경이다. [Responses API migration](https://developers.openai.com/api/docs/guides/migrate-to-responses)

```python
from openai import AsyncOpenAI
from pydantic import BaseModel, Field
from config import settings

client = AsyncOpenAI(api_key=settings.openai_api_key)

class OpenAIResponse(BaseModel):
    result: str
    keywords: list[str] = Field(description="주요 키워드 3개")
    confidence: float = Field(description="모델 자체 평가값, 0~1")
```

Structured Outputs는 정해진 스키마에 부합하는 응답을 생성하도록 하는 기능이다. 일반 JSON mode는 JSON 문법 유효성과 스키마 일치 보장의 범위가 다르다. Structured Outputs도 사실 정확도, 답변의 안전성 또는 모델 자체 평가값의 통계적 보정을 보장하지 않는다. 설명 문자열만으로 키워드 수와 수치 범위를 강제하지 않으며 사용 모델의 JSON Schema 지원 범위와 Pydantic의 후속 검증을 확인한다. [Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs)

### 14.3. Streaming과 Generator

`return`은 일반 함수의 종료와 결과 반환에 사용된다. `yield`가 포함된 generator 함수는 호출 시 generator 객체를 반환하며, 순회하는 동안 값을 단계적으로 생성한다. `async def` 내부에서 `yield`를 사용하면 async generator가 된다.

```python
# 로컬 모델의 단일 사용자 추론 예시

def token_generator(llm, messages):
    for chunk in llm.create_chat_completion(
        messages=messages,
        stream=True,
        max_tokens=256,
    ):
        token = chunk["choices"][0]["delta"].get("content")
        if token:
            yield token
```

생성된 조각은 반드시 실제 토큰 하나와 일치하지는 않는다. 대화 기록을 유지하려면 생성된 내용을 누적하고 정상 완료 시 assistant 메시지로 저장한다. 사용자가 중간에 연결을 끊거나 모델에서 오류가 발생하는 경우 이력 처리 정책을 정의한다.

### 14.4. FastAPI + OpenAI Structured Streaming 예시

```python
import json
from fastapi import FastAPI, Body
from fastapi.responses import StreamingResponse
from pydantic import BaseModel, Field
from openai import AsyncOpenAI
from config import settings

app = FastAPI(title="LLM API")
client = AsyncOpenAI(api_key=settings.openai_api_key)

class OpenAIResponse(BaseModel):
    result: str
    keywords: list[str] = Field(description="주요 키워드 3개")
    confidence: float = Field(description="모델 자체 평가값")

@app.post("/chat-gpt")
async def call_chat_gpt(user_prompt: str = Body(embed=True)):
    async def event_generator():
        async with client.responses.stream(
            model="gpt-4.1-mini",
            input=[
                {"role": "system", "content": "한 줄로 짧게 답변한다."},
                {"role": "user", "content": user_prompt},
            ],
            text_format=OpenAIResponse,
        ) as stream:
            async for event in stream:
                if event.type == "response.output_text.delta":
                    data = json.dumps({"delta": event.delta}, ensure_ascii=False)
                    yield f"data: {data}\n\n"

    return StreamingResponse(event_generator(), media_type="text/event-stream")
```

`client.responses.parse()`는 비스트리밍 응답 파싱에 사용하며, 위 스트리밍 예시는 `async with client.responses.stream()`과 `async for`를 사용한다. `delta`에는 생성 중인 JSON 문자열 조각이 포함될 수 있으므로 각 조각을 최종 JSON 객체로 처리해서는 안 된다. 실제 운영에서는 final response, 오류·거절·불완전 출력, 연결 해제 및 API 제한을 처리한다. 모델명은 수업 실습값이며 현재 모델 접근 가능 여부는 계정과 API 환경을 확인해야 한다. 코드의 실제 API 호출은 이 문서 작성 시 검증하지 않았다. [OpenAI Streaming](https://developers.openai.com/api/docs/guides/streaming-responses)

```bash
# 서버를 별도 터미널에서 시작한 뒤 macOS/zsh에서 실행
curl -N -X POST http://127.0.0.1:8000/chat-gpt \
  -H 'Content-Type: application/json' \
  -d '{"user_prompt":"FastAPI의 역할은 무엇인가?"}'
```

### 14.5. 일반 HTTP, Polling, SSE 및 WebSocket 비교

| 방식 | 데이터 흐름 | 특징 및 사용처 |
|---|---|---|
| 일반 HTTP 응답 | 요청 후 응답 | CRUD 및 짧은 추론; 단순한 계약 |
| Polling | 클라이언트가 반복 요청 | 간단한 작업 상태 확인; 빈번한 요청 비용 |
| Long Polling | 서버가 변경 또는 타임아웃까지 응답 대기 | 기존 HTTP 호환; 연결 관리 비용 |
| SSE (Server-Sent Events) | 서버에서 클라이언트로 이벤트 스트림 | LLM 답변, 알림, 진행률; 기본적으로 단방향 |
| WebSocket | 양방향 지속 연결 | 실시간 채팅, 공동 편집, 음성 등 쌍방향 상호작용 |
| gRPC Streaming | RPC 기반 스트림 | 서비스 간 typed streaming, 클라이언트 호환 고려 |

SSE는 `text/event-stream` 형식과 `data:` 및 빈 줄 등 이벤트 프레이밍을 사용한다. 브라우저 `EventSource`는 일반적으로 GET 요청으로 연결하므로 POST `/chat-gpt`의 SSE 응답을 읽으려면 `fetch()`와 ReadableStream 및 이벤트 파싱 등을 사용한다. WebSocket을 사용하는 것이 항상 더 현대적이거나 효율적인 것은 아니며 필요한 방향성 및 연결 운영 비용에 따라 선택한다. [MDN SSE](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events), [MDN WebSocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)

### 14.6. Generator 생명주기와 StopIteration

~~~python
def token_generator():
    yield "A"
    yield "B"
    yield "C"

gen = token_generator()
print(next(gen))  # A
print(next(gen))  # B
print(next(gen))  # C
try:
    next(gen)
except StopIteration:
    print("생성 완료")
~~~

Generator 함수 호출은 실행 상태를 가진 iterator를 만들고, `next()`는 다음 yield까지 실행한다. 모든 값이 소진되면 `StopIteration`으로 종료를 알린다. 일반적인 for 문은 이를 처리하며, async generator에는 `anext()`와 `StopAsyncIteration`이 대응한다. StreamingResponse는 iterator/async iterator를 소비하여 데이터를 순차 전송한다. 토큰 하나와 네트워크 청크 하나가 반드시 일대일 대응하는 것은 아니다.

### 14.7. TTFT와 LLM 서빙 성능

| 지표 | 정의 |
|---|---|
| TTFT (Time To First Token) | 요청 시작에서 최초 출력 토큰까지의 시간 |
| TPOT (Time Per Output Token) | 첫 토큰 이후 출력 토큰당 평균 시간(측정 규칙 명시) |
| TPS (Tokens Per Second) | 단위 시간당 토큰 생성량; 요청별 또는 시스템 전체 구분 |
| E2E Latency | 요청 시작에서 전체 응답 완료까지의 시간 |
| Throughput | 단위 시간당 처리한 요청 또는 토큰 수 |

예를 들어 1초에 첫 토큰을 받고 그 후 4초 동안 20개 토큰을 추가 생성하면, 이후 토큰 기준 TPOT는 0.2초, 생성 속도는 5 tokens/s이다. 전체 지연은 약 5초이다. 이 수치는 설명용 가상값이다.

Streaming은 첫 결과를 사용자에게 일찍 전달하는 방식이며 총 연산량이나 E2E Latency가 반드시 줄어들지는 않는다. Batch inference(여러 요청 묶기)와 non-streaming 응답(한 번에 결과 전송)은 서로 다른 개념이다. 대기열, prefill/decode, 네트워크 및 측정 위치를 고려한다.

### 14.8. Streaming 이후 최종 Structured Output 처리

앞의 스트리밍 예시는 생성 중 delta를 전달한다. 생성이 완료된 뒤 SDK가 제공하는 최종 파싱 결과를 별도 이벤트로 전송하면 화면의 실시간 표시와 최종 구조화 데이터 저장을 구분할 수 있다. 다음은 앞 절의 `event_generator()` 내부를 확장하는 예시이며 `client`, `OpenAIResponse`, `user_prompt`, `json`은 앞 절과 같이 정의되어 있다고 가정한다.

~~~python
async def event_generator():
    async with client.responses.stream(
        model="gpt-4.1-mini",
        input=user_prompt,
        text_format=OpenAIResponse,
    ) as stream:
        async for event in stream:
            if event.type == "response.output_text.delta":
                data = json.dumps({"delta": event.delta}, ensure_ascii=False)
                yield f"event: delta\ndata: {data}\n\n"

        final_response = await stream.get_final_response()
        parsed = final_response.output_parsed
        if final_response.status == "completed" and parsed is not None:
            data = parsed.model_dump_json()
            yield f"event: final\ndata: {data}\n\n"
        else:
            data = json.dumps({"detail": "구조화 응답을 얻지 못했다."})
            yield f"event: incomplete\ndata: {data}\n\n"
~~~

~~~mermaid
sequenceDiagram
    participant C as Client
    participant F as FastAPI
    participant O as OpenAI API
    C->>F: POST /chat-gpt
    F->>O: responses.stream
    loop 생성 중
        O-->>F: output_text.delta
        F-->>C: SSE delta
    end
    O-->>F: 최종 응답
    F->>F: 상태 확인 및 output_parsed 추출
    F-->>C: final 또는 incomplete 이벤트
~~~

완성된 객체가 없거나 응답이 거절·중단될 수 있으므로 None 및 상태를 확인한다. 실제 운영에서는 네트워크 예외, 취소 및 SDK 버전별 동작을 추가 처리하고 스트림이 시작된 뒤 HTTP 상태 코드 변경이 제한되는 점을 고려한다. 이 코드는 실습 API의 호출을 재현한 예시이며 실제 OpenAI API 호출을 수행하지 않았다. `/chat` 또는 `/chats` 등 경로는 실제 실행 코드와 일치시켜야 한다.

## 15. 동시성, Queue 및 확장 가능한 추론

### 15.1. 웹 서버와 단일 LLM 객체의 처리 특성

웹 서버는 여러 사용자 요청을 동시에 받을 수 있다. 그러나 공유되는 로컬 Llama 객체가 여러 추론을 안전하게 동시에 수행할 수 있다고 가정하면 안 된다. 같은 모델 가중치를 사용하더라도 내부 컨텍스트, KV cache 및 추론 상태 관리가 구현에 따라 공유될 수 있다.

```mermaid
flowchart TD
    A[사용자 A] --> W[FastAPI]
    B[사용자 B] --> W
    C[사용자 C] --> W
    W --> Q[동시 요청 제어 / 대기열]
    Q --> M[공유 모델 또는 모델 서버]
    M --> Q
```

| 기술 | 목적 | 주의점 |
|---|---|---|
| Lock / Mutex | 한 번에 하나의 작업만 자원 접근 | 처리량 증가가 목적이 아님; 순서 보장과 동일하지 않음 |
| Semaphore | 동시에 허용할 작업 수 제한 | 실제 GPU·메모리 및 외부 API 제한 고려 |
| Queue | 요청을 보관하고 처리 순서·대기 관리 | 대기시간, 만료, 장애·재시도 정책 필요 |
| Batch Inference | 여러 입력을 묶어 추론 | 대기시간과 처리량의 절충 |
| Continuous Batching | 생성 중 완료 요청을 교체하며 새 요청 편입 | 생성 길이가 다른 LLM 요청 처리에 유리 |
| Model Replication | 여러 모델 인스턴스로 부하 분산 | 가중치 복제 비용, 데이터·상태 관리 |
| Tensor Parallelism | 모델 연산을 여러 장치로 분할 | 장치 간 통신 비용 및 지원 모델 고려 |
| Load Balancer | 여러 서버/인스턴스로 요청 분산 | 상태 관리 및 헬스체크 필요 |
| Backpressure | 과도한 요청 유입 제어 | 429/503 및 제한 정책 등 설계 |

단일 프로세스 동기 생성기의 접근 제어 예시:

```python
from threading import Lock

llm_lock = Lock()

def token_generator(llm, messages):
    with llm_lock:
        for chunk in llm.create_chat_completion(
            messages=messages, stream=True, max_tokens=256
        ):
            token = chunk["choices"][0]["delta"].get("content")
            if token:
                yield token
```

이 Lock은 현재 프로세스 내에서 모델 접근을 제한하는 학습용 구조이다. 멀티프로세스 및 분산 환경 전체를 제어하지 못하며, 스트리밍이 느리거나 취소되면 대기 요청이 영향을 받을 수 있다. 모델 호출 안전성과 사용자별 대화 이력 안전성은 별도 문제이다. `async def` 안에서 blocking Lock이나 blocking 추론을 직접 호출하면 이벤트 루프를 차단할 수 있다.

### 15.2. 장시간 작업 처리: BackgroundTasks vs Task Queue

| 방법 | 공통 목적 | 적용 기준 |
|---|---|---|
| FastAPI BackgroundTasks | 응답 후 후처리 | 짧고 비핵심적인 로그/정리; 프로세스 종료 시 유실 위험 |
| asyncio task | 비동기 작업 실행 | 같은 프로세스의 이벤트 루프에서 작업 관리; 지속성 자동 보장 없음 |
| Celery + Redis/RabbitMQ | 별도 Worker의 분산 작업 | 장시간 분석, 재시도, 작업 상태 및 장애 대응 |
| RQ / Dramatiq 등 | 백그라운드 작업 큐 | 요구 기능 및 운영 복잡도에 따라 선택 |
| 전용 모델 서버(vLLM/Triton 등) | 추론 요청 스케줄링 | 모델 추론 최적화 및 동시성 처리 |

Redis는 데이터 저장소로 캐시 및 broker에 활용할 수 있지만, 모든 큐의 내구성과 전달 보장을 자동 제공하지 않는다. Celery는 작업 실행 및 Worker 관리를 위한 도구이고 Redis/RabbitMQ는 메시지 전달과 상태 관리에 사용할 수 있는 구성 요소이다. DB에는 업무상 작업 상태를 보관하고 재시도·중복 실행·멱등성을 설계하는 것이 중요하다.

```mermaid
sequenceDiagram
    participant U as Client
    participant A as FastAPI
    participant D as Job DB
    participant Q as Broker
    participant W as Worker
    U->>A: POST /jobs
    A->>D: job_id / queued 상태 저장
    A->>Q: 작업 전달
    A-->>U: 202 Accepted + job_id
    Q->>W: 작업 실행 요청
    W->>D: running / succeeded / failed + 결과
    U->>A: GET /jobs/{job_id}
    A->>D: 현재 상태 조회
    A-->>U: 상태·결과 반환
```

위 그림은 비동기 작업 설계 예시이다. DB 저장과 메시지 발행 사이에 실패할 수 있으므로 실제 시스템은 outbox 패턴 등 일관성 확보 방안을 검토한다. 202 Accepted는 처리가 완료되었다는 뜻이 아니라 요청을 받아 추후 처리한다는 의미이다.

**확인된 공개 적용 사례:** Hugging Face Inference Endpoints는 [vLLM 엔진](https://huggingface.co/docs/inference-endpoints/engines/vllm)을 제공하고 continuous batching 및 KV cache 관련 운영 설정을 문서화한다. NVIDIA Triton도 [vLLM backend](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/vllm_backend/README.html)를 제공한다. 이는 전용 서빙 엔진이 실무에 활용되는 구체적 제품 사례이다. [Celery 공식 문서](https://docs.celeryq.dev/en/main/getting-started/first-steps-with-celery.html)

## 16. Docker, Shell 및 배포

### 16.1. 직접 설치, 가상환경, 컨테이너, VM 비교

공통 목표는 프로그램이 실행되는 환경을 제공하는 것이다. 다만 격리 범위와 실행 방식이 다르다.

| 방식 | 격리 범위 | 장점 | 한계 및 사용처 |
|---|---|---|---|
| 직접 설치 | OS 환경에 설치 | 간단하고 네이티브 하드웨어 활용 | 버전 충돌; 단일 개발 도구 |
| venv / uv | Python 환경 및 패키지 | 시작 비용이 작고 IDE 연동 편리 | 시스템 의존성은 공유; Python 개발 |
| Conda | Python 및 비Python 패키지 환경 | 과학 계산 의존성 관리 | OS 전체 격리 아님; 연구·분석 환경 |
| Docker Container | 프로세스·파일시스템·사용자 공간 등 | 이미지 기반 일관된 실행 환경 | 플랫폼·아키텍처, 볼륨·포트·보안 관리 필요 |
| Virtual Machine (VM) | 게스트 OS와 커널 | OS 전체 격리, 다른 OS 실행 가능 | 일반적으로 추가 자원 사용 |
| Google Colab | 원격 컴퓨팅 환경 | 로컬 설정 부담 감소 | 제공자 정책, 자원·세션 제한, 외부 데이터 관리 |

Docker 컨테이너는 일반적으로 호스트 또는 VM의 커널을 공유한다. macOS의 Docker Desktop은 Linux 컨테이너를 실행하기 위해 VM을 사용한다. 컨테이너 이미지를 다운로드했다고 원격 컴퓨팅 자원이 제공되는 것은 아니다. Apple Silicon Mac에서 Metal/MPS 가속을 활용하는 PyTorch나 llama.cpp 추론은 일반적인 Linux 컨테이너에서 동일한 네이티브 GPU 접근을 사용할 수 없으므로 로컬 실행이 더 적합할 수 있다.

```bash
docker run --rm python:3.12 python --version
```

호스트에 Python 3.12를 별도 설치하지 않아도 이미지 내부의 Python을 실행할 수 있다. 이미지가 없으면 Docker가 가져오고, `--rm`은 종료된 컨테이너를 제거한다. 로컬에 남은 이미지 및 볼륨과 컨테이너는 별개이다.

### 16.2. Docker 개념 및 실무 선택

| 용어 | 역할 | 연구 워크플로 비유 |
|---|---|---|
| Dockerfile | 이미지 구성 명령서 | 실험 프로토콜 |
| Image | 실행에 필요한 파일 및 사용자 공간 패키지 | 장비·시약 구성까지 정한 표준 패키지 |
| Container | 이미지로부터 생성된 실행 인스턴스 | 패키지를 이용해 실행하는 실험 환경 |
| Docker Hub / Registry | 이미지 보관·공유 | 표준 패키지 저장소 |
| Volume | 지속 저장 영역 | 장기 시료·결과 저장소 |
| Bind Mount | 호스트 디렉터리 연결 | 지정된 외부 데이터 작업 폴더 |
| Port Mapping | 호스트와 컨테이너 포트 연결 | 외부에서 서비스에 접근할 통로 |
| Docker Compose | 여러 컨테이너를 선언적으로 구성·실행 | 여러 장비의 연결 및 운영 계획 |
| Kubernetes | 분산 컨테이너 오케스트레이션 | 대규모 작업의 배치 및 복구·확장 관리 |

Docker Hub는 이미지 저장소라는 측면에서 파일 저장 서비스와 공통점이 있지만 Docker 자체는 프로그램 실행 환경 기술이다. Docker Compose는 소규모 구성 및 로컬·단일 호스트 통합에 유용하고 Kubernetes는 분산 운영과 스케줄링 요구가 있는 경우 검토한다. Kubernetes가 모든 Compose 프로젝트의 필수 대체재는 아니다. Podman, containerd 등도 관련 생태계의 기술이나 각자의 도구 범위가 다르다.

과거 Docker Compose V1의 `docker-compose` 명령 대신 현재 Docker Compose V2 계열의 `docker compose` 명령을 사용한다. 기존 튜토리얼은 명령 차이를 확인할 필요가 있다. [Docker 컨테이너 개념](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/)

### 16.3. FastAPI Dockerfile 예시

```dockerfile
FROM python:3.13-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["fastapi", "run", "main.py", "--host", "0.0.0.0", "--port", "8000"]
```

```dockerignore
.env
.env.*
!.env.example
.venv/
.git/
__pycache__/
*.db
media/
```

```bash
docker build -t study-api .
docker run --rm -p 127.0.0.1:8000:8000 study-api
```

위 예시는 별도 `main.py`와 필요한 패키지를 정의한 `requirements.txt`가 있다는 전제이다. 팀 프로젝트의 `uv.lock`, 모델 가중치 및 실제 파일 저장소 구성은 별도 반영해야 한다. `EXPOSE`만으로 호스트 포트에 연결되지 않으며 `-p`로 공개한다. 로컬 실습에서는 루프백 주소에 바인딩하여 불필요한 외부 접근을 피한다. 운영에서는 버전 및 이미지 digest 고정, non-root 사용자, 최소 권한, 보안 패치, healthcheck, 데이터 백업, secret 주입 등을 고려한다. `.gitignore`와 `.dockerignore`는 각각 Git 추적과 Docker build context를 관리한다.

### 16.4. ARM64, AMD64, Rosetta 및 PATH

ARM64와 AMD64(x86-64)는 명령어 집합 아키텍처이다. Apple Silicon Mac은 ARM64이므로 가능하면 호환되는 ARM64 이미지를 사용한다. AMD64 전용 이미지에는 에뮬레이션 등이 필요할 수 있다. Rosetta 2는 Intel용 명령 실행을 지원하며 Docker Desktop 설치 자체에 항상 필요한 것은 아니다. [Mac 설치 공식 문서](https://docs.docker.com/desktop/setup/install/mac-install/)

Docker Desktop 앱이 설치되어 있어도 CLI 경로가 없거나 PATH에 등록되지 않으면 `zsh: command not found: docker`가 발생할 수 있다.

```bash
ls -l ~/.docker/bin/docker
ls -l /usr/local/bin/docker
ls -l /Applications/Docker.app/Contents/Resources/bin/docker
command -v docker
```

CLI가 사용자 경로에 실제 설치된 경우의 예시:

```bash
export PATH="$HOME/.docker/bin:$PATH"
docker --version
docker info
docker run --rm hello-world
```

`docker --version`은 CLI의 존재를 확인하고, `docker info` 및 `hello-world`는 서버 연결과 컨테이너 실행 등을 확인하는 데 도움이 된다. 필요한 경우 검증된 PATH 설정을 `.zshrc`에 한 번만 추가한다. 실제 설치 결과는 이 문서에서 확인하지 않았다.

### 16.5. Bash, Zsh, Terminal, Shell

Bash는 Bourne Again SHell의 약자이며 Unix의 Bourne Shell을 계승한 셸이자 스크립트 언어이다. Terminal은 입력·출력 인터페이스, Shell은 명령어 해석 및 실행 프로그램, OS(Operating System)는 자원 관리 및 시스템 기능을 담당한다.

```mermaid
flowchart LR
    U[User] --> T[Terminal]
    T --> S[Shell: Bash / Zsh]
    S --> C[git / docker / python 등 명령]
    C --> O[OS 및 실행 환경]
```

| 기술 | 공통점 | 차이 및 적용 |
|---|---|---|
| sh | 셸/스크립트 | POSIX 호환 구문 중심, 이식성이 필요한 스크립트 |
| Bash | 셸/스크립트 | Unix/Linux 개발·운영 자동화, Bash 고유 기능 |
| Zsh | 셸/스크립트 | macOS 기본 셸, 인터랙티브 기능과 확장 문법 |
| PowerShell | 셸/스크립트 | 객체 파이프라인, Windows 및 다른 플랫폼의 자동화 |
| Python | 프로그래밍 언어 | 복잡한 조건, 테스트, 데이터 처리 및 자동화 로직에 유리 |

Bash와 Zsh는 많은 명령 구문을 공유하지만 모든 스크립트가 호환되는 것은 아니다. `.sh` 파일은 실제 실행할 셸 및 shebang을 확인한다. `echo $SHELL`은 설정된 로그인 셸을 확인하는 방법이며 현재 실행 중인 셸과 항상 같은 것은 아니다.

```bash
pwd                       # Print Working Directory
ls                        # 파일 목록
cd project                # Change Directory
mkdir examples            # Make Directory
command -v python         # PATH에서 실행 명령 검색
source .venv/bin/activate # macOS/Linux의 가상환경 활성화
docker run --rm -it ubuntu bash
```

마지막 명령에서 `-i`는 표준 입력 유지, `-t`는 가상 터미널 할당, `bash`는 컨테이너 내부에서 실행할 명령이다. macOS Zsh와 Ubuntu 컨테이너의 Bash는 별도 실행 환경이다.

개발 서버 실행 자동화 예시:

```bash
#!/usr/bin/env bash
set -e
uv sync --locked
uv run alembic upgrade head
uv run fastapi run app/main.py
```

Bash는 여전히 CI, 컨테이너 build, 서버 운영 및 분석 파이프라인에 사용되는 도구이다. 복잡한 데이터 처리·오류 분기·테스트가 필요하면 Python 등으로 로직을 분리할 수 있다. 단순한 자동화가 항상 더 큰 도구로 대체될 필요는 없다.

### 16.6. Docker Container Lifecycle 및 관리 명령어

Image는 컨테이너를 생성하는 읽기 전용 기반이며 컨테이너는 실행 상태 및 쓰기 가능한 계층을 가진다. 컨테이너는 실행 중이거나 정지된 상태일 수 있다.

~~~mermaid
stateDiagram-v2
    [*] --> Image: docker pull
    Image --> Running: docker run
    Running --> Exited: docker stop 또는 프로세스 종료
    Exited --> Running: docker start
    Exited --> Removed: docker rm
    Removed --> [*]
~~~

| 명령어 | 역할 |
|---|---|
| docker pull python:3.10-slim | 이미지 다운로드 |
| docker image ls | 로컬 이미지 목록 |
| docker run | 새 컨테이너 생성 및 실행 |
| docker ps | 실행 중인 컨테이너 조회 |
| docker ps -a | 정지 상태를 포함한 컨테이너 조회 |
| docker stop | 실행 중인 컨테이너 정지 |
| docker start | 기존 정지 컨테이너 시작 |
| docker start -ai | 기존 컨테이너 시작 및 입출력 연결 |
| docker exec | 실행 중인 컨테이너에서 추가 명령 실행 |
| docker logs | 컨테이너 로그 조회 |
| docker rm | 정지 컨테이너 제거 |
| docker rmi | 이미지 제거 |

~~~bash
docker pull python:3.10-slim
docker run -it --name python-study python:3.10-slim bash
# 컨테이너 내부에서 python --version 실행 후 exit
docker ps -a
docker start -ai python-study
# 다시 exit 후, 학습용 컨테이너만 제거
docker rm python-study
~~~

`docker run --rm`은 종료 시 컨테이너를 자동 제거한다. 이후 `docker start`로 그 컨테이너를 재시작할 수 없다. 컨테이너가 제거되면 쓰기 계층의 데이터도 사라질 수 있으므로 지속 보관 데이터는 Volume 또는 Bind Mount 등을 이용한다. 이미지 삭제와 컨테이너 삭제는 서로 다른 작업이다. 로컬 실습에서는 네이티브 ARM64 호환 이미지 선택을 우선 검토한다.

참고: [Docker CLI reference](https://docs.docker.com/reference/cli/docker/), [Docker Volumes](https://docs.docker.com/engine/storage/volumes/).

## 17. 재현 실습: 최소 CRUD API

이 장의 목적은 라우팅, Pydantic, SQLAlchemy, DI, 트랜잭션 및 비동기 처리의 관계를 작은 프로그램으로 확인하는 것이다. 실제 팀 소스의 복제본이 아니며, 환자 개인정보 대신 가상의 실험 샘플 정보를 사용한다. 인증, 권한, Alembic, 운영 보안은 의도적으로 생략하였다.

### 17.1. 환경 구성

```bash
mkdir fastapi-crud-study
cd fastapi-crud-study
python3 -m venv .venv
source .venv/bin/activate
python -m pip install "fastapi[standard]" "sqlalchemy[asyncio]>=2.0,<3" aiosqlite
```

다음 코드를 `main.py`에 저장한다.

```python
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager
from typing import Annotated

from fastapi import Depends, FastAPI, HTTPException, Response, status
from pydantic import BaseModel, ConfigDict, Field
from sqlalchemy import String, select
from sqlalchemy.ext.asyncio import (
    AsyncSession, async_sessionmaker, create_async_engine,
)
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

engine = create_async_engine("sqlite+aiosqlite:///./study.db")
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)

class Base(DeclarativeBase):
    pass

class Sample(Base):
    __tablename__ = "samples"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100))
    note: Mapped[str | None] = mapped_column(String(200), nullable=True)

class SampleCreate(BaseModel):
    name: str = Field(min_length=1, max_length=100)
    note: str | None = Field(default=None, max_length=200)

class SamplePatch(BaseModel):
    name: str | None = Field(default=None, min_length=1, max_length=100)
    note: str | None = Field(default=None, max_length=200)

class SampleResponse(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    name: str
    note: str | None

@asynccontextmanager
async def lifespan(app: FastAPI):
    # 초기 실습용 테이블 생성. 기존 DB 스키마 변경은 Alembic으로 관리한다.
    try:
        async with engine.begin() as conn:
            await conn.run_sync(Base.metadata.create_all)
        yield
    finally:
        await engine.dispose()

app = FastAPI(title="Sample Management API", lifespan=lifespan)

async def get_db() -> AsyncIterator[AsyncSession]:
    async with SessionLocal() as session:
        yield session

DB = Annotated[AsyncSession, Depends(get_db)]

async def find_sample(sample_id: int, db: AsyncSession) -> Sample:
    sample = await db.get(Sample, sample_id)
    if sample is None:
        raise HTTPException(status_code=404, detail="Sample not found")
    return sample

@app.post("/samples", response_model=SampleResponse, status_code=201)
async def create_sample(payload: SampleCreate, db: DB):
    sample = Sample(**payload.model_dump())
    db.add(sample)
    await db.commit()
    await db.refresh(sample)
    return sample

@app.get("/samples", response_model=list[SampleResponse])
async def list_samples(db: DB):
    result = await db.scalars(select(Sample).order_by(Sample.id))
    return result.all()

@app.get("/samples/{sample_id}", response_model=SampleResponse)
async def get_sample(sample_id: int, db: DB):
    return await find_sample(sample_id, db)

@app.patch("/samples/{sample_id}", response_model=SampleResponse)
async def update_sample(sample_id: int, payload: SamplePatch, db: DB):
    sample = await find_sample(sample_id, db)
    changes = payload.model_dump(exclude_unset=True)
    if "name" in changes and changes["name"] is None:
        raise HTTPException(status_code=422, detail="name cannot be null")
    for field, value in changes.items():
        setattr(sample, field, value)
    await db.commit()
    await db.refresh(sample)
    return sample

@app.delete("/samples/{sample_id}", status_code=204)
async def delete_sample(sample_id: int, db: DB):
    sample = await find_sample(sample_id, db)
    await db.delete(sample)
    await db.commit()
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

### 17.2. 실행 및 테스트 흐름

```bash
fastapi dev main.py
```

다른 터미널에서 실행한다. 아래 요청의 ID 1은 신규 DB에서 처음 생성한 샘플의 예상 ID이며, 기존 데이터가 있으면 실제 응답 ID를 사용한다.

```bash
# Create: 예상 HTTP 201
curl -i -X POST http://127.0.0.1:8000/samples \
  -H 'Content-Type: application/json' \
  -d '{"name":"Sample A","note":"First run"}'

# Read: 예상 HTTP 200
curl -i http://127.0.0.1:8000/samples
curl -i http://127.0.0.1:8000/samples/1

# Update: note만 변경, 예상 HTTP 200
curl -i -X PATCH http://127.0.0.1:8000/samples/1 \
  -H 'Content-Type: application/json' \
  -d '{"note":"QC completed"}'

# 입력 검증: 예상 HTTP 422
curl -i -X PATCH http://127.0.0.1:8000/samples/1 \
  -H 'Content-Type: application/json' \
  -d '{"name":null}'

# Delete: 예상 HTTP 204 (본문 없음)
curl -i -X DELETE http://127.0.0.1:8000/samples/1

# 삭제 후 조회: 예상 HTTP 404
curl -i http://127.0.0.1:8000/samples/1
```

Swagger UI: `http://127.0.0.1:8000/docs`

### 17.3. 자동 테스트 예시

```bash
python -m pip install pytest httpx
```

`test_main.py`:

```python
from fastapi.testclient import TestClient
from main import app


def test_sample_crud():
    # 학습용 로컬 DB를 사용한다. 실제 서비스 DB에는 실행하지 않는다.
    with TestClient(app) as client:
        created = client.post("/samples", json={"name": "Test Sample"})
        assert created.status_code == 201
        sample_id = created.json()["id"]
        try:
            response = client.get(f"/samples/{sample_id}")
            assert response.status_code == 200
            assert response.json()["name"] == "Test Sample"

            updated = client.patch(f"/samples/{sample_id}", json={"note": "QC"})
            assert updated.status_code == 200
            assert updated.json()["note"] == "QC"
            assert updated.json()["name"] == "Test Sample"

            invalid = client.patch(f"/samples/{sample_id}", json={"name": None})
            assert invalid.status_code == 422
        finally:
            removed = client.delete(f"/samples/{sample_id}")
            assert removed.status_code == 204

        assert client.get(f"/samples/{sample_id}").status_code == 404
```

```bash
python -m pytest -q
```

예상 테스트 흐름을 확인하도록 구성한 코드이다. 운영 수준의 테스트에서는 임시 DB, dependency override, 실패 케이스, 동시성 검증, 초기 데이터 설정 및 cleanup을 추가한다. 검증 범위는 문서 마지막의 검증 기록을 참고한다.

## 18. 적용 사례와 기술 선정

### 18.1. 공개 자료에서 확인한 실제 적용 사례

| 사례 | 기술 | 확인 가능한 내용 | 출처 |
|---|---|---|---|
| Netflix Dispatch | FastAPI | FastAPI 공식 사이트에 소개된 위기 관리 프로젝트의 공개 사례 | [FastAPI](https://fastapi.tiangolo.com/) |
| GitHub | REST 및 GraphQL | 두 형태의 공식 API를 개발자에게 제공 | [REST](https://docs.github.com/en/rest) / [GraphQL](https://docs.github.com/en/graphql/overview/about-the-graphql-api) |
| Square | gRPC | 공식 gRPC 사이트에서 기존 RPC 솔루션의 gRPC 전환 사례 소개 | [gRPC About](https://grpc.io/about/) |
| Chrome, Android, Firefox | SQLite | SQLite 공식 사이트에서 실제 제품의 로컬 데이터 관리 적용 사례 소개 | [SQLite Users](https://www.sqlite.org/famous.html) |
| Hugging Face Inference Endpoints | vLLM | 관리형 추론 엔드포인트의 엔진 및 autoscaling 구성 지원 | [Hugging Face Docs](https://huggingface.co/docs/inference-endpoints/engines/vllm) |
| NVIDIA Triton Inference Server | vLLM | vLLM 백엔드 지원, batching 및 추론 관리 | [NVIDIA Docs](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/vllm_backend/README.html) |
| Nextflow | Docker 등 컨테이너 엔진 | 생물정보학 및 데이터 워크플로에서 작업별 실행 환경 구성 기능 지원 | [Nextflow Containers](https://docs.seqera.io/nextflow/container) |
| GitHub Actions | CI/CD | Python 프로젝트의 빌드·테스트 자동화 워크플로 지원 | [GitHub Actions](https://docs.github.com/en/actions/tutorials/build-and-test-code/python) |

공개 적용 사례는 해당 기술이 실제 제품 또는 공개 프로젝트에서 사용되거나 공식 지원된다는 근거이다. 특정 기업의 전체 시스템 기술 스택, 현재 내부 운영 규모, 시장 점유율 또는 성능 우위를 의미하지 않는다. 오래전에 공개된 사례가 현재도 동일한 구성으로 운영되는지는 공개 문서만으로 확정할 수 없다.

### 18.2. 가상 적용 사례: 바이오·헬스케어 플랫폼

다음은 수업에서 배운 기술을 연구 및 서비스에 연결하기 위한 설계 예시이며, 실제 구축 또는 검증된 프로젝트가 아니다.

| 사례 | 입력/출력 | 적용 기술 | 설계 시 고려 사항 |
|---|---|---|---|
| NGS QC 대시보드 | Run ID → Q30, yield, read count 등 | FastAPI, SQLAlchemy, JavaScript | 지표 단위, 분석 버전, 사용자별 접근 권한 |
| LIMS (Laboratory Information Management System) | 샘플 등록 → 이력 및 상태 관리 | ERD, CRUD, DB, 인증, 감사 로그 | 샘플 추적, 불변 기록, 데이터 무결성 |
| 연구 분석 파이프라인 | 입력 데이터 → 분석 작업 상태 및 결과 | 파일 저장소, Docker, Worker, Queue | 대용량 전송, 재현 가능한 파라미터, 실패·재시도 |
| 논문 및 SOP 검색 도구 | 질의 → 관련 문서 및 출처 기반 답변 | RAG, LLM API, 문서 인덱스, SSE | 검색 품질, 출처 검증, 기밀 유출 방지 |
| 이미지 분석 서비스 | 이미지 → 분류 결과 및 모델 점수 | PyTorch/ONNX, FastAPI, 객체 저장소 | 전처리 일치, 외부 검증, 불확실성 표현 |
| 의약품 정보 검토 지원 | 가상 처방 정보 → 경고 및 근거 조회 | REST API, 규칙 엔진, DB, 검증된 근거 검색 | 임상 검증, 민감 데이터 보안, 전문가 확인 |

예를 들어 NGS QC 대시보드는 분석 프로그램을 매번 사용자가 직접 실행하는 대신, 서버에서 이미 검증한 QC 결과를 일관된 형식으로 제공할 수 있다. 이때 데이터의 출처, 계산 기준, 실행 버전 및 원본 파일과 결과의 연계가 보존되어야 한다. 자동으로 생성한 결과가 검증된 연구 결론과 동일하다고 해석해서는 안 된다.

```mermaid
flowchart TD
    U[연구원 / 사용자] --> F[Web Dashboard]
    F --> A[FastAPI: 인증·입력검증·작업관리]
    A --> DB[(Metadata DB)]
    A --> S[비공개 데이터 저장소]
    A --> Q[Task Queue]
    Q --> W[Containerized Analysis Worker]
    S --> W
    W --> S
    W --> DB
    DB --> A
    A --> F
```

### 18.3. 요구사항에 따른 선택 기준

| 요구사항 | 먼저 검토할 기술 | 선택 근거 |
|---|---|---|
| 개인 Python 연습 및 Notebook | venv/uv 또는 Conda | 로컬 실행 및 IDE 편의성 |
| Python 모델의 작은 REST API | FastAPI + Pydantic | 모델 코드와 API 계약의 연결 |
| 기본 관리자 기능과 업무 CRUD가 중심인 웹앱 | Django 또는 FastAPI 기반 별도 UI | 내장 기능과 커스텀 설계 비용 비교 |
| 단일 컴퓨터의 경량 DB | SQLite | 설치 및 로컬 데이터 관리 단순화 |
| 동시 쓰기·여러 서버 운영 | PostgreSQL/MySQL 등 | 서버형 DB의 동시성 및 중앙 관리 |
| 여러 요청의 복잡한 관계 조회 | GraphQL 검토 | 필요한 데이터 필드를 선택, 권한·비용 관리 필요 |
| 서비스 간 효율적인 typed RPC | gRPC 검토 | 명확한 계약 및 코드 생성 |
| 짧은 AI 예측 | 동기 요청/응답 | 단순한 흐름, timeout과 자원 제한 고려 |
| 긴 LLM 답변 | SSE 또는 스트리밍 HTTP | 사용자에게 생성 중인 결과 전달 |
| 실시간 양방향 연결 | WebSocket | 양방향 이벤트 교환 |
| 장시간 분석 | DB + Queue + Worker | 응답과 작업 실행 분리, 실패·재시도 관리 |
| 팀 환경 통일 및 배포 | Docker/Compose | 일관된 실행 환경 |
| 대규모 LLM 동시 추론 | 전용 모델 서버 | 연속 배치·KV Cache·하드웨어 최적화 |

기술의 최신성만으로 결정을 내리지 않는다. 기능 요구사항, 데이터 민감도, 팀 역량, 운영 규모, 응답시간, 비용 및 장애 복구 요구사항을 함께 검토한다.

## 19. 운영 확장, 기술 현황 요약 및 복습

### 19.1. 개발 이후의 운영 단계

팀의 교육용 웹 서비스 이후 실제 운영 단계에서 고려할 사항이다. 다음 구성 요소는 팀 과제에 모두 구현되었다는 의미가 아니다.

| 기술/활동 | 목적 | 유사 개념과 구분 |
|---|---|---|
| pytest | 자동화된 테스트 | 수동 Swagger 실행의 보완 |
| Redis / Valkey | 빠른 상태 조회 및 캐시·일부 메시징 | 관계형 DB의 영속 기록을 반드시 대체하지 않음 |
| Celery / Worker | 장시간 작업 처리 | ASGI worker와 분석 task worker는 역할이 다름 |
| NGINX / API Gateway | 외부 요청 제어 및 전달 | FastAPI 비즈니스 로직의 대체가 아님 |
| Docker Compose | 여러 서비스 실행 구성 | 분산 오케스트레이션과 목적·규모 차이 |
| Kubernetes / 관리형 컨테이너 | 배포 및 확장·장애 복구 | 운영 요구에 따라 선택, 항상 필수 아님 |
| CI (Continuous Integration) | 변경 사항의 자동 빌드 및 검증 | 코드 병합 및 배포와 구분 |
| CD (Continuous Delivery/Deployment) | 검증된 버전의 전달 또는 자동 배포 | Delivery는 배포 가능 상태, Deployment는 자동 운영 배포까지 포함 가능 |
| Observability | Logs, Metrics, Traces로 시스템 상태 파악 | 단순 print 로그 이상의 운영 진단 |
| MLOps | 모델 버전, 데이터, 학습·배포·모니터링 관리 | 일반 DevOps/CI/CD와 겹치지만 모델 품질 및 데이터 변화에 추가 초점 |

의료·바이오 서비스는 인증 및 역할 기반 접근 외에도 리소스 단위 접근 권한, 비밀 관리, 감사 로그, 데이터 보존·백업·복구, 모델 버전 추적과 재현성, 외부 검증을 고려해야 한다. 교육용 코드가 이러한 요구를 모두 충족하는 것은 아니다.

### 19.2. 현재 사용 여부와 레거시 구분 요약

| 기술/기존 방식 | 2026-12-10 기준 해석 | 신규 프로젝트의 선택 방향 |
|---|---|---|
| REST / HTTP / JSON | 여전히 공식 지원 및 공개 API 적용 사례 존재 | 기본적인 웹 API 요구에 적합 |
| GraphQL / gRPC | REST와 병행되는 방식 | 복잡한 조회/내부 RPC 요구에 따라 선택 |
| Flask / Django / FastAPI | 모두 공식 문서와 지원되는 개발 방식 존재 | 목적과 팀의 스택을 기준으로 비교 |
| WSGI | 오래된 인터페이스이나 기존 및 동기 웹 앱에 유효 | 비동기 기능이 핵심이면 ASGI 검토 |
| SQLite / PostgreSQL / MySQL | 서로 다른 규모 및 운영 목적에 적합 | 동시 쓰기와 인프라 요건에 맞게 선택 |
| SQL / ORM | 상호 보완적 | ORM으로 기본 CRUD, 복잡한 쿼리는 SQL 검토 |
| SQLAlchemy `Session.query()` | 2.x에서 레거시 쿼리 인터페이스 | `select()` + `execute()` / `scalars()` |
| Pydantic v1 방식 | v2에서 일부 API deprecated | `model_dump()` / `model_validate()` 등 v2 방식 |
| FastAPI `on_event` | lifespan을 권장하는 기존 이벤트 방식 | `lifespan` 사용 |
| `create_all()` | 초기 테이블 생성에는 유효 | 기존 운영 DB 변경은 migration 도구 |
| Session / JWT | 양쪽 모두 현재 사용 가능한 인증 방식 | 폐기, 확장, 브라우저 보안 요구 기준 |
| OAuth password grant | RFC 9700에서 사용 금지 권고 | 외부 로그인은 Authorization Code + PKCE / OIDC 검토 |
| Vanilla JS | 웹 표준이며 프레임워크 도입 여부와 별개 | 작은 UI 또는 기존 화면에 유효 |
| Swagger 수동 테스트 | 현재도 유용한 API 탐색·검증 방식 | 자동 테스트와 병행 |
| PyTorch state_dict | 현행 모델 저장·실행 방식 | 모델 변환 및 최적화 필요 시 ONNX 등 검토 |
| llama.cpp / vLLM | 목적이 다른 추론 엔진 | 로컬 및 대규모 서빙을 구분 |
| Chat Completions / Responses API | Responses가 신규 통합 권장, Chat Completions도 문서화 | SDK와 기존 계약에 맞춰 선택 |
| SSE / WebSocket / Polling | 각기 다른 통신 패턴 | 단방향, 양방향, 작업 상태에 따라 선택 |
| Python venv / uv / Docker | 격리 및 관리 범위가 다름 | 필요에 따라 병행 |
| Docker Compose V1 | 과거 방식, V2 명령과 구분 | `docker compose` |
| Bash / Zsh | 현재도 개발·운영 환경에서 사용 가능한 셸 | 실행 환경 및 스크립트 호환성에 맞게 선택 |

이 표에서 공식 문서가 확인된 기능은 해당 기술의 지원 및 사용 가능성을 나타낸다. 시장 점유율, 채용 수요 또는 기업별 채택 빈도에 대한 독립적인 조사를 수행한 것은 아니다. `deprecated`로 표시된 인터페이스도 설치 버전에서 동작할 수 있으나 새로운 구현에서는 권장 방식을 검토한다.

### 19.3. 전체 아키텍처 복습

```mermaid
flowchart TD
    C[Client / Browser] <-->|HTTP · JSON · SSE| A[FastAPI / ASGI]
    A --> V[Authentication · Authorization · Validation]
    V --> S[Service Layer]
    S --> R[Repository · SQLAlchemy]
    R --> DB[(Relational Database)]
    S --> F[File / Object Storage]
    S --> I[Inference Engine]
    I --> CNN[PyTorch / ONNX]
    I --> LLM[Local LLM / Remote API]
    S --> Q[Task Queue: 확장 설계]
    Q --> W[Analysis Worker]
    W --> DB
    W --> F
    ENV[Infrastructure: Docker · Shell · Secrets] -. 실행 환경 .-> A
    ENV -. 실행 환경 .-> W
    CI[Git · PR · CI/CD] -. 변경 및 검증 .-> ENV
```

위 그림은 팀 프로젝트와 이후 학습 내용, 향후 운영 확장 방향을 결합한 설계도이다. 모든 구성 요소가 같은 서비스에서 실제 구현된 것은 아니다.

### 19.4. 복습 체크리스트

- [ ] 웹 브라우저에서 버튼을 클릭한 뒤 DB 조회와 화면 표시가 이루어지는 흐름을 설명한다.
- [ ] HTTP, API, REST, JSON의 관계를 구분하고 GraphQL/gRPC의 선택 기준을 설명한다.
- [ ] FastAPI로 GET/POST/PATCH/DELETE를 작성하고 상태 코드를 확인한다.
- [ ] ORM Model과 Pydantic Schema의 공통점과 차이를 설명한다.
- [ ] ERD에서 PK, FK, 1:N 관계, UNIQUE 및 NULL 제약을 설계한다.
- [ ] DB Session, flush, commit, rollback, refresh의 차이를 설명한다.
- [ ] ORM 모델 변경과 Alembic migration의 관계를 이해한다.
- [ ] 동기, 비동기, 동시성, 병렬성을 구분한다.
- [ ] 인증, 인가, JWT, 세션, OAuth, 비밀번호 해싱의 목적을 구분한다.
- [ ] 프론트엔드 호출과 API 명세 및 DB 스키마의 일치 여부를 검증한다.
- [ ] 학습된 모델 가중치를 불러와 API에서 추론 결과를 반환하는 흐름을 설명한다.
- [ ] Accuracy/Recall과 서비스 latency/throughput의 차이를 설명한다.
- [ ] LLM token과 JWT token이 다른 개념임을 설명한다.
- [ ] Context Window, KV Cache, RAG 및 Fine-tuning의 역할을 구분한다.
- [ ] Generator와 StreamingResponse, SSE와 WebSocket의 선택 기준을 설명한다.
- [ ] 공유 모델 접근과 사용자별 대화 기록의 안전성을 각각 설계한다.
- [ ] venv, Docker Image, Container, VM을 비교한다.
- [ ] Terminal, Shell, Bash, Zsh, PATH의 관계를 설명한다.
- [ ] Git 작업 브랜치 생성, commit, push, PR, merge 흐름을 수행한다.
- [ ] 장시간 작업에서 Queue, Worker, 재시도 및 상태 관리가 필요한 이유를 설명한다.

**심화 복습 항목**

- [ ] 코루틴 호출, await, gather, 이벤트 루프의 관계를 설명한다.
- [ ] run_in_threadpool과 모델의 동시 추론 안전성을 구분한다.
- [ ] Middleware를 이용한 응답시간 측정의 범위를 설명한다.
- [ ] JWT의 iat 및 token_version, 로그아웃 무효화 정책을 설명한다.
- [ ] DB rollback과 파일 정리 작업이 별개인 이유를 설명한다.
- [ ] XSS, CORS, CSRF의 목적과 차이를 설명한다.
- [ ] Generator의 next 및 StopIteration, TTFT와 TPOT를 설명한다.
- [ ] 대화 context, 장기 memory, KV cache의 차이를 설명한다.
- [ ] 스트리밍 delta와 최종 parsed 객체를 구분한다.
- [ ] Docker run/start/stop/exec/rm의 차이를 설명한다.
- [ ] 모델 평가 기록을 비교할 때 데이터·가중치·평가 조건을 검증한다.

### 19.5. 핵심 용어 요약

| 약어 | Full Name | 핵심 의미 |
|---|---|---|
| API | Application Programming Interface | 프로그램 간 계약 |
| HTTP | Hypertext Transfer Protocol | 웹 통신 규약 |
| REST | Representational State Transfer | 리소스 기반 아키텍처 스타일 |
| CRUD | Create, Read, Update, Delete | 데이터 생성·조회·수정·삭제 |
| JSON | JavaScript Object Notation | 텍스트 데이터 표현 |
| ERD | Entity Relationship Diagram | 데이터 관계 설계 |
| ORM | Object Relational Mapping | 객체와 관계형 DB 연결 |
| SQL | Structured Query Language | 관계형 데이터베이스 언어 |
| PK / FK | Primary Key / Foreign Key | 행 식별 / 테이블 참조 |
| DI | Dependency Injection | 의존성 주입 |
| JWT | JSON Web Token | 토큰 데이터 표현 |
| RBAC | Role-Based Access Control | 역할 기반 접근 제어 |
| OIDC | OpenID Connect | OAuth 기반 신원 계층 |
| ASGI | Asynchronous Server Gateway Interface | 비동기 Python 웹 인터페이스 |
| WSGI | Web Server Gateway Interface | Python 웹 서버-앱 인터페이스 |
| DOM | Document Object Model | 웹 문서 객체 구조 |
| CNN | Convolutional Neural Network | 합성곱 신경망 |
| LLM | Large Language Model | 대규모 언어 모델 |
| GPT | Generative Pre-trained Transformer | 생성형 사전학습 Transformer |
| RAG | Retrieval-Augmented Generation | 검색 기반 생성 |
| KV Cache | Key-Value Cache | attention 연산의 캐시 |
| SSE | Server-Sent Events | 서버 이벤트 스트리밍 |
| TTFT | Time To First Token | 첫 토큰까지 걸린 시간 |
| ONNX | Open Neural Network Exchange | 모델 교환 형식 |
| CPU / GPU | Central / Graphics Processing Unit | 처리 장치 |
| HBM | High Bandwidth Memory | 고대역폭 메모리 |
| VM | Virtual Machine | 가상 머신 |
| CLI / GUI | Command Line / Graphical User Interface | 명령줄 / 그래픽 인터페이스 |
| Bash | Bourne Again SHell | 셸 및 스크립트 언어 |
| CI/CD | Continuous Integration / Continuous Delivery or Deployment | 지속 통합 및 전달/배포 |

### 19.6. 결론

FastAPI는 학습된 AI 모델의 기능을 외부에서 요청할 수 있는 API로 제공하는 데 활용할 수 있다. SQLAlchemy와 Alembic은 데이터의 저장 및 스키마 변경을 관리하고, Pydantic은 입출력 계약을 정의한다. JWT 또는 세션 기반 인증, 인가 정책 및 사용자 데이터 보호는 서비스를 안정적으로 이용하기 위한 필수 설계 요소이다. JavaScript와 프론트엔드는 서버 기능을 사용자 인터페이스로 연결한다.

AI 추론을 서비스에 포함할 때는 예측 정확도뿐 아니라 모델 로딩, 전처리 일치, 결과 저장, 동시 요청, 응답시간 및 오류 관리까지 검토한다. LLM에서는 생성형 추론의 특성상 토큰 예산, 대화 이력, KV Cache 및 스트리밍이라는 추가적인 운영 문제가 발생한다. Docker와 Shell은 이러한 여러 구성 요소의 실행 환경을 재현하고 반복 작업을 자동화하는 데 활용된다.

전체 학습의 방향은 **Model Development → API Development → Data Management → Frontend Integration → Model Serving → Deployment and Operations**로 이어지는 End-to-End AI Application Development이다. 기술 선택의 기준은 단순한 최신성보다 해결할 문제, 검증 가능성, 유지보수성, 보안 및 운영 규모이다.

## 20. 참고 자료

### 20.1. 프로젝트 및 학습 참고 자료

- [팀 프로젝트 문서 디렉터리 (dev)](https://github.com/cmj172033/Oz_codingSchool/tree/dev/docs) — 일차별 설계, 협업 규칙 및 테스트 기록.
- [5일차 User API](https://github.com/cmj172033/Oz_codingSchool/blob/dev/docs/5%EC%9D%BC%EC%B0%A8_USER_API_%EC%84%A4%EA%B3%84.md)
- [6일차 Patient/Medical Record API](https://github.com/cmj172033/Oz_codingSchool/blob/dev/docs/6%EC%9D%BC%EC%B0%A8_%ED%99%98%EC%9E%90%EA%B4%80%EB%A6%AC_API_%EC%84%A4%EA%B3%84.md)
- [7일차 예측 API](https://github.com/cmj172033/Oz_codingSchool/blob/dev/docs/7%EC%9D%BC%EC%B0%A8_%ED%8F%90%EB%A0%B4%EC%98%88%EC%B8%A1_API_%EC%84%A4%EA%B3%84.md)
- [8일차 앱 실행 및 점검](https://github.com/cmj172033/Oz_codingSchool/blob/dev/docs/8%EC%9D%BC%EC%B0%A8_%EC%95%B1_%EC%8B%A4%ED%96%89%ED%99%94%EB%A9%B4.md)
- [2026-12-01 FastAPI 기초](https://github.com/vancouver1126/TIL/blob/main/2026-12-01-fastapi.md)
- [2026-12-02 FastAPI, DB 및 Git](https://github.com/vancouver1126/TIL/blob/main/2026-12-02-fastapi-db-git.md)
- [2026-12-08 Model Serving](https://github.com/vancouver1126/TIL/blob/main/2026-12-08-fastapi-model-serving.md)
- [2026-12-09 하드웨어와 LLM](https://github.com/vancouver1126/TIL/blob/main/2026-12-09-hardware-llm-python.md)
- [2026-12-10 LLM Serving, OpenAI API, Docker, Shell](https://github.com/vancouver1126/TIL/blob/main/2026-12-10-llm-serving-openai-docker-shell.md)

### 20.2. 공식 기술 문서 및 표준

| 영역 | 참고 링크 |
|---|---|
| HTTP/API | [MDN HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP), [OpenAPI](https://spec.openapis.org/oas/latest.html), [gRPC](https://grpc.io/docs/what-is-grpc/core-concepts/) |
| Python Web | [FastAPI](https://fastapi.tiangolo.com/), [FastAPI Async](https://fastapi.tiangolo.com/async/), [Lifespan](https://fastapi.tiangolo.com/advanced/events/), [Flask async](https://flask.palletsprojects.com/en/stable/async-await/), [Django async](https://docs.djangoproject.com/en/6.0/topics/async/) |
| Python 환경 | [venv](https://docs.python.org/3/library/venv.html), [uv](https://docs.astral.sh/uv/concepts/projects/sync/), [Pydantic Models](https://pydantic.dev/docs/validation/latest/concepts/models/), [Pydantic Settings](https://pydantic.dev/docs/validation/latest/concepts/pydantic_settings/) |
| Database | [SQLAlchemy 2.0](https://docs.sqlalchemy.org/en/20/), [2.0 Migration Guide](https://docs.sqlalchemy.org/en/20/changelog/migration_20.html), [SQLite 적합한 사용처](https://www.sqlite.org/whentouse.html), [Alembic Autogenerate](https://alembic.sqlalchemy.org/en/latest/autogenerate.html) |
| Security | [RFC 9700 OAuth BCP](https://www.rfc-editor.org/rfc/rfc9700.html), [RFC 7519 JWT](https://www.rfc-editor.org/rfc/rfc7519), [OWASP Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html), [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) |
| AI / LLM | [PyTorch 모델 저장·로딩](https://docs.pytorch.org/tutorials/beginner/saving_loading_models.html), [ONNX Runtime](https://onnxruntime.ai/docs/), [Transformer 원 논문](https://arxiv.org/abs/1706.03762), [llama-cpp-python](https://llama-cpp-python.readthedocs.io/), [vLLM](https://docs.vllm.ai/en/stable/) |
| OpenAI / Streaming | [Responses API Migration](https://developers.openai.com/api/docs/guides/migrate-to-responses), [Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs), [Streaming](https://developers.openai.com/api/docs/guides/streaming-responses), [MDN SSE](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events), [MDN WebSocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API) |
| Infra / Operations | [Docker](https://docs.docker.com/), [Docker Containers](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/), [Mac 설치](https://docs.docker.com/desktop/setup/install/mac-install/), [Celery](https://docs.celeryq.dev/en/main/getting-started/first-steps-with-celery.html), [Redis](https://redis.io/docs/latest/develop/), [GitHub Actions](https://docs.github.com/en/actions/tutorials/build-and-test-code/python), [Nextflow Containers](https://docs.seqera.io/nextflow/container) |

> **문서 범위:** 프로젝트 기록, 학습 자료 및 공개 기술 문서를 참고해 학습 내용과 비교 정보를 통합하였다. 실행 환경에 의존하는 코드는 실제 설치 버전과 데이터에 맞춰 조정해야 한다. 모든 외부 기술의 시장 채택률을 조사하거나 팀 서비스의 전체 실행 검증을 다시 수행한 것은 아니다. 실제 API 키, 비밀번호, 환자 개인정보는 포함하지 않았다.

**초판 검증 기록:** Markdown의 20개 장, 코드 펜스의 짝 및 Python 코드 블록 19개의 AST 구문을 확인하였다. 현재 검증 환경에 `aiosqlite`가 설치되어 있지 않아 17장의 CRUD API 및 pytest 예제는 실행하지 않았다. 외부 API 호출, 실제 모델 추론, Docker 컨테이너 실행 및 GitHub Mermaid 렌더링 역시 재검증하지 않았다.

**보완 기록(2026-12-10):** 별도 프로젝트 회고 자료(`1210_project_review_KR.md`, 2026-12-10 작성)를 바탕으로 실제 구현 및 오류 대응 사례와 심화 기술 개념을 추가하였다. 해당 자료에 기록된 성능 측정치는 출처별로 구분하였으며 원시 평가 결과 및 실행 환경을 재검증하지 않았다. 새 코드와 다이어그램은 학습용 예시이며 실제 서버·API·Docker 실행을 다시 검증한 것은 아니다. 개인별 담당 업무, 이름 및 내부 PR 이력은 추가하지 않았다.
