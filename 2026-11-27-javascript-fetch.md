# JavaScript 학습 정리 (2026-11-27) — Fetch API로 게시판 만들기

> **학습 목표** · 서버에서 게시물을 받아 목록을 그리고, 새 글의 제목과 본문을 JSON으로 보내 본다.

금요일 실습에서는 ‘다음 페이지’를 누르면 게시물 제목이 1~5번에서 6~10번으로 바뀌는 화면을 만들었다. 이 동작에는 두 가지 일이 섞여 있다. 서버에서 글을 **가져오는 일**과, 가져온 글 중에서 **지금 보여줄 다섯 개를 고르는 일**이다. 이 둘을 나눠 보면 버튼을 누를 때마다 서버에 다시 요청할 필요가 있는지도 판단할 수 있다.

## 목차

1. [요청과 응답의 기본](#1-요청과-응답의-기본)
2. [금요일 실습 코드와 실행 방법](#2-금요일-실습-코드와-실행-방법)
3. [게시물 다섯 개씩 보여주기](#3-게시물-다섯-개씩-보여주기)
4. [새 게시물을 JSON으로 보내기](#4-새-게시물을-json으로-보내기)
5. [실제 화면에서 자주 쓰는 조합](#5-실제-화면에서-자주-쓰는-조합)
6. [FastAPI에 연결해 보기](#6-fastapi에-연결해-보기)

## 1. 요청과 응답의 기본

`fetch()`는 자바스크립트에서 HTTP 요청을 보내는 함수다. 주소만 주면 기본값인 `GET`으로 요청한다. 다음 세 줄은 개발자 도구 콘솔에서 한 줄씩 실행해 볼 수 있다.

```javascript
const response = await fetch("https://jsonplaceholder.typicode.com/posts/1");
const post = await response.json();
console.log(post.title);
```

| 코드 | 이 시점에 얻은 것 |
|---|---|
| `fetch(주소)` | 요청 결과가 나중에 준비된다는 약속인 `Promise`. |
| `await fetch(주소)` | 상태 코드와 헤더가 담긴 `Response`. `response.status`로 응답 상태를 확인할 수 있다. |
| `await response.json()` | 응답 본문을 끝까지 읽고 JSON을 해석한 값. `/posts/1`에서는 글 하나를 담은 객체, `/posts`에서는 여러 글을 담은 배열이다. |
| `post.title` | 객체에서 꺼낸 제목 문자열. 콘솔에 출력하거나 화면에 표시할 수 있다. |

실습에서 쓴 `.then(response => response.json()).then(posts => ...)`도 같은 순서다. 첫 번째 함수가 본문을 읽은 결과를 반환하면, 두 번째 함수가 그 결과를 `posts`라는 이름으로 받는다. [MDN · Fetch 사용법](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)

## 2. 금요일 실습 코드와 실행 방법

| 첨부 파일 | 열어서 확인할 내용 |
|---|---|
| [fetch.html · 수업 원본](examples/2026-11-27-fetch/fetch.html) | HTML 안의 `<script>`가 목록을 조회한다. 이전·다음 버튼과 5개·10개·20개씩 보기 메뉴가 있다. |
| [fetch.js · 수업 원본](examples/2026-11-27-fetch/fetch.js) | 별도로 실행하는 POST 실습. 제목 `Python`과 본문 `Hello, Python`을 보내고 응답을 콘솔에 출력한다. |
| [board-review.html · 추가 복습 예제](examples/2026-11-27-fetch/board-review.html) | 목록을 한 번 받아 페이지를 바꾼다. 로딩 중, 빈 목록, 오류, 재시도를 화면에서 구분한다. |

저장소를 내려받고 루트 폴더에서 아래 명령을 실행한다. 첫 번째 줄은 첨부 파일 폴더로 이동하고, 두 번째 줄은 그 폴더의 HTML을 브라우저에서 열 수 있게 한다.

```bash
cd examples/2026-11-27-fetch
python3 -m http.server 5500 --bind 127.0.0.1
```

- 브라우저에서 [수업 원본 열기](http://127.0.0.1:5500/fetch.html) 또는 [복습 예제 열기](http://127.0.0.1:5500/board-review.html)를 누른다. 터미널은 실행해 둔다. 게시물은 외부 실습 API에서 받아오므로 인터넷 연결이 필요하다.
- POST 응답을 보려면 `fetch.js`의 코드를 개발자 도구 **Console**에서 실행한다. 원본 HTML에는 이 파일을 불러오는 줄이 없어서, HTML을 새로고침하는 것만으로는 POST가 실행되지 않는다.

## 3. 게시물 다섯 개씩 보여주기

수업 코드는 `GET /posts`로 글 100개를 받은 뒤 자바스크립트 배열의 `slice(start, end)`로 현재 페이지를 잘라 낸다. **시작 위치는 포함하고 끝 위치는 제외한다.** 한 페이지에 5개씩 보여줄 때 계산은 다음과 같다. [JSONPlaceholder · 실습 데이터](https://jsonplaceholder.typicode.com/) · [MDN · Array.slice](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

| 현재 페이지 | 시작 위치 `(page - 1) * pageSize` | 끝 위치 `page * pageSize` | 화면에 붙는 번호 |
|---|---:|---:|---|
| 1 | 0 | 5 | 1~5 |
| 2 | 5 | 10 | 6~10 |
| 3 | 10 | 15 | 11~15 |

예를 들어 **2페이지**에서는 `posts.slice(5, 10)`이 배열의 여섯 번째부터 열 번째 글까지 꺼낸다. 원본은 각 제목을 `li.textContent`에 넣고 `list.appendChild(li)`로 목록에 붙인다. 제목 앞의 6, 7, 8은 화면용 순번이다. 나중에 정렬이나 필터를 붙이면 이 순번은 게시물의 고유 번호 `post.id`와 달라질 수 있다.

### 원본을 다시 읽으며 찾은 세 가지

- **표시 개수를 바꾸면 왜 같은 요청이 두 번 보일까?** 원본에는 같은 선택 상자에 `change` 리스너가 두 개 있다. 둘 다 `page = 1`로 바꾸고 `loadPosts()`를 호출한다. 개발자 도구 **Network → Fetch/XHR**를 열고 표시 개수를 한 번 바꾸면 두 호출을 비교할 수 있다.
- **‘다음’만 눌러도 글 100개를 다시 받을 필요가 있을까?** 원본은 페이지를 옮길 때마다 `fetch()`를 다시 호출한다. 복습 예제는 처음 받아 둔 `posts` 배열에서 표시 구간만 바꾼다. 새 글이 자주 생기거나 전체 목록이 크다면 서버가 한 페이지씩 보내는 방식이 더 적합하다.
- **마지막 페이지에 글이 다섯 개 미만이면?** 원본은 `lastPage`를 계산해 두고 실제 버튼 조건에는 `100 / pageSize`를 사용한다. 지정된 세 옵션은 100을 나누어떨어지게 해서 동작한다. 복습 예제는 `Math.ceil(posts.length / size)`를 쓴다. 글 12개를 5개씩 보여주면 마지막 페이지는 3이고, 그 페이지에는 두 개만 남는다.

## 4. 새 게시물을 JSON으로 보내기

금요일에 작성한 POST 요청이다. `fetch(주소, 옵션)`에서 두 번째 인자로 **요청 방법, 본문의 형식, 실제로 보낼 내용**을 지정한다.

```javascript
fetch("https://jsonplaceholder.typicode.com/posts", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title: "Python", body: "Hello, Python" }),
})
    .then(response => response.json())
    .then(data => console.log(data));
```

여기에는 `body`가 두 번 나온다. **바깥쪽 `body`는 HTTP 요청에 실어 보낼 데이터 전체**이고, **안쪽 `body`는 게시물 본문을 담은 필드 이름**이다. `JSON.stringify()`는 자바스크립트 객체를 전송할 문자열로 만들고, `Content-Type`은 서버에 그 문자열이 JSON이라는 사실을 알려준다.

JSONPlaceholder는 생성 요청에 새 ID가 붙은 응답을 주는 연습용 서버다. 응답에서 제목과 ID를 확인한 뒤 목록을 다시 조회해도 그 글이 추가되지는 않는다. [JSONPlaceholder · Create 예제](https://jsonplaceholder.typicode.com/guide/)

## 5. 실제 화면에서 자주 쓰는 조합

### 목록 조회 + 로딩 표시 + 오류 처리

버튼을 누른 사람에게는 ‘기다리는 중인지’, ‘검색 결과가 0개인지’, ‘요청이 실패했는지’가 서로 다른 상황이다. 복습 예제는 요청 전에 로딩 문구를 쓰고, 성공하면 목록 또는 빈 결과를, 실패하면 오류와 **다시 불러오기** 버튼을 보여준다.

`fetch()`는 서버가 404나 500을 보내도 `Response`를 반환하므로, `catch`만 작성하면 HTTP 오류를 놓칠 수 있다. 이럴 때는 **`async/await` + `response.ok` + `try/catch`**를 함께 쓴다. 아래 코드를 콘솔에서 실행하고 주소 끝을 `/posts/999999`로 바꿔 보면 성공과 실패 경로를 비교할 수 있다. [MDN · 응답 상태 확인](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#checking_response_status)

```javascript
async function showPost(url) {
    try {
        const response = await fetch(url);
        if (!response.ok) throw new Error("HTTP " + response.status);
        const post = await response.json();
        console.log(post.title);
    } catch (error) {
        console.error("게시물을 불러오지 못했습니다.", error.message);
    }
}

showPost("https://jsonplaceholder.typicode.com/posts/1");
```

### 검색 조건 + URLSearchParams

작성자 한 명의 글만 보고 싶다면 요청 주소에 조건을 넣는다. `/posts/1`은 **ID가 1인 글 하나**, `/posts?userId=1`은 **작성자 ID가 1인 글 목록**이다. 검색어에 공백이나 `&`가 들어갈 때도 `URLSearchParams`가 값을 URL 형식에 맞게 처리한다. [MDN · URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams) · [JSONPlaceholder · Filter 예제](https://jsonplaceholder.typicode.com/guide/)

```javascript
const params = new URLSearchParams({ userId: "1" });
const url = "https://jsonplaceholder.typicode.com/posts?" + params;
const result = await fetch(url);
if (!result.ok) throw new Error("HTTP " + result.status);
console.table(await result.json());
```

**서버에서 페이지를 나눌 때도 같은 원리다.** API가 `page`와 `size`를 지원한다면 `?page=2&size=5`처럼 요청하고, 응답에 든 다섯 개만 그린다. 매개변수 이름과 마지막 페이지를 알아내는 방법은 API마다 다르다. 금요일에 쓴 `slice()` 방식은 모든 글을 브라우저가 가지고 있을 때 쓰는 방법이다.

### 입력 폼 + POST

| 만들 화면 | 보낼 데이터 | 보통 함께 쓰는 기능 |
|---|---|---|
| 제목과 본문을 입력하는 글쓰기 폼 | `JSON.stringify({ title, body })` | 폼의 `submit`에서 `event.preventDefault()`로 기본 페이지 이동을 막는다. 요청 중에는 저장 버튼을 잠그고, 성공 응답을 받은 뒤 목록을 갱신한다. |
| 파일을 올리는 분석 의뢰 폼 | `new FormData(form)` | 파일 입력에 `name`을 붙이고 `FormData`를 요청의 `body`로 보낸다. 이때 `Content-Type`은 브라우저가 파일 경계 정보까지 붙이도록 맡긴다. |

두 경우 모두 요청이 실패하면 입력을 유지하고 저장 버튼을 다시 활성화해야 같은 내용을 고쳐 보낼 수 있다. [MDN · FormData로 폼 보내기](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest_API/Using_FormData_Objects)

## 6. FastAPI에 연결해 보기

금요일에는 브라우저에서 게시물을 **요청**했고, 다음 실습에서는 요청에 **응답**하는 파이썬 함수를 만들었다. 두 코드를 연결하는 약속은 `GET /posts/2`처럼 HTTP 메서드와 경로다. [12월 1일 FastAPI 실습 코드](2026-12-01-fastapi.md)

1. FastAPI 프로젝트 폴더에서 `fastapi dev main.py`를 실행한다.
2. 브라우저에서 [내 FastAPI 문서](http://127.0.0.1:8000/docs)를 열고 **그 탭의** 개발자 도구 Console에 아래 코드를 입력한다. 주소가 `/posts/2`로 시작하므로 현재 탭과 같은 서버에 요청한다.

```javascript
const detail = await fetch("/posts/2");
console.log(detail.status);       // 200
console.log(await detail.json()); // id: 2, title: "Second Post", content: "This is the second post."
```

3. 주소를 `/posts/3`으로 바꾸면 이 FastAPI 실습에서는 422가 돌아온다. 서버 코드가 글 번호를 `1 이상 3 미만`으로 제한했기 때문이다. 두 앱을 연결할 때는 응답 필드도 확인한다. 공개 API는 본문을 `body`에, 직접 만든 FastAPI는 `content`에 담는다.

**5500번 포트의 HTML에서 8000번 포트의 FastAPI를 호출한다면?** 두 페이지는 포트가 달라 브라우저가 서로 다른 출처로 취급한다. 이때 HTML은 API의 전체 주소로 요청하고, FastAPI 쪽은 CORS 설정에서 프런트엔드 주소 `http://127.0.0.1:5500`를 허용해야 브라우저가 응답을 읽을 수 있다. [FastAPI 공식 문서 · CORS와 출처](https://fastapi.tiangolo.com/tutorial/cors/)
