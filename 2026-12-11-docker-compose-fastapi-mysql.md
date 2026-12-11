# Docker · Docker Compose · FastAPI–MySQL 연동 (2026-12-11)

> **오늘의 목표** · Docker Image와 Container의 관계를 이해하고, Docker Compose로 FastAPI와 MySQL을 함께 실행한다. SQLAlchemy를 통해 Raw SQL을 실행하고, 실제 오류 로그를 읽어 문제를 해결한다.

## 1. Docker가 필요한 이유

프로그램은 소스 코드만으로 실행되지 않는다. Python 인터프리터, 외부 패키지, 시스템 라이브러리, 운영체제의 파일 환경 등이 필요하다. Docker는 이러한 실행 환경을 이미지로 패키징하여 다른 컴퓨터에서도 재현하기 쉽게 만든다.

| 개념 | 역할 |
| --- | --- |
| Dockerfile | 이미지를 만드는 설계도 |
| Base Image | 이미 만들어진 기반 이미지 |
| Docker Image | 실행에 필요한 파일 및 설정의 읽기 전용 원본 |
| Container | 이미지를 기반으로 생성한 격리된 실행 인스턴스 |
| Docker Hub | 이미지 레지스트리 서비스 |
| Registry | 이미지를 저장·배포하는 서버 |
| Tag | 이미지에 붙이는 식별용 이름 또는 버전 표시 |

Image는 그림이 아니라 실행 환경을 재현하기 위한 파일과 설정의 묶음이다. 동일한 이미지로 여러 컨테이너를 생성할 수 있다.

~~~mermaid
flowchart LR
    A[Base Image] --> B[Dockerfile 기반 빌드]
    B --> C[Docker Image]
    C --> D[Container A]
    C --> E[Container B]
~~~

이미지는 완전한 운영체제의 커널을 포함하는 VM과 다르다. Linux 컨테이너는 호스트 측 Linux 커널을 공유한다. Mac의 Docker Desktop은 Linux VM을 통해 Linux 컨테이너를 실행한다.

### Base Image와 Slim Image

~~~dockerfile
FROM python:3.14-slim
~~~

- FROM: 어떤 이미지를 기반으로 빌드할지 지정한다.
- python: 공식 Python 이미지 이름.
- 3.14-slim: 이미지 태그. Python 3.14 기반의 경량 변형이다.
- Slim은 Python 기능을 줄인 버전이 아니라 주변 시스템 패키지를 최소화한 버전이다.

| 종류 | 예시 | 설치 방식 |
| --- | --- | --- |
| Python 표준 라이브러리 | os, math, json | Python에 기본 제공 |
| 외부 Python 패키지 | FastAPI, NumPy, Pandas | pip install 등 |
| 시스템 라이브러리 및 도구 | libgl, GCC, FFmpeg | apt-get install 등 |

Slim 이미지에서도 Python 버전 및 CPU 아키텍처와 호환되는 패키지를 설치할 수 있다. 추가 시스템 의존성이 필요한 경우 직접 설치해야 한다. 예를 들어 OpenCV는 배포 패키지와 환경에 따라 libGL 등의 시스템 라이브러리가 필요할 수 있다.

### .venv와 Docker의 차이

| 구성 | .venv | Docker Image / Container |
| --- | --- | --- |
| Python 패키지 격리 | 프로젝트별 패키지 환경 | 컨테이너별 실행 환경 |
| Python 실행 파일 | 기반 Python 설치에 의존 | 이미지에 포함 가능 |
| 시스템 라이브러리 | 호스트에 의존 | 이미지에 포함 가능 |
| Linux 기본 파일 환경 | 별도로 제공하지 않음 | Linux 이미지에 포함 가능 |
| 소스 코드 | 가상환경 외부에서 관리 | COPY 등으로 포함 가능 |
| OS 커널 | 호스트 커널 | Linux 호스트 또는 VM의 커널 공유 |

이전 NGS 분석에서 사용한 BWA-MEM, SAMtools와 같은 독립 실행 도구까지 재현해야 한다면 Python 패키지 격리만으로는 부족할 수 있다. Docker는 Python 외의 실행 환경도 패키징할 수 있다. Docker 안에서 uv나 .venv를 사용하는 것도 가능하다.

## 2. Dockerfile 작성 및 Image 빌드

오늘 최종 실습의 Dockerfile을 재구성하면 다음과 같다.

~~~dockerfile
FROM python:3.14-slim
WORKDIR /app

COPY main.py main.py
COPY connection.py connection.py

RUN pip install "fastapi[standard]" sqlalchemy pymysql cryptography

CMD ["fastapi", "run", "--reload"]
~~~

| 명령어 | 영어 원문 | 역할 |
| --- | --- | --- |
| FROM | From | 기반 이미지 지정 |
| WORKDIR | Working Directory | 이후 명령의 작업 경로 설정 |
| COPY | Copy | 빌드 컨텍스트의 파일을 이미지에 복사 |
| RUN | Run | 이미지 빌드 중 명령 실행 |
| CMD | Command | 컨테이너 실행 시 기본 명령 |
| ENV | Environment | 환경변수 지정 |
| ARG | Argument | 빌드 인자 지정 |
| EXPOSE | Expose | 컨테이너가 사용하는 포트 정보 명시 |
| ENTRYPOINT | Entry Point | 컨테이너 기본 실행 프로그램 지정 |

EXPOSE만으로 호스트 포트가 공개되는 것은 아니다. CMD는 파일을 복사하거나 패키지를 설치하는 명령과 달리 이미지의 실행 설정을 지정한다.

~~~bash
docker build -t myapp .
docker images
docker history myapp
~~~

| 요소 | 영어 원문 | 의미 |
| --- | --- | --- |
| build | Build | 이미지 생성 |
| -t | --tag | 이미지 이름 및 태그 지정 |
| myapp | 사용자 지정 이름 | 태그 생략 시 myapp:latest |
| . | Current Directory | 현재 디렉터리를 빌드 컨텍스트로 지정 |
| images | Images | 로컬 이미지 목록 조회 |
| history | History | 이미지 구성 이력 확인 |

latest는 가장 최신 버전임을 보장하지 않는다. 빌드 컨텍스트는 COPY 등의 작업에 사용할 수 있는 파일 범위이며 .dockerignore로 불필요한 파일과 비밀정보를 제외할 수 있다.

### Build Cache와 이미지 변경

Dockerfile을 수정해도 기존 이미지와 컨테이너에 자동 반영되지 않는다.

~~~mermaid
flowchart LR
    A[Dockerfile 수정] --> B[Image 재빌드]
    B --> C[새 Container 생성 및 실행]
~~~

실제 빌드 로그에서 다음 캐시 재사용을 확인했다.

~~~text
CACHED [2/4] WORKDIR /app
CACHED [3/4] COPY main.py main.py
CACHED [4/4] RUN pip install "fastapi[standard]"
~~~

변경되지 않은 빌드 결과를 재사용하는 Build Cache 덕분에 매번 모든 패키지를 다시 설치할 필요는 없다. COPY를 RUN보다 앞에 두면 소스 코드 변경이 패키지 설치 캐시까지 무효화할 수 있다. 실제 프로젝트에서는 의존성 파일을 먼저 복사해 패키지를 설치하고 소스를 나중에 복사하는 방식을 고려한다.

## 3. Docker Image 용량과 저장 구조

수업 초반 Python 3.10-slim을 사용했을 때 강사와 내 Docker 이미지의 용량 및 ID가 달랐다. 이후 실습 Dockerfile은 Python 3.14-slim으로 변경했다.

| 이미지 | 강사 DISK USAGE | 내 DISK USAGE | 강사 CONTENT SIZE | 내 CONTENT SIZE |
| --- | ---: | ---: | ---: | ---: |
| myapp:latest | 298 MB | 438 MB | 0 B | 105 MB |
| python:3.10-slim | 148 MB | 211 MB | 0 B | 47.6 MB |

- DISK USAGE: 이미지에 대해 Docker가 집계한 디스크 사용량.
- CONTENT SIZE: 이미지 저장소의 압축 콘텐츠 크기.
- U (In Use): 해당 이미지를 참조하는 컨테이너가 존재함.
- 여러 이미지가 레이어를 공유하므로 각 이미지 용량을 단순 합산하면 실제 전체 사용량과 달라질 수 있다.

~~~bash
docker version
docker info
docker image inspect myapp --format '{{.Architecture}}'
docker system df
~~~

내 환경에서 확인한 값:

| 항목 | 결과 |
| --- | --- |
| Docker Engine | 29.10.1 |
| Docker Desktop | 4.102.0 |
| Client | darwin/arm64 |
| Server | linux/arm64 |
| Storage Driver | overlayfs |
| driver-type | io.containerd.snapshotter.v1 |
| Image Architecture | arm64 |

containerd 이미지 저장소는 압축 콘텐츠와 압축 해제된 레이어를 함께 보존할 수 있다. 기존 저장 방식과의 차이로 용량이 달라질 수 있다. 강사의 CONTENT SIZE가 0 B였으므로 저장 방식 차이가 유력하지만, 강사 환경을 직접 확인하지 않았으므로 확정할 수 없다. 이미지 태그의 업데이트 시점, 아키텍처, 설치 패키지 버전도 영향을 줄 수 있다.

| 용어 | 설명 |
| --- | --- |
| CLI (Command Line Interface) | 명령줄 인터페이스 |
| Client | Docker 명령을 전달하는 프로그램 |
| Engine / Server | 이미지 및 컨테이너 관리 작업을 수행하는 서버 |
| containerd | 이미지 및 컨테이너 수명주기 관리 런타임 |
| runc | 컨테이너 프로세스를 실행하는 저수준 런타임 |
| overlayfs | 파일시스템 레이어를 겹쳐 관리하는 기술 |
| ARM64 / AArch64 | 64비트 ARM 아키텍처 |
| AMD64 | 64비트 x86 아키텍처 |
| VM (Virtual Machine) | 가상머신 |

## 4. FastAPI 실행 모드와 포트 매핑

| 항목 | fastapi dev | fastapi run |
| --- | --- | --- |
| 목적 | 개발 | 운영 |
| 기본 Host | 127.0.0.1 | 0.0.0.0 |
| 기본 Port | 8000 | 8000 |
| Reload 기본값 | 활성화 | 비활성화 |

개발 모드에서도 --host 0.0.0.0을 지정할 수 있다. 오늘은 fastapi run --reload를 사용해 모든 IPv4 인터페이스에서 요청을 받을 수 있도록 하면서 코드 변경 감지를 활성화했다. Reload는 개발 편의 기능이므로 실제 운영에서는 일반적으로 비활성화한다.

| 용어 | 영어 원문 / 의미 |
| --- | --- |
| IP | Internet Protocol |
| TCP | Transmission Control Protocol |
| HTTP | Hypertext Transfer Protocol |
| Host | 서비스를 실행하는 호스트 또는 연결 대상 |
| Port | 네트워크 서비스의 논리적인 접속 번호 |
| Binding | 특정 주소와 포트에서 연결을 받도록 설정 |
| 127.0.0.1 | Loopback Address, 자기 자신의 네트워크 환경 |
| localhost | 자기 자신을 가리키는 호스트 이름 |
| 0.0.0.0 | 모든 IPv4 인터페이스에 바인딩할 때 쓰는 주소 |

컨테이너의 localhost와 Mac의 localhost는 다르다.

~~~bash
docker run -p 9000:8000 myapp
~~~

-p는 --publish의 축약형이다. 왼쪽은 Host Port, 오른쪽은 Container Port이다.

~~~mermaid
flowchart LR
    A["Mac 브라우저: localhost:9000"] --> B["Docker Port Mapping: 9000 → 8000"]
    B --> C["FastAPI Container: 0.0.0.0:8000"]
~~~

접속 주소는 http://127.0.0.1:9000/docs 이다. 0.0.0.0:8000은 컨테이너 서버의 바인딩 정보이므로 Mac 브라우저의 접속 목적지로 사용하지 않는다. 모든 인터페이스 바인딩 및 포트 공개가 인터넷 전체에 자동으로 노출된다는 의미는 아니다. 로컬 전용 포트 공개는 -p 127.0.0.1:9000:8000으로 제한할 수 있다.

### Bind Mount와 Reload (추가 개념)

~~~bash
docker run -p 9000:8000 -v "$(pwd):/app" myapp
~~~

-v는 --volume이다. 위 예시는 현재 호스트 폴더를 /app에 연결하는 Bind Mount이다. COPY는 빌드 시점의 복사이며, Bind Mount는 호스트 파일을 컨테이너에서 직접 볼 수 있게 한다. --reload만으로는 COPY된 소스가 자동 갱신되지 않는다. Bind Mount와 함께 사용하면 개발 중 소스 수정이 반영될 수 있다. 패키지 변경이나 Dockerfile 변경에는 재빌드가 필요하다.

## 5. YAML과 Docker Compose

YAML은 YAML Ain't Markup Language라는 재귀적 약어(Recursive Acronym)이다. 초기 명칭은 Yet Another Markup Language였다. YAML은 프로그래밍 언어처럼 실행되는 코드가 아니라 데이터를 표현하는 직렬화 형식이다.

- YAML: 콜론, 들여쓰기, 하이픈 등으로 구조를 표현한다.
- Python: PEP 8에서 들여쓰기 4칸을 권장한다. 문법상 4칸만 허용되는 것은 아니다.
- YAML: 관례적으로 2칸 들여쓰기를 사용하고 동일 계층을 맞춘다. 들여쓰기에 Tab 문자를 사용할 수 없다.
- TOML: Tom's Obvious Minimal Language.
- JSON: JavaScript Object Notation.

VS Code의 Microsoft Container Tools 확장 프로그램을 설치하고 Container Runtime으로 Docker를 선택했다. 파일 위에 나타나는 Run All Services, Run Service는 CodeLens이며 터미널 명령 실행을 편리하게 해 준다. 확장 프로그램 없이도 Docker Compose를 사용할 수 있다.

### docker-compose.yml

오늘은 api 서비스는 직접 빌드하고 db 서비스는 MySQL 공식 이미지를 사용했다. 공개 TIL에서는 실습 비밀번호 대신 환경변수를 사용하는 예시로 변경했다.

~~~yaml
services:
  api:
    build: .
    ports:
      - "9000:8000"
    environment:
      DATABASE_URL: ${DATABASE_URL}

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: fastapi
~~~

실습에서는 DB 접속 정보를 connection.py에 직접 작성했지만, 공개 예시에서는 .env에서 제공하도록 변경한다. .env는 Git에 올리지 않는다. 로컬 학습용 값이며 실제 서비스에서는 별도의 제한된 권한 계정과 비밀정보 관리 방법을 사용한다.

~~~dotenv
# .env.example (실제 값은 로컬 .env에만 작성)
MYSQL_ROOT_PASSWORD=
DATABASE_URL=
~~~

DATABASE_URL 형식: mysql+pymysql://root:<비밀번호>@db:3306/fastapi (비밀번호에 URL 특수문자가 있으면 인코딩 필요).

| 항목 | 의미 |
| --- | --- |
| services | 실행할 서비스 정의 |
| api / db | 사용자가 정의한 서비스 이름 |
| build: . | 현재 폴더를 빌드 컨텍스트로 사용 |
| image | 미리 제작된 이미지 이름 |
| ports | 호스트와 컨테이너의 포트 연결 |
| environment | 컨테이너에 전달할 환경변수 |
| MYSQL_ROOT_PASSWORD | 초기 MySQL root 비밀번호 설정 |
| MYSQL_DATABASE | 최초 초기화 시 생성할 DB 이름 |

Compose는 기본적으로 프로젝트 네트워크를 생성한다. 같은 네트워크의 FastAPI는 DB 서비스명인 db를 호스트 이름으로 사용하여 MySQL의 3306번 포트로 접근한다. DB를 Mac 외부에 공개하기 위한 ports 설정은 두 컨테이너 사이의 통신에 필요하지 않다.

~~~mermaid
flowchart LR
    H["Mac :9000"] --> A["api / docker-api-1 :8000"]
    subgraph N[docker_default network]
        A -->|"db:3306"| D["db / docker-db-1"]
    end
~~~

### Compose 명령어와 약자

| 명령어 | 영어 원문 | 역할 |
| --- | --- | --- |
| docker compose up | Compose / Up | 서비스 생성 및 실행 |
| docker compose up --build | Build | 이미지 재빌드 후 실행 |
| docker compose up -d | --detach | 터미널과 분리하여 실행 |
| docker compose up --build -d --no-deps api | No Dependencies | 의존 서비스를 시작하지 않고 api만 재빌드·실행 |
| docker compose ps -a | --all | 정지된 컨테이너 포함 상태 조회 |
| docker compose logs api | Logs | api 서비스 로그 조회 |
| docker compose logs -f | --follow | 로그 실시간 추적 |
| docker compose logs api --tail 30 | Tail | 마지막 30줄 조회 |
| docker compose stop | Stop | 기존 컨테이너 정지 |
| docker compose start | Start | 정지된 컨테이너 재실행 |
| docker compose down | Down | 컨테이너 및 기본 네트워크 제거 |
| docker compose config | Configuration | 해석된 Compose 설정 확인 |

| 동작 | 서버 실행 | 컨테이너 존재 |
| --- | --- | --- |
| up | O | O |
| up -d | O | O |
| stop | X | O |
| down | X | X |

Detach는 터미널과 서버 실행의 연결을 분리하는 것이지 종료가 아니다. 이번 Docker Compose 화면의 d Detach 단축키로 실행을 유지하고 터미널로 돌아갈 수 있었다(실제 화면에서 제공되는 경우). Attached mode에서 Ctrl+C는 서비스 정지, logs -f에서 Ctrl+C는 로그 추적 종료이다.

### 데이터 영속성 (추가 개념)

오늘 YAML에는 명시적인 DB 볼륨이 없었다. MySQL 이미지가 익명 볼륨을 생성할 수 있으나 Compose down 후 다시 up할 때 이전 익명 볼륨을 자동으로 재연결한다고 보장할 수 없다. DB 데이터 보존에는 이름 있는 볼륨을 명시하는 것이 좋다.

~~~yaml
# 위 db 서비스에 추가할 설정 예시
services:
  db:
    volumes:
      - mysql_data:/var/lib/mysql
volumes:
  mysql_data:
~~~

이 코드는 기존 설정에 병합하는 추가 예시다. 기존 데이터가 이미 있다면 볼륨 변경 전에 백업 및 이관을 검토한다. down은 기본적으로 이름 있는 볼륨을 삭제하지 않지만 down -v는 관련 볼륨도 제거할 수 있어 주의한다.

## 6. MySQL 컨테이너 접속과 SQL 실습

~~~bash
docker compose up -d
docker exec -it docker-db-1 bash
# 또는 docker compose exec db bash
mysql -u root -p
~~~

| 명령어 | 영어 원문 | 의미 |
| --- | --- | --- |
| exec | Execute | 실행 중인 컨테이너에서 추가 명령 실행 |
| -i | --interactive | 표준 입력 유지 |
| -t (exec) | --tty | 가상 터미널 할당 (TTY: Teletypewriter 유래) |
| bash | Bourne Again Shell | Linux 셸 |
| -u | --user | MySQL 접속 계정 |
| -p (mysql) | --password | 비밀번호 입력 요청 |
| -h | --host | 접속 대상 서버 |
| -P (mysql) | --port | 접속 대상 포트 |
| -D | --database | 데이터베이스 선택 |

같은 -t도 docker build에서는 tag, docker exec에서는 tty이다. 같은 -p도 docker run에서는 publish, mysql에서는 password이다.

Mac 터미널에서 Docker 컨테이너의 Bash로 들어간 다음 MySQL 클라이언트를 실행한다. 비밀번호 입력 중 문자가 표시되지 않는 것이 정상이다.

~~~text
mac@... %     → Docker 명령어
bash-5.1#     → Linux 명령어
mysql>        → SQL 명령어
~~~

빈 입력 상태에서 Ctrl+D는 EOF(End Of File)를 전달한다. MySQL 클라이언트 종료 후 Bash로, Bash 종료 후 Mac 터미널로 복귀한다. 이때 exec로 실행한 셸만 종료되므로 컨테이너의 MySQL 서버는 계속 실행된다. Ctrl+C는 현재 작업의 중단(SIGINT), Mac Terminal의 Command+D는 화면 분할이므로 구분한다.

MySQL에 바로 접속하면서 DB까지 선택할 수도 있다.

~~~bash
docker compose exec db mysql -u root -p fastapi
~~~

### DB 선택과 테이블 생성

~~~sql
SHOW DATABASES;
USE fastapi;
SELECT DATABASE();
SHOW TABLES;
~~~

실제로 MySQL 8.0.46에 로그인한 후 fastapi, information_schema, mysql, performance_schema, sys 데이터베이스를 확인했다. fastapi는 MYSQL_DATABASE 초기화 설정으로 생성되었다. 당시 SHOW TABLES의 결과는 Empty set이었다.

| 시스템 DB | 역할 |
| --- | --- |
| information_schema | DB 메타데이터 조회 |
| mysql | 계정 및 권한 등 시스템 정보 |
| performance_schema | 성능 모니터링 |
| sys | 성능 관련 정보를 쉽게 조회하는 뷰 등 |

~~~sql
CREATE TABLE user (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50),
    age INT
);

SHOW TABLES;
DESC user;
SELECT * FROM user;
~~~

| 용어 | 풀네임 및 의미 |
| --- | --- |
| SQL | Structured Query Language |
| DB | Database |
| DBMS | Database Management System |
| RDBMS | Relational Database Management System |
| INT | Integer, 정수 |
| PK | Primary Key, 기본키 |
| AUTO_INCREMENT | Automatic Increment, 번호 자동 증가 |
| VARCHAR | Variable-length Character, 가변 길이 문자열 |
| DESC | DESCRIBE, 테이블 구조 확인 |
| SELECT | 데이터 조회 |
| INSERT INTO | 데이터 추가 |
| UPDATE | 데이터 수정 |
| DELETE | 데이터 삭제 |
| CRUD | Create, Read, Update, Delete |
| GPL | General Public License |

SQL 키워드는 MySQL에서 대소문자를 구분하지 않으나 가독성을 위해 대문자로 작성하는 것이 일반적이다. 테이블명과 컬럼명은 소문자 snake_case를 사용하는 관례가 있다. Linux MySQL에서는 설정에 따라 테이블명과 DB명의 대소문자를 구분할 수 있다.

### 테스트 데이터 추가 (복습용)

강사의 API 응답에는 세 명의 데이터가 있었지만 내 응답은 {"users":[]}였다. 테이블에 데이터가 없는지 SELECT로 확인한 뒤, 아래 INSERT를 한 번 실행한다. 기존 데이터가 있으면 중복 삽입에 주의한다.

~~~sql
INSERT INTO user (name, age)
VALUES
    ('alex', 20),
    ('bob', 30),
    ('chris', 40);

SELECT * FROM user;
~~~

AUTO_INCREMENT가 1에서 시작하는 빈 테이블이라면 id 1, 2, 3이 자동으로 생성된다. 이후 브라우저 새로고침만으로 새로운 데이터를 조회할 수 있다. INSERT 실행 완료 및 3건 반환은 오늘 대화에서 아직 확인하지 못했다.

## 7. SQLAlchemy: ORM과 Raw SQL

이전 FastAPI 프로젝트에서는 ORM 중심으로 DB를 조작했다. 이번 수업에서는 SQL 쿼리를 직접 작성한다.

~~~python
# ORM 방식 (User 모델 정의가 필요)
stmt = select(User)

# Raw SQL 방식
stmt = text("SELECT * FROM user;")
~~~

ORM은 Object-Relational Mapping이다. Python 클래스와 DB 테이블을 매핑하여 SQL을 구성한다. SQLAlchemy는 ORM뿐 아니라 Core(SQL Expression Language, text() 등)도 지원한다. Raw SQL도 SQLAlchemy Session을 이용해 실행할 수 있다. ORM으로 생성된 SQL은 직접 작성한 예시와 정확히 같지 않을 수 있다.

| 작업 | ORM 예시 | Raw SQL |
| --- | --- | --- |
| Create | session.add(user) | INSERT INTO |
| Read | select(User) | SELECT |
| Update | user.name = "Zoe" | UPDATE ... SET |
| Delete | session.delete(user) | DELETE FROM |

두 방식 모두 트랜잭션 관리가 필요하다. Raw SQL에 사용자 입력을 넣을 때 문자열 결합이 아니라 파라미터 바인딩을 사용해야 SQL Injection 위험을 줄일 수 있다.

~~~python
stmt = text("SELECT * FROM user WHERE id = :user_id")
result = session.execute(stmt, {"user_id": 1})
~~~

### connection.py

수업에서 수정한 Engine과 SessionFactory 구조를 정리한 예시이다. 공개 저장소에서는 환경변수로 DB 접속 정보를 받아오도록 변경했다.

~~~python
import os
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

DATABASE_URL = os.environ["DATABASE_URL"]

engine = create_engine(DATABASE_URL)

SessionFactory = sessionmaker(
    bind=engine,
    autoflush=False,
    autocommit=False,
    expire_on_commit=False,
)
~~~

| 구성 | 역할 |
| --- | --- |
| DATABASE_URL | DB 종류, 드라이버, 계정, Host, Port, DB명 |
| create_engine() | DB 연결 및 Connection Pool을 관리하는 Engine 생성 |
| sessionmaker() | Session 객체를 생성하는 팩토리 구성 |
| bind | Engine과 Session 연결 |
| autoflush | 특정 DB 작업 전 변경 내용 자동 전달 여부 |
| autocommit | SQLAlchemy 2.x에서는 False만 지원 |
| expire_on_commit | 커밋 후 ORM 객체 속성 만료 여부 |
| PyMySQL | MySQL 통신을 위한 Python DB 드라이버 |
| cryptography | 암호화 및 특정 MySQL 인증 방식 지원 |

Engine을 생성하는 것만으로 즉시 실제 DB 연결이 성립하는 것은 아니다. 일반적으로 첫 DB 연결이 필요한 시점에 연결한다.

### main.py

실습 내용 및 관찰된 응답 형태를 바탕으로 재구성한 조회 API 예시이다.

~~~python
from fastapi import FastAPI
from sqlalchemy import text

from connection import SessionFactory

app = FastAPI(title="도커 컨테이너 서버")

@app.get("/users", summary="전체 사용자 조회 API")
def get_users_handler():
    with SessionFactory() as session:
        stmt = text("SELECT * FROM user;")
        result = session.execute(stmt)
        users = [dict(row) for row in result.mappings().all()]

    return {"users": users}
~~~

- stmt = Statement (실행할 SQL 문).
- with 문은 세션의 사용 범위를 지정하고 종료 시 자원을 정리한다.
- execute()는 SQL 구문을 실행한다.
- mappings()는 행을 컬럼명과 값의 매핑으로 반환한다.
- all()은 모든 결과 행을 가져온다.
- FastAPI는 반환한 Python 데이터를 JSON 응답으로 직렬화한다.

~~~mermaid
flowchart LR
    A["GET /users"] --> B[FastAPI]
    B --> C[SessionFactory / Session]
    C --> D[Engine]
    D --> E[PyMySQL]
    E --> F["MySQL db:3306/fastapi"]
~~~

이전 실습에서 SQLite와 SQLAlchemy ORM, Alembic Migration을 사용했다. Alembic은 DB 스키마 변경 이력을 관리하고 적용하는 도구이며, Docker는 실행 환경을 제공한다. 오늘은 MySQL 클라이언트에서 직접 테이블을 생성했다.

## 8. Troubleshooting: 오늘 실제 발생한 오류

| 오류 / 증상 | 원인 | 해결 |
| --- | --- | --- |
| Unable to find image 'my:latest' locally | myapp을 my app으로 띄어 씀 | docker run -p 9000:8000 myapp |
| No such container: docker | docker-db-1 이름 중간에 공백 | docker exec -it docker-db-1 bash |
| ERR_CONNECTION_REFUSED (0.0.0.0:8000) | 컨테이너의 바인딩 주소로 브라우저 접속 시도 | localhost:9000 사용 |
| Failed to build 'crytography' | 패키지명 오타 | cryptography로 변경하고 재빌드 |
| bash: syntax error near unexpected token | Bash에서 SQL을 실행 | mysql -u root -p로 접속 후 SQL 입력 |
| ERROR 1046 (3D000): No database selected | 새 MySQL 세션에서 DB 선택 누락 | USE fastapi; |
| ImportError: cannot import name 'session_maker' from 'sqlalchemy' | 함수명과 import 경로 오류 | from sqlalchemy.orm import sessionmaker |
| NameError: name 'engine' is not defined | Engine 생성 코드 누락 | engine = create_engine(DATABASE_URL) 추가 |
| ERR_CONNECTION_REFUSED (127.0.0.1:9000) | 실제 FastAPI 컨테이너가 Exited (1) | 로그 확인 후 Python 코드 수정 및 API 재빌드 |
| {"users":[]} | API 응답은 성공, 조회 결과 또는 반환 리스트가 비어 있음 | SELECT * FROM user;로 DB 데이터 확인 후 필요한 경우 INSERT |

### 로그를 읽는 순서

~~~bash
docker compose ps -a
docker compose logs api --tail 30
~~~

실제 상태는 docker-api-1이 Exited (1), docker-db-1은 Up이었다. MySQL이 실행 중이어도 API가 시작 단계에서 실패하면 브라우저에 응답할 수 없다.

Traceback의 마지막 줄부터 확인한다.

~~~text
/app/main.py:5
from connection import SessionFactory

/app/connection.py:2
from sqlalchemy import session_maker

ImportError: cannot import name 'session_maker' from 'sqlalchemy'
~~~

수정 후 새로운 오류가 발생했다.

~~~text
/app/connection.py:8
bind=engine

NameError: name 'engine' is not defined
~~~

잘못된 import가 해결되면서 다음 줄의 오류가 드러난 것이다. 긴 라이브러리 내부 스택을 전부 읽기보다 마지막 오류 유형 및 직접 작성한 파일의 경로와 줄 번호를 먼저 확인한다.

~~~bash
# DB 컨테이너는 유지하고 API만 다시 빌드·실행
docker compose up --build -d --no-deps api
docker compose ps -a
docker compose logs api --tail 30
~~~

| 상태 / 오류 | 의미 |
| --- | --- |
| Exited (1) | 컨테이너의 기본 프로세스 비정상 종료 |
| Up | 컨테이너가 실행 중 (앱 정상 응답까지 보장하지는 않음) |
| ready for connections | MySQL 연결 준비 완료 |
| ERR_CONNECTION_REFUSED | TCP 연결을 받는 서버에 접속하지 못함 |
| HTTP 404 | 요청 경로에 해당하는 리소스 없음 |
| HTTP 422 | FastAPI 요청 데이터 검증 실패 등 |
| HTTP 500 | 서버 내부 오류 |
| HTTP 200 | 정상 응답 |

## 9. 실습 재현 순서 및 오늘의 결과

1. Dockerfile, docker-compose.yml, connection.py, main.py를 작성한다.
2. 예시를 재현할 경우 로컬 .env에 DB 비밀번호와 DATABASE_URL을 설정한다.
3. docker compose up --build -d로 이미지 빌드 및 컨테이너 실행.
4. docker compose ps -a, docker compose logs db로 상태와 DB 초기화 확인.
5. docker compose exec db mysql -u root -p fastapi로 DB 접속.
6. 테이블 생성 및 SELECT 실행, 필요 시 테스트 데이터 INSERT.
7. http://127.0.0.1:9000/docs 와 http://127.0.0.1:9000/users 접속.
8. 소스 변경 시 API 이미지를 재빌드하고 DB 데이터는 유지한다.

- [x] Docker Image 및 Container 생성
- [x] 이미지 레이어 캐시 재사용 확인
- [x] Host 9000 → Container 8000 포트 매핑 구성
- [x] Docker Compose로 FastAPI와 MySQL 서비스 구성
- [x] MySQL 로그인 및 fastapi 데이터베이스 조회
- [x] 패키지 오타, ImportError, NameError 해결
- [x] 브라우저 /users에서 {"users":[]} JSON 응답 확인
- [ ] DB의 실제 데이터 확인 및 예시 3건 삽입 후 응답 검증
- [ ] 명시적인 이름 있는 Volume으로 데이터 영속성 검증

## 10. 오늘의 핵심 약자 복습

| 약자 | 풀네임 |
| --- | --- |
| API | Application Programming Interface |
| CLI | Command Line Interface |
| GUI | Graphical User Interface |
| OS | Operating System |
| VM | Virtual Machine |
| CPU | Central Processing Unit |
| IP | Internet Protocol |
| TCP | Transmission Control Protocol |
| DNS | Domain Name System |
| HTTP | Hypertext Transfer Protocol |
| URL | Uniform Resource Locator |
| SQL | Structured Query Language |
| ORM | Object-Relational Mapping |
| CRUD | Create, Read, Update, Delete |
| EOF | End Of File |
| TTY | Teletypewriter |
| YAML | YAML Ain't Markup Language |
| TOML | Tom's Obvious Minimal Language |
| JSON | JavaScript Object Notation |
| pwd | Print Working Directory |
| cd | Change Directory |
| exec | Execute |
| rm | Remove |
| rmi | Remove Image |
| ps | Process Status (Unix 명령에서 유래) |
| df | Disk Free (Unix 명령에서 유래) |

## 11. 회고

오늘 Dockerfile과 Docker Compose의 역할이 다르다는 것을 이해했다. Dockerfile은 이미지 제작 방법을 정의하고 Compose는 여러 컨테이너의 실행과 네트워크 연결을 관리한다. 처음에는 서버가 출력한 0.0.0.0:8000에 직접 접속하거나 MySQL이 실행되면 FastAPI도 실행된다고 생각했지만, 포트 매핑과 컨테이너별 실행 상태를 구분하게 되었다.

특히 브라우저 연결 실패를 단순 네트워크 오류로만 보지 않고 docker compose ps와 logs를 이용해 실제 원인을 추적했다. SQLAlchemy의 Engine 및 Session 관계를 이해하고 Raw SQL 방식으로 API 응답까지 확인했다. 다음에는 MySQL 데이터 삽입 결과를 검증하고, 컨테이너를 다시 생성해도 DB 데이터가 유지되도록 Volume 설정을 실습할 예정이다.

### 공식 참고 문서

- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker containerd image store](https://docs.docker.com/engine/storage/containerd/)
- [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Docker volumes](https://docs.docker.com/engine/storage/volumes/)
- [FastAPI CLI](https://fastapi.tiangolo.com/fastapi-cli/)
- [SQLAlchemy Session Basics](https://docs.sqlalchemy.org/en/20/orm/session_basics.html)
- [MySQL 8.0 Reference Manual](https://dev.mysql.com/doc/refman/8.0/en/)
