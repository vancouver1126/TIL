# FastAPI 학습 정리 (2026-12-08) · X-ray 예측 API와 응답 스키마

> **오늘의 목표** · 진료기록 화면에서 예측 버튼을 눌렀을 때 사진이 모델로 어떻게 전달되고, 결과가 DB와 화면에 어떤 형태로 남는지 따라간다.

## 목차

1. [진료기록에서 예측 결과가 나오기까지](#1-진료기록에서-예측-결과가-나오기까지)
2. [내가 맡은 응답 스키마](#2-내가-맡은-응답-스키마)
3. [PyTorch 모델과 가중치 파일](#3-pytorch-모델과-가중치-파일)
4. [SQLAlchemy와 비동기 복습](#4-sqlalchemy와-비동기-복습)
5. [Git 작업 흐름과 실행 환경](#5-git-작업-흐름과-실행-환경)
6. [모델 평가에서 확인한 것](#6-모델-평가에서-확인한-것)
7. [LLM과 Transformer 입문](#7-llm과-transformer-입문)

## 1. 진료기록에서 예측 결과가 나오기까지

[게시물 조회 실습](2026-12-01-fastapi.md)에서는 `post_id`로 글을 찾았다. 7일차 팀 과제에서는 `record_id`로 진료기록을 찾는다. 진료기록에 올려 둔 X-ray를 읽어 모델에 넣고, 결과를 저장해 화면에서 다시 찾아볼 수 있게 만든다.

| API | 언제 호출하나 | 서버에서 하는 일 |
| --- | --- | --- |
| `POST /api/v1/medical-records/{record_id}/predict` | **AI 예측 결과보기** 버튼을 눌렀을 때 | 같은 기록과 같은 모델로 저장한 결과가 있으면 돌려준다. 첫 요청이면 기존 X-ray로 예측하고 결과를 저장한다. |
| `GET /api/v1/medical-records/{record_id}/analyses` | 진료기록 상세를 열거나 예측 실행 직후 이력을 갱신할 때 | 해당 진료기록의 예측 결과를 최신순으로 돌려준다. 결과가 없으면 빈 배열 `[]`을 반환한다. |

예를 들어 42번 기록의 예측 버튼을 처음 누르면 모델을 실행하고 결과 ID를 만든다. 같은 기록과 모델로 다시 누르면 앞에서 저장한 행을 가져오므로 결과 ID와 생성 시간이 같다. Swagger에서 두 응답을 비교하면 재사용 동작을 확인할 수 있다.

라우터는 요청과 응답을 연결하고, 서비스는 기존 결과를 꺼낼지 새로 예측할지 결정한다. 저장소 코드는 DB 조회와 저장을 맡는다. 예측 결과에는 폐렴 여부, 모델이 선택한 분류의 점수, 모델 이름 등이 들어간다. 모델이 `0.7709`를 반환하면 서비스에서 한 번만 100을 곱해 `77.09`를 만들고, 화면이 `%` 기호를 붙인다.

## 2. 내가 맡은 응답 스키마

팀 공통 API 명세서 초안을 정리한 뒤, 구현에서는 `app/schemas/ai_analysis_result.py`의 `empty_heatmap_to_none()`을 맡았다. 이 파일의 `AiAnalysisResponse`는 예측 실행과 이력 조회가 함께 쓰는 응답 형식이다. 내가 담당한 변경은 히트맵 값이 비어 있을 때의 표현이다. [팀 API 설계 문서 PR](https://github.com/cmj172033/Oz_codingSchool/pull/39) · [내 스키마 PR](https://github.com/cmj172033/Oz_codingSchool/pull/42)

히트맵(heatmap)은 모델이 참고한 영역을 원본 이미지 위에 색으로 표시하는 별도 이미지다. 이번 구현에서 히트맵이 없는 결과는 DB에 빈 문자열 `""`로 저장된다. Pydantic의 `@field_serializer`를 쓰면 API가 응답을 만들 때 그 필드만 변환할 수 있다.

~~~python
@field_serializer("heatmap_url")
def empty_heatmap_to_none(self, value: str | None) -> str | None:
    return None if value == "" else value
~~~

| 스키마에 들어오는 값 | JSON에 나가는 값 |
| --- | --- |
| 빈 문자열 `""` | `null` |
| Python의 `None` | `null` |
| 실제 이미지 주소 | 입력받은 주소 |

`""`는 글자가 0개인 **빈 문자열(empty string)**이다. Python에서 값이 비어 있음을 나타내는 `None`은 JSON으로 보낼 때 `null`이 된다. 화면의 **히트맵 없음**은 이 `null`을 읽어 표시한 문구다. 두 API가 같은 스키마를 쓰므로 결과를 막 저장했을 때와 나중에 이력에서 읽었을 때 같은 형식으로 보인다.

검증용 작업본에서 빈 문자열, `None`, 실제 URL의 세 경우를 확인했다. 서버 시작과 모델 로딩도 함께 확인했고, 내 변경은 PR #42로 `dev`에 병합됐다.

## 3. PyTorch 모델과 가중치 파일

`model_state_dict.pth`와 `model.pth`가 둘 다 `.pth`로 끝나서 처음에는 어느 것을 쓸지 헷갈렸다. 팀이 고른 `model_state_dict.pth`는 학습된 가중치를 담고 있다. 코드에서 학습할 때와 같은 `SimpleCNN` 구조를 만든 다음 파일의 숫자를 채우면 예측에 쓸 수 있다. CNN은 **Convolutional Neural Network**, 합성곱 신경망의 약자다.

`model.pth`는 모델 객체를 저장한 방식이다. PyTorch가 객체를 복원할 때에는 저장 당시 참조한 Python 클래스도 찾아야 한다. 우리 프로젝트에서는 `worker/model.py`에 구조를 정의하고 `worker/models/pneumonia_model.pth`에서 가중치를 읽는 방식을 사용했다. [PyTorch 공식 문서 · 모델 저장과 불러오기](https://docs.pytorch.org/tutorials/beginner/saving_loading_models.html#saving-loading-model-for-inference)

서버가 시작할 때 `load_model()`로 모델을 한 번 메모리에 올린다. 예측 요청이 들어오면 `predict_image()`에 사진 경로를 넘긴다. 이 함수는 사진을 흑백 1채널, 128 × 128 크기로 바꿔 모델에 넣고 `(폐렴 여부, 0~1 사이 점수)`를 돌려준다.

## 4. SQLAlchemy와 비동기 복습

SQLAlchemy에서 **Engine**은 DB 연결을 관리하고, **Session**은 조회와 변경을 한 작업 단위로 묶는다. FastAPI의 `Depends()`는 라우터에 필요한 세션을 건넨다. 이 방식을 DI라고 부르며, 풀네임은 **Dependency Injection**이다. Create·Read·Update·Delete를 묶어 부르는 CRUD는 DB에 데이터를 생성하고, 조회하고, 수정하고, 삭제하는 기본 작업이다. [이전 SQLAlchemy 실습](2026-12-02-fastapi-db-git.md)

오늘 대화에서는 목록은 동기 `Session`, 상세는 `AsyncSession`으로 같은 SQLite 파일을 조회하는 예를 봤다. `AsyncSession`으로 저장할 때는 아래 두 줄의 역할이 다르다.

~~~python
session.add(post)
await session.commit()
~~~

`add()`는 세션에 객체를 등록한다. `flush()`는 그 변경을 현재 트랜잭션 안에서 SQL로 실행한다. `commit()`은 변경을 확정한다. 쿼리를 만들 때 쓰는 `select()`도 바로 호출하고, DB에서 실행할 때는 `await session.execute(stmt)`를 쓴다. `await`를 붙이는 기준은 그 함수의 결과를 비동기로 기다릴 수 있느냐다. I/O는 **Input/Output**의 약자로, DB나 네트워크처럼 외부와 데이터를 주고받는 일을 포함한다. [SQLAlchemy 공식 문서 · 비동기 세션](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html)

보충으로 본 `BackgroundTasks`는 응답을 보낸 뒤 로그 같은 후처리를 실행할 때 쓴다. 이번 API 흐름에서 예측 결과를 응답에 담으려면 결과를 먼저 얻고 저장을 마쳐야 한다. [FastAPI 공식 문서 · Background Tasks](https://fastapi.tiangolo.com/tutorial/background-tasks/)

## 5. Git 작업 흐름과 실행 환경

팀에서 받은 최신 `dev`를 바탕으로 `feat/day7-pred-schema`를 만들었다. 작업한 파일을 먼저 확인하고, 그 파일만 스테이징한 뒤 커밋과 푸시를 한다. GitHub에서 PR(Pull Request)을 열 때 팀의 작업을 모으는 `dev`를 대상으로 골랐다.

~~~bash
git switch dev
git pull --ff-only origin dev
git switch -c feat/day7-pred-schema
~~~

팀 프로젝트의 파일을 수정한 뒤에는 아래 순서로 올리면 된다.

~~~bash
git diff -- app/schemas/ai_analysis_result.py
git add app/schemas/ai_analysis_result.py
git commit -m "fix: return null for empty heatmap URL"
git push -u origin feat/day7-pred-schema
~~~

처음에는 Python의 `return None if value == "" else value`를 터미널에 붙여 넣어 `zsh: = not found`가 나왔다. 그때는 프로젝트 파일이 편집되지 않아 `git diff`가 비어 있었고, 브랜치를 푸시한 뒤에도 GitHub 비교 화면에 변경 파일이 0개라고 나왔다. VS Code에서 프로젝트의 Python 파일에 변경을 적용한 뒤에는 `git diff`로 확인하고 커밋할 수 있었다.

가상환경 명령도 셸에 맞게 써야 한다. macOS의 zsh에서는 `source .venv/bin/activate`, Windows PowerShell에서는 `.\.venv\Scripts\Activate.ps1`을 쓴다. 팀 프로젝트에서 `uv sync --locked`는 `uv.lock`을 바탕으로 실행 환경을 맞춘다. `pyproject.toml`은 필요한 패키지를 선언하고, `uv.lock`은 해결된 버전을 기록한다. [Python 공식 문서 · venv](https://docs.python.org/3/library/venv.html) · [uv 공식 문서 · 동기화](https://docs.astral.sh/uv/concepts/projects/sync/)

## 6. 모델 평가에서 확인한 것

팀 서버와 같은 모델 및 판정 규칙으로 수업 자료 `01_Pneumonia_Data/test`를 채점한 결과를 확인했다. 팀 `worker/evaluate.py`를 실행한 재검증은 Codex의 도움을 받았다. 테스트에는 정상 234장과 폐렴 390장, 총 624장이 들어 있다.

| 지표 | 수업 데이터 결과 | 과제 기준 | 판정 |
| --- | --- | --- | --- |
| Recall(민감도) | **98.21%** · 폐렴 390장 중 383장을 폐렴으로 분류 | 90% 이상 | 충족 |
| Accuracy(정확도) | **75.80%** · 전체 624장 중 473장을 맞힘 | 80% 이상 | 미달 |

폐렴 라벨이 붙은 사진은 7장을 놓쳤다(FN, False Negative). 정상 사진 중에서는 144장을 폐렴으로 분류했다(FP, False Positive). 폐렴을 많이 찾아서 Recall은 높았고, 정상 사진에서 오류가 많아 전체 Accuracy는 더 낮았다.

팀원이 Kaggle 평가 세트로 측정한 값은 Recall **80.00%**, Accuracy **79.49%**였다. 그래서 숫자를 공유할 때는 어떤 파일을 평가했는지 함께 적어야 한다. 로컬의 `train`과 `test` 사이에서는 바이트가 완전히 같은 파일이 발견되지 않았다. 샘플 모델의 학습에 실제로 쓰인 원본 파일 목록은 확인이 필요한 부분이다. 한편 `X-Process-Time`으로 보는 3초 응답 기준은 API 성능을 확인하는 항목이다. [팀 테스트 결과](https://github.com/cmj172033/Oz_codingSchool/blob/dev/docs/7%EC%9D%BC%EC%B0%A8_%ED%8F%90%EB%A0%B4%EC%98%88%EC%B8%A1_API_%ED%85%8C%EC%8A%A4%ED%8A%B8%EA%B2%B0%EA%B3%BC.md)

## 7. LLM과 Transformer 입문

LLM은 **Large Language Model**, 대규모 언어 모델이다. GPT(Generative Pre-trained Transformer) 계열을 예로 들면, 입력 문장을 토큰으로 나누고 각 토큰을 숫자 벡터인 임베딩으로 바꾼다. 모델은 앞의 문맥을 바탕으로 다음 토큰 후보의 확률을 계산한다.

Attention은 지금 보고 있는 토큰이 다른 위치에서 어떤 정보를 가져올지 계산하는 방식이다. **Query(Q)**는 비교를 시작하는 벡터, **Key(K)**는 비교할 벡터, **Value(V)**는 실제로 섞을 정보다. Q와 K로 관련도 점수를 내고, 점수를 가중치로 바꾼 뒤 V를 그 비율대로 섞는다. **Self-Attention**에서는 Q·K·V가 같은 입력 시퀀스에서 만들어진다.

2017년 논문 *Attention Is All You Need*는 Attention을 중심으로 한 Transformer를 제안했다. 원 논문의 기계 번역 모델은 위치 정보, 여러 Attention 헤드, 각 위치를 변환하는 신경망도 함께 사용한다. [원 논문 · Vaswani 외, 2017](https://arxiv.org/abs/1706.03762)

다음 복습에서는 문서를 덮고 두 질문에 내 말로 답해 본다. **같은 진료기록에서 버튼을 두 번 누르면 서버는 각각 무엇을 하는가?** **Recall이 98.21%인 모델에서 Accuracy가 75.80%가 나온 이유는 무엇인가?**
