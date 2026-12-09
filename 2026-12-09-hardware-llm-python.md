# 컴퓨터 하드웨어와 LLM 추론 기초 (2026-12-09)

> **오늘의 목표** · CPU, 메모리, 저장장치의 역할을 구분하고 GPU와 HBM이 LLM 추론에 왜 중요한지 이해한다. Python의 상수 명명 규칙도 함께 정리한다.

## 1. 컴퓨터의 핵심 하드웨어

| 약어 | Full Name | 역할 |
| --- | --- | --- |
| CPU | Central Processing Unit | 명령어 실행, 연산, 제어 |
| RAM | Random Access Memory | 실행 중인 프로그램과 데이터를 임시 저장 |
| SSD | Solid State Drive | 반도체 기반 비휘발성 저장장치 |
| HDD | Hard Disk Drive | 자기 디스크 기반 비휘발성 저장장치 |

CPU는 연산을 수행하고, RAM은 실행 중 필요한 데이터를 빠르게 제공한다. SSD와 HDD는 전원이 꺼져도 데이터를 보관한다. 이 세 가지는 컴퓨터의 주요 구성 요소이며, 컴퓨터에는 이외에도 입출력 장치 등이 필요하다.

연구실에 비유하면 CPU는 실험하는 연구원, RAM은 지금 사용하는 실험대, SSD/HDD는 시약과 샘플을 보관하는 저장고에 해당한다. 실험대가 넓으면 더 많은 재료를 동시에 꺼내 놓을 수 있지만 연구원 자체의 작업 속도가 빨라지는 것은 아니다.

## 2. GPU와 HBM

- **GPU (Graphics Processing Unit)**: 그래픽 연산을 위해 발전한 처리장치. 많은 연산을 병렬로 처리하기에 유리하여 딥러닝 학습과 추론에 활용된다.
- **HBM (High Bandwidth Memory)**: 여러 DRAM(Dynamic Random Access Memory) 칩을 수직 적층하고 넓은 인터페이스를 사용해 높은 메모리 대역폭을 확보하는 메모리. 게임 전용이 아니라 AI 가속기와 HPC(High Performance Computing)에도 활용된다.

CPU는 범용 제어 및 다양한 연산에, GPU는 대규모 데이터 병렬 연산에 강점이 있다. HBM은 연산 장치가 아니라 연산에 필요한 데이터를 공급하는 메모리라는 점을 구분해야 한다.

### 메모리 용량, 대역폭, 지연시간

| 개념 | 의미 | 비유 |
| --- | --- | --- |
| Capacity | 저장 가능한 데이터의 양 (GB 등) | 창고 크기 |
| Bandwidth | 단위 시간에 전송 가능한 데이터의 양 (GB/s 등) | 도로 차선 수 |
| Latency | 요청 후 데이터에 접근하기까지 걸리는 시간 | 출발부터 도착까지 걸리는 시간 |

GPU가 아무리 빠르더라도 데이터를 충분히 공급받지 못하면 연산 장치가 기다릴 수 있다. 이를 Memory Bottleneck(메모리 병목)이라고 한다. HBM은 높은 대역폭으로 이러한 병목을 줄이는 데 도움을 주지만 모든 작업의 성능이 반드시 향상되는 것은 아니다.

## 3. LLM 추론과 하드웨어의 관계

LLM은 **Large Language Model**의 약자다. 학습(Training)은 모델 파라미터를 최적화하는 과정이며 추론(Inference)은 학습된 모델로 새로운 입력에 대한 결과를 생성하는 과정이다.

오늘 실습한 Llama 모델의 데이터 흐름을 개념적으로 나타내면 다음과 같다.

~~~mermaid
flowchart TD
    A["SSD: GGUF 모델 파일"] --> B["RAM 또는 GPU 메모리: 가중치 및 추론 데이터"]
    B --> C["CPU 또는 GPU: 추론 연산"]
    C --> D["생성된 토큰 및 응답"]
~~~

실제 구현에서는 메모리 매핑, 캐싱 및 GPU 오프로딩 등으로 데이터를 읽는 방식이 달라질 수 있다.

~~~python
from llama_cpp import Llama

llm = Llama(
    model_path="./models/Llama-3.2-1B-Instruct-Q4_K_M.gguf",
    n_ctx=4096,
    n_threads=2,
    verbose=False,
    chat_format="llama-3",
)
~~~

| 설정 | 의미 |
| --- | --- |
| model_path | 모델 파일 경로 |
| n_ctx | 입력과 생성 토큰을 포함하는 컨텍스트 크기 |
| n_threads | 주요 CPU 추론 연산에 사용할 스레드 수 |
| n_gpu_layers | GPU로 오프로딩할 모델 레이어 수에 관한 설정 (위 예시에서는 지정하지 않음) |
| verbose | 상세 로그 출력 여부 |
| chat_format | 대화 메시지를 모델 입력으로 구성하는 형식 |

### 보충: 모델 크기와 양자화

파일명에서 1B는 약 10억 개의 파라미터 규모를 뜻한다. GGUF(GGML Universal File) 형식은 모델 가중치와 메타데이터 등을 저장하는 형식이다. Q4_K_M은 여러 양자화 형식을 조합한 4비트 계열 설정이다. Quantization(양자화)은 숫자 표현에 필요한 비트 수를 줄여 모델의 저장 및 메모리 요구량을 낮추는 기법으로, 정확도와 성능의 절충이 발생할 수 있다.

예를 들어 10억 개 파라미터를 FP16(16-bit Floating Point)으로만 저장한다면 이론적으로 약 2 GB, 4비트로만 저장한다면 약 0.5 GB가 필요하다. 실제 파일 크기와 추론 메모리는 양자화 메타데이터, 혼합 정밀도, KV(Key-Value) 캐시 및 기타 버퍼 때문에 이 계산과 다르다.

Apple Silicon은 CPU와 GPU가 통합 메모리를 공유하는 UMA(Unified Memory Architecture)를 사용한다. 따라서 독립 GPU에 별도의 VRAM을 두는 구조와 메모리 배분 방식이 다르다. 통합 메모리라고 해서 모든 데이터 전송 비용이 사라지는 것은 아니다.

## 4. Python 명명 규칙과 상수

Python에서는 변경하지 않을 값의 이름을 대문자와 밑줄로 작성하는 관례가 있다. PEP 8(Python Enhancement Proposal 8)은 Python 코드 스타일 가이드다.

| 대상 | 명명 규칙 | 예시 |
| --- | --- | --- |
| 변수 | snake_case | user_prompt |
| 함수 | snake_case | create_chat_handler |
| 클래스 | PascalCase (CapWords) | PostResponse |
| 상수 | UPPER_SNAKE_CASE | SYSTEM_PROMPT |
| 모듈 | 소문자, 필요 시 밑줄 | connection_async.py |

~~~python
SYSTEM_PROMPT = "당신은 친절한 AI입니다."
MAX_TOKENS = 256
TEMPERATURE = 0.7
~~~

Python에서 대문자 이름은 값을 변경하지 않겠다는 개발자 간의 약속이지 강제적인 문법 제약은 아니다.

~~~python
MAX_TOKENS = 256
MAX_TOKENS = 512  # Python 런타임에서 재할당 가능
~~~

타입 검사기로 재할당을 감지하도록 의도를 표현할 수도 있다.

~~~python
from typing import Final

MAX_TOKENS: Final[int] = 256
~~~

Final 역시 런타임에서 값 변경을 차단하지 않는다.

## 5. 핵심 약어 사전

| 약어 | Full Name | 의미 |
| --- | --- | --- |
| NPU | Neural Processing Unit | 신경망 연산 특화 장치 |
| TPU | Tensor Processing Unit | 텐서 연산 특화 장치 |
| DRAM | Dynamic Random Access Memory | 동적 임의 접근 메모리 |
| SRAM | Static Random Access Memory | 정적 임의 접근 메모리 |
| VRAM | Video Random Access Memory | 그래픽용 메모리 |
| HBM | High Bandwidth Memory | 고대역폭 메모리 |
| SoC | System on Chip | 여러 시스템 구성요소를 통합한 칩 |
| UMA | Unified Memory Architecture | 통합 메모리 아키텍처 |
| I/O | Input/Output | 입출력 |
| HPC | High Performance Computing | 고성능 컴퓨팅 |

## 6. 복습

1. RAM과 SSD의 차이는? → RAM은 작업 중 필요한 데이터를 임시로 보관하고 SSD는 전원이 꺼져도 데이터를 보관한다.
2. GPU와 HBM의 차이는? → GPU는 연산하고 HBM은 높은 대역폭으로 데이터를 공급한다.
3. n_ctx를 늘리면 어떤 영향이 있는가? → 일반적으로 KV 캐시 등 추론 메모리 요구량이 증가할 수 있다.
4. 대문자로 이름을 작성하면 Python에서 값 변경이 불가능한가? → 아니다. 상수 명명 관례이며 Final은 정적 타입 검사에 활용할 수 있다.

## 참고 자료

- [이전 학습: FastAPI와 모델 서빙](2026-12-08-fastapi-model-serving.md)
- [llama-cpp-python API 문서](https://llama-cpp-python.readthedocs.io/en/latest/api-reference/)
- [PEP 8 — Naming Conventions](https://peps.python.org/pep-0008/#naming-conventions)
- [Python typing.Final](https://docs.python.org/3/library/typing.html#typing.Final)

*수업 내용과 대화에서 정리한 보충 개념을 함께 기록했다. 위 LLM 코드는 개념 복습용이며 이 기록을 작성하면서 별도로 실행 테스트하지 않았다.*
