# LLM Serving · OpenAI API · Docker · Bash (2026-12-10)

> **오늘의 목표** · 로컬 LLM의 대화 이력과 토큰을 관리하고, 원격 OpenAI API를 FastAPI에 연결한다. 동시 추론의 병목과 실행 환경의 재현성을 이해하고 Docker와 셸의 관계를 정리한다.

## 1. 로컬 LLM: Conversation History와 Streaming

이전 실습에서는 FastAPI의 lifespan에서 GGUF 모델을 한 번 로딩하고 app.state.llm을 통해 재사용했다. 이번에는 질문과 응답을 리스트에 누적하여 이전 대화를 참고하도록 확장했다.

| 개념 | 역할 |
| --- | --- |
| System Prompt | 모델의 역할과 응답 규칙을 지정 |
| User Message | 사용자의 질문 |
| Assistant Message | 모델이 생성한 응답 |
| Generator | 값을 순차적으로 생성하는 객체 |
| StreamingResponse | 생성되는 데이터를 클라이언트에게 순차 전송 |

~~~python
context = [{"role": "system", "content": SYSTEM_PROMPT}]

# 단일 사용자·순차 요청 학습용 예시
context.append({"role": "user", "content": user_prompt})

def token_generator():
    response = llm.create_chat_completion(
        messages=context,
        max_tokens=256,
        temperature=0.7,
        stream=True,
    )
    assistant_prompt = ""
    for chunk in response:
        token = chunk["choices"][0]["delta"].get("content")
        if token:
            assistant_prompt += token
            yield token

    context.append({"role": "assistant", "content": assistant_prompt})

return StreamingResponse(token_generator(), media_type="text/plain")
~~~

위 코드는 기존 FastAPI 핸들러 안에서 사용할 핵심 부분을 나타낸 예시다. 실제 다중 사용자 서비스에서는 전역 context 공유를 피하고 사용자별 대화 상태 및 동시 요청을 관리해야 한다. 전송이 중단되거나 추론이 실패했을 때의 이력 정리도 별도로 설계한다.

### 오류와 해결

| 오류 원인 | 해결 |
| --- | --- |
| 딕셔너리를 소괄호로 작성 | 중괄호를 사용하여 key-value 구성 |
| 메시지 필드명 context | content 사용 |
| create_chat_completion(message=...) | messages=... 사용 |
| assistant_prompt가 빈 문자열로 유지 | 생성한 token을 +=로 누적 |
| dict.get["content"] | 메서드는 get("content")로 호출 |
| 정의되지 않은 context | 시스템 프롬프트를 포함한 리스트 초기화 |

Mac zsh에서 요청 테스트:

~~~bash
curl -N -X POST http://127.0.0.1:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"user_prompt": "Python이 뭐야?"}'
~~~

- Mac에서는 curl.exe가 아니라 curl을 사용한다. PowerShell의 --% 문법은 사용하지 않는다.
- -N은 curl의 출력 버퍼링을 비활성화한다. API 주소와 JSON 필드명은 실제 FastAPI 코드와 일치해야 한다.
- 서버는 별도 터미널에서 실행한다. 일반 텍스트 스트리밍과 SSE는 전송 형식이 다르다.

## 2. Token Management (토큰 관리)

토큰은 모델의 텍스트 처리 단위이며 인증용 JWT(JSON Web Token)와는 다르다. 문자 수와 토큰 수는 동일하지 않으며 언어와 토크나이저에 따라 달라진다.

| 파라미터 | 의미 | 실습 값 |
| --- | --- | --- |
| n_ctx | 모델에 설정한 컨텍스트 크기 | 4096 |
| max_tokens | 한 번의 응답에서 생성할 최대 토큰 수 | 256 |
| temperature | 샘플링의 무작위성 조절 | 0.7 |

입력 토큰(시스템 프롬프트 + 이전 대화 + 현재 질문 + 채팅 템플릿 특수 토큰)과 출력 토큰의 합이 컨텍스트 예산을 넘지 않도록 관리한다. 이번 설정에서 출력용으로 256개를 확보하면 입력 예산은 최대 3840개이며, 실제 구현에서는 여유 공간도 고려한다.

~~~python
tokens = llm.tokenize("Python이 뭐야?".encode("utf-8"))
print(len(tokens))
~~~

개별 문자열의 토큰 수를 측정하는 예시이며 실제 전체 입력은 채팅 템플릿까지 반영해야 정확하다.

| 관리 방법 | 설명 | 한계 |
| --- | --- | --- |
| Sliding Window | 오래된 대화를 제거하고 최근 대화를 유지 | 이전 맥락 유실 |
| Summarization | 이전 대화를 요약하여 압축 | 세부 정보 누락 가능 |
| Context Window 확장 | 더 큰 n_ctx 사용 | 메모리·연산 비용 증가 가능 |
| RAG (Retrieval-Augmented Generation) | 질문과 관련 있는 외부 정보를 검색해 입력에 포함 | 검색 정확도 및 토큰 예산 관리 필요 |

~~~python
MAX_HISTORY = 5
# 현재 사용자 메시지까지 append한 시점
# 시스템 메시지 + 최근 5쌍의 대화 + 현재 질문 유지
if len(context) > 2 * MAX_HISTORY + 2:
    context[:] = [context[0]] + context[-(2 * MAX_HISTORY + 1):]
~~~

위 코드는 정상적인 user/assistant 교대 이력을 전제로 한 대화 횟수 제한 예시다. 토큰 수를 보장하는 것은 아니므로 긴 질문을 별도로 검증해야 한다. KV Cache(Key-Value Cache)는 이전 토큰의 attention 계산 중 K/V 값을 저장하여 재계산을 줄이는 기술이며 대화 이력 저장과는 다른 개념이다.

## 3. 환경변수와 Configuration 분리

| 파일 | 역할 | GitHub 공유 |
| --- | --- | --- |
| .env | 실제 API Key, DB 비밀번호, Secret Key | 금지 |
| .gitignore | Git 추적에서 제외할 파일 지정 | 가능 |
| .env.example | 필요한 환경변수의 이름과 빈 예시 | 가능 |
| config.py | 환경변수 로딩·유효성 검증 | 가능 |

~~~dotenv
# .env.example (실제 키를 넣지 않는다)
OPENAI_API_KEY=
~~~

~~~gitignore
.env
.venv/
__pycache__/
*.pyc
~~~

이미 추적 중인 .env는 .gitignore만 추가해도 추적이 해제되지 않는다. git rm --cached .env를 사용하여 로컬 파일을 유지하면서 인덱스에서 제거할 수 있다. 이미 원격 저장소에 노출된 키는 즉시 폐기·재발급하고 필요한 경우 이력도 정리해야 한다.

### config.py

~~~python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    openai_api_key: str
    model_config = SettingsConfigDict(env_file=".env")

settings = Settings()
~~~

Settings 인스턴스는 클래스 정의 바깥에서 생성한다. env_file의 상대 경로는 실행 작업 디렉터리를 기준으로 해석되므로 프로젝트 루트에서 실행한다. 필수 환경변수가 없으면 검증 오류가 발생한다. API Key를 로그에 출력하지 않는다.

~~~python
from config import settings
from openai import AsyncOpenAI

client = AsyncOpenAI(api_key=settings.openai_api_key)
~~~

설정 파일과 애플리케이션 로직을 분리하면 키 교체 시 소스 코드를 변경할 필요가 없다. 이미 생성된 설정 객체에 변경 사항을 반영하려면 서버를 다시 시작하거나 별도 갱신 로직을 구현해야 한다.

## 4. OpenAI Responses API와 Structured Outputs

로컬 Llama 추론에서 원격 모델 호출로 확장한다. 사용자에게는 FastAPI가 서버이지만, OpenAI API에 대해서는 FastAPI가 클라이언트가 된다.

~~~mermaid
flowchart LR
    U[사용자 / curl] --> F[FastAPI]
    F -->|API 요청| O[OpenAI API]
    O -->|스트리밍 이벤트| F
    F -->|SSE| U
~~~

| 항목 | Local LLM | Remote LLM |
| --- | --- | --- |
| 추론 위치 | 로컬 Mac | 원격 API 서버 |
| 라이브러리 | llama_cpp | openai |
| 모델 로딩 | 로컬 모델 파일 | 원격 API 이용 |
| 인증 | 로컬 실습 자체에는 API Key 불필요 | API Key 필요 |
| 비동기 처리 | 공유 모델 접근 안전성 고려 | 네트워크 I/O await / async for |

Structured Outputs는 모델이 반환하는 데이터를 지정된 JSON 스키마에 맞추는 기능이다. Pydantic BaseModel과 Field를 이용하여 스키마를 선언한다.

~~~python
import json
from fastapi import FastAPI, Body
from fastapi.responses import StreamingResponse
from pydantic import BaseModel, Field
from openai import AsyncOpenAI
from config import settings

client = AsyncOpenAI(api_key=settings.openai_api_key)
app = FastAPI(title="OpenAI API 호출 서버")

class OpenAIResponse(BaseModel):
    result: str = Field(description="최종 답변")
    keywords: list[str] = Field(description="주요 키워드 3개")
    confidence: float = Field(description="모델의 자체 평가값, 0~1")

@app.post("/chat-gpt", summary="ChatGPT API")
async def call_chat_gpt(user_prompt: str = Body(embed=True)):
    async def event_generator():
        async with client.responses.stream(
            model="gpt-4.1-mini",
            input=[
                {"role": "system", "content": "한 줄로 짧게 답변"},
                {"role": "user", "content": user_prompt},
            ],
            text_format=OpenAIResponse,
        ) as stream:
            async for event in stream:
                if event.type == "response.output_text.delta":
                    data = json.dumps({"delta": event.delta}, ensure_ascii=False)
                    yield f"data: {data}\n\n"

    return StreamingResponse(
        event_generator(), media_type="text/event-stream"
    )
~~~

- AsyncOpenAI를 import했다면 인스턴스 생성 시에도 AsyncOpenAI를 사용한다.
- Body는 대문자로 시작하며, BaseModel과 Field의 import가 필요하다.
- responses.parse()는 비스트리밍 구조화 응답을 파싱하는 용도이고, 스트리밍은 responses.stream()의 async with와 async for를 사용한다.
- SSE(Server-Sent Events)는 data:와 빈 줄 등 이벤트 프레이밍 규칙을 사용한다. 여기서 delta는 완성된 JSON이 아니라 생성 중인 텍스트 조각이다. 최종 구조화 데이터와 오류·거절 응답 처리는 별도로 검증해야 한다.
- Field의 description만으로 키워드 수나 confidence 범위를 강제할 수 없다. 실제 제약과 검증이 필요하며 confidence는 검증된 정답 확률이 아니다.

실행 예시:

~~~bash
python -m pip install openai pydantic-settings
fastapi dev main.py
~~~

~~~bash
curl -N -X POST http://127.0.0.1:8000/chat-gpt \
  -H "Content-Type: application/json" \
  -d '{"user_prompt": "Python이 뭐야?"}'
~~~

## 5. LLM Serving과 동시성

웹 서버는 여러 사용자의 요청을 동시에 받을 수 있어야 한다. 하지만 하나의 로컬 Llama 객체를 여러 스레드에서 동시에 사용하면 내부 추론 상태를 공유하므로 안전하지 않을 수 있다. FastAPI의 async만으로 모델의 병렬 추론 능력이 생기지는 않는다.

~~~mermaid
flowchart LR
    A[사용자 A] --> W[FastAPI]
    B[사용자 B] --> W
    C[사용자 C] --> W
    W --> Q[대기열 및 접근 제어]
    Q --> M[LLM 추론]
~~~

| 개념 | 설명 |
| --- | --- |
| Concurrency | 여러 작업을 진행 가능하도록 관리하는 동시성 |
| Parallelism | 여러 작업을 실제로 동시에 실행하는 병렬성 |
| Race Condition | 공유 상태에 대한 접근 순서에 따라 결과가 달라지는 문제 |
| Thread Safety | 여러 스레드에서 접근해도 안전하게 동작하는 특성 |
| Lock | 공유 자원에 대한 동시 접근을 제한 |
| Queue | 요청을 대기열에 보관 |
| Batching | 여러 요청을 묶어 추론 |
| Continuous Batching | 추론 중 새로운 요청을 배치에 동적으로 편입 |
| Model Replication / Load Balancing | 여러 모델 인스턴스 및 서버로 부하 분산 |

동기 Generator를 사용하는 단일 프로세스 학습용 예시:

~~~python
from threading import Lock
llm_lock = Lock()

def token_generator(messages):
    with llm_lock:
        for chunk in llm.create_chat_completion(
            messages=messages, stream=True, max_tokens=256
        ):
            token = chunk["choices"][0]["delta"].get("content")
            if token:
                yield token
~~~

Lock은 추론 시작뿐 아니라 스트리밍 반복이 끝날 때까지 유지해야 한다. 처리량 개선 자체보다는 안전한 접근을 위한 방법이다. Lock이 FIFO를 보장하는 것은 아니며 프로세스 간 공유 상태도 해결하지 못한다. 여러 사용자의 대화 기록은 별도 세션으로 격리한다. 대규모 서빙에서는 vLLM 등의 엔진을 활용하여 배치·스케줄링을 최적화할 수 있다.

## 6. Docker: 실행 환경의 재현성

Docker는 Google Drive와 같은 파일 저장 서비스가 아니라 프로그램과 의존성을 이미지로 패키징하고 컨테이너에서 실행하는 기술이다. Mac의 Docker Desktop은 Linux 컨테이너를 실행하기 위한 VM을 사용한다. Docker는 호환되는 실행 환경에서 동작하며 운영체제 커널 자체를 이미지에 포함하는 것은 아니다.

| 용어 | 의미 | 연구실 비유 |
| --- | --- | --- |
| Dockerfile | 이미지를 빌드하는 명령이 담긴 파일 | 실험 프로토콜 |
| Image | 실행에 필요한 사용자 공간과 파일의 패키지 | 표준화된 실험실 패키지 |
| Container | 이미지에서 생성한 격리된 실행 환경 | 실제 실험이 진행되는 실험실 |
| Docker Hub | 이미지를 저장·공유하는 레지스트리 | 표준 패키지 저장소 |
| Build / Pull / Run | 이미지 생성 / 다운로드 / 컨테이너 실행 | 준비 / 확보 / 실험 |
| Docker Compose | 여러 컨테이너의 실행 구성을 관리 | 여러 실험실의 운영 계획 |
| Volume | 컨테이너와 별도로 데이터를 지속 저장 | 시료 보관소 |

내 컴퓨터에 Python이나 MySQL을 직접 설치하지 않아도 호환되는 Docker 이미지 안의 프로그램을 실행할 수 있다. 단 Docker 자체와 충분한 로컬 자원이 필요하다. Docker Desktop에서 실행하는 컨테이너는 일반적으로 내 컴퓨터의 CPU·RAM을 사용하며 Google Colab처럼 원격 컴퓨팅 자원을 자동 제공하는 것은 아니다.

~~~bash
docker run --rm hello-world
docker run --rm python:3.12 python --version
~~~

이미지가 없으면 레지스트리에서 가져오고, 이미 있으면 로컬 이미지를 사용할 수 있다. --rm은 종료된 컨테이너를 자동 제거하며 이미지까지 삭제하지는 않는다.

### 직접 설치, 가상환경, Docker 비교

| 항목 | Python + .venv | Docker |
| --- | --- | --- |
| 격리 범위 | Python 패키지 | 프로세스 및 사용자 공간·시스템 의존성 |
| 초기 구성 | 비교적 간단 | 이미지·포트·볼륨 등 추가 구성 |
| 디버깅 | 로컬 IDE 연동 편리 | 컨테이너 연동 설정 필요할 수 있음 |
| RAM·저장공간 | 대체로 작음 | Mac VM과 이미지의 추가 비용 |
| 재현성 | 버전·의존성 잠금에 의존 | 이미지 기반 공유에 유리 |
| 활용 | 개인 개발, Notebook, 네이티브 모델 추론 | 팀 환경 통일, DB/Redis 실행, 배포 |

개발은 .venv에서 하고 Redis·MySQL은 Docker에서 실행하며, 완성된 애플리케이션을 이미지로 배포할 수도 있다. Apple Silicon의 PyTorch MPS 및 llama.cpp Metal 가속은 일반적인 Docker Desktop Linux 컨테이너에서 그대로 이용할 수 없으므로 로컬 네이티브 실행이 유리할 수 있다. 연구에서도 GUIDE-seq와 같은 분석 파이프라인의 도구 버전을 통일하고 재현성을 확보하는 데 Docker를 활용할 수 있다.

### Mac 설치 실습: Rosetta 및 PATH

Rosetta 2는 Apple Silicon에서 Intel용 명령어를 실행하도록 지원하는 기술이다. ARM64 이미지 실행에는 필요하지 않다. Docker에서 AMD64 이미지 실행 시에는 호환 에뮬레이션이 필요하며 Rosetta는 지원 환경에서 이를 가속할 수 있다.

zsh: command not found: docker 오류가 발생하면 Docker 앱과 CLI의 설치 및 PATH를 구분하여 확인한다.

~~~bash
ls -l ~/.docker/bin/docker
ls -l /usr/local/bin/docker
ls -l /Applications/Docker.app/Contents/Resources/bin/docker
~~~

사용자 경로에 CLI가 존재할 때의 예시:

~~~bash
export PATH="$HOME/.docker/bin:$PATH"
docker --version
docker info
docker run --rm hello-world
~~~

PATH 변경이 정상적으로 작동한 경우 ~/.zshrc에 해당 export를 한 번만 추가하면 이후 zsh 세션에도 적용할 수 있다. 실제 오류 원인 및 설치 성공 여부는 위 명령의 결과로 확인해야 한다.

## 7. Bash와 Shell

Bash(Bourne Again SHell)는 Bourne Shell(sh)을 개선한 셸이다. Terminal은 명령어를 입력하고 결과를 보여주는 인터페이스이며, Shell은 명령어를 해석하고 프로그램을 실행한다. OS(Operating System)는 자원과 시스템 호출 등을 관리한다.

~~~mermaid
flowchart LR
    U[사용자] --> T[Terminal]
    T --> S[Shell: Bash / Zsh]
    S --> O[OS 및 외부 프로그램]
~~~

| 용어 | Full Name | 의미 |
| --- | --- | --- |
| GUI | Graphical User Interface | 그래픽 사용자 인터페이스 |
| CLI | Command Line Interface | 명령줄 인터페이스 |
| Bash | Bourne Again SHell | 널리 사용되는 셸과 스크립트 언어 |
| Zsh | Z Shell | macOS에서 기본으로 사용되는 셸 |

~~~bash
echo $SHELL     # 설정된 로그인 셸
pwd             # Print Working Directory
ls              # 파일 목록
cd project      # Change Directory
mkdir examples  # Make Directory
~~~

git, python, uv, pip, docker는 셸을 통해 실행하는 외부 프로그램이다. Python은 범용 프로그래밍 언어이며 Bash는 시스템 제어와 반복 작업 자동화에 특히 유용하다.

~~~bash
docker run --rm -it ubuntu bash
~~~

run은 컨테이너를 생성·실행하고 -i는 표준 입력을 열어 두며 -t는 가상 터미널을 할당한다. 마지막 bash는 컨테이너 내부에서 실행할 명령이다. Mac의 Zsh와 컨테이너의 Bash는 서로 다른 셸 세션이다. exit로 종료한다.

## 8. 오늘의 복습 체크리스트

- [ ] 로컬 LLM에서 role/content 및 messages 규격을 이해한다.
- [ ] 대화 이력과 실제 입력·출력 토큰 예산의 차이를 설명한다.
- [ ] .env를 Git에 노출하지 않고 Settings로 읽는다.
- [ ] FastAPI가 OpenAI API의 클라이언트가 될 수 있는 이유를 설명한다.
- [ ] Structured Outputs와 SSE의 차이를 이해한다.
- [ ] 웹 서버의 동시성과 공유 LLM의 추론 안전성을 구분한다.
- [ ] Docker Image와 Container의 차이를 설명한다.
- [ ] Docker CLI 정상 실행 여부를 확인한다.
- [ ] Terminal, Shell, OS의 역할을 구분한다.

## 9. 오늘의 핵심 정리

LLM 서비스 개발은 단순한 추론 코드 작성에 그치지 않는다. 대화 맥락 관리, 토큰 예산, 비동기 네트워크 통신, 구조화된 응답, 인증 정보 보호, 동시 접근 제어, 실행 환경 재현성까지 고려해야 한다. Git이 코드의 변경 이력을 관리한다면 Docker는 일관된 실행 환경을 제공하고 Bash는 개발·운영 명령의 자동화를 지원한다.

> **검증 범위:** 오늘 대화 및 실습 내용을 바탕으로 정리한 학습 기록이다. 코드 예시는 실제 로컬 서버, OpenAI API 및 Docker 환경에서 통합 실행 검증을 완료했다는 의미가 아니다. 실제 API 키 및 개인 경로는 포함하지 않았다.
