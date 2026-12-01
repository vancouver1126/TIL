# JavaScript 학습 정리 (2026-11-30) — 카운트다운 타이머와 할 일 목록

> **오늘의 목표** · 버튼을 누르면 시간이 줄어드는 타이머를 만들고, 브라우저를 새로고침해도 할 일이 남는 목록을 만든다.

## 목차

1. [HTML과 JavaScript 연결하기](#1-html과-javascript-연결하기)
2. [카운트다운 타이머](#2-카운트다운-타이머)
3. [할 일 목록](#3-할-일-목록)
4. [입력부터 새로고침까지 따라가기](#4-입력부터-새로고침까지-따라가기)
5. [트러블슈팅과 복습](#5-트러블슈팅과-복습)

## 1. HTML과 JavaScript 연결하기

실습 파일은 두 쌍이다. `timer.html`에는 분을 입력하는 칸과 시작·중지 버튼이 있고, `timer_261130.js`에는 버튼을 눌렀을 때 실행할 코드가 있다. 할 일 목록도 같은 방식으로 `todo.html`과 `todo.js`를 연결했다.

브라우저는 HTML을 읽고 각 입력창과 버튼을 자바스크립트에서 찾을 수 있는 객체로 만든다. 이 구조가 **DOM**이다. 예를 들어 아래 세 줄은 할 일 입력창, 추가 버튼, 목록이 들어갈 자리를 만든다. 실습 HTML에서 모양을 꾸미는 클래스만 생략한 예시다.

```html
<input type="text" id="todoInput" placeholder="새로운 할 일">
<button id="addBtn">추가</button>
<ul id="todoList"></ul>
<script src="./todo.js"></script>
```

HTML에 `id="addBtn"`이라고 썼다면 JavaScript에서는 `document.querySelector("#addBtn")`으로 그 버튼을 찾는다. `#`은 ID로 찾겠다는 표시다. 실습에서는 입력창과 버튼을 먼저 만들고 그 아래에서 스크립트를 불러왔다.

## 2. 카운트다운 타이머

실습 화면의 제목은 ‘스탑워치’다. 코드는 **입력한 분을 초로 바꾼 다음 1초씩 줄이는 방식**으로 동작한다. `2`를 입력하고 시작을 누르면 처음에 120초를 표시하고, 다음 호출 때 119초를 표시한다.

| 코드에 나온 이름 | 예시 값 | 왜 쓰나 |
|---|---|---|
| `timeInput.value` | `"2"` | 화면에 입력한 값은 문자열이다. `Number(...)`로 바꿔 계산한다. |
| `seconds` | `120` → `119` | 현재 남은 시간이다. 화면을 그릴 때 분과 초로 나눈다. |
| `timerId` | 시작 전에는 `null` | `setInterval`이 돌려준 번호를 보관한다. 중지할 때 같은 번호를 `clearInterval`에 넘긴다. |

### 남은 65초가 왜 01:05일까?

`Math.floor(65 / 60)`은 온전한 분인 `1`을 구하고, `65 % 60`은 남은 초인 `5`를 구한다. 계산은 여기서 끝난다. `01:05`처럼 보여주려면 한 자리 숫자 앞에 0을 붙이는 작업이 따로 필요하다.

```javascript
const seconds = 65;
const min = Math.floor(seconds / 60);
const sec = seconds % 60;

String(min).padStart(2, "0");  // "01"
String(sec).padStart(2, "0");  // "05"
```

실습 파일은 초에 `padEnd(2, "0")`를 써서 65초가 `01:50`으로 보인다. `padEnd`는 오른쪽, `padStart`는 왼쪽을 채운다. 이 경우에는 **남은 시간 계산은 맞고, 숫자를 보여주는 방향만 틀렸다.**

### 시작 버튼을 언제 비활성화할까?

원래 코드는 클릭하자마자 `startBtn.disabled = true`를 실행한다. 빈칸이나 `0`을 넣으면 경고 후 함수가 끝나므로, 시간을 다시 입력해도 시작 버튼이 비활성 상태로 남는다. 중지 버튼을 누르면 다시 풀린다. 아래는 **입력을 먼저 검사하도록 순서를 바꾼 복습용 코드**다. 원래 실습과 같은 버튼 ID를 쓴다.

새 폴더에서 따라 할 때는 아래 HTML을 `timer.html`에, 그다음 JavaScript를 같은 폴더의 `timer_261130.js`에 저장한다.

```html
<input type="number" id="timeInput" placeholder="분 단위 입력">
<button id="startBtn">시작</button>
<button id="stopBtn">중지</button>
<div id="display">시간을 설정하세요.</div>
<script src="./timer_261130.js"></script>
```

```javascript
const timeInput = document.querySelector("#timeInput");
const startBtn = document.querySelector("#startBtn");
const stopBtn = document.querySelector("#stopBtn");
const display = document.querySelector("#display");
let seconds = 0;
let timerId = null;

function showTime() {
    const min = String(Math.floor(seconds / 60)).padStart(2, "0");
    const sec = String(seconds % 60).padStart(2, "0");
    display.textContent = min + ":" + sec;
}

function stopTimer() {
    clearInterval(timerId);
    timerId = null;
    startBtn.disabled = false;
}

startBtn.addEventListener("click", () => {
    if (timerId !== null) return;

    const minutes = Number(timeInput.value);
    if (!Number.isInteger(minutes) || minutes < 1) {
        alert("1 이상의 정수로 분을 입력해 주세요.");
        return;
    }

    seconds = minutes * 60;
    startBtn.disabled = true;
    showTime();

    timerId = setInterval(() => {
        seconds -= 1;
        if (seconds === 0) {
            stopTimer();
            display.textContent = "타이머가 종료되었습니다!";
        } else {
            showTime();
        }
    }, 1000);
});

stopBtn.addEventListener("click", () => {
    stopTimer();
    seconds = 0;
    timeInput.value = "";
    display.textContent = "시간을 설정하세요.";
});
```

이 복습 버전은 분을 양의 정수로 받고, 중지하면 화면 안내도 처음 상태로 돌린다. 원래 실습 코드에서는 중지해도 마지막으로 표시한 시간이 화면에 남는다. [MDN · setInterval](https://developer.mozilla.org/ko/docs/Web/API/Window/setInterval)

## 3. 할 일 목록

할 일을 입력하고 **추가**를 클릭하거나 **Enter**를 누르면 목록에 한 줄이 생긴다. 이때 같은 할 일이 세 곳을 거친다.

| 어디에 있나 | 예시 | 역할 |
|---|---|---|
| 자바스크립트의 `todos` 배열 | `["강의 복습"]` | 현재 페이지에서 목록을 추가하고 읽는다. |
| HTML의 `<ul>` | `<li>강의 복습</li>` | 사람이 화면에서 읽을 수 있게 그린다. |
| 브라우저의 `localStorage` | 키 `todos`, 값 `'["강의 복습"]'` | 배열을 JSON 문자열로 저장한 뒤 다음에 페이지를 열 때 읽는다. |

아래는 `todo.js`의 동작을 그대로 두고 주석과 줄바꿈을 정리한 코드다. 1절의 HTML과 함께 쓸 수 있다.

```javascript
const todoInput = document.querySelector("#todoInput");
const addBtn = document.querySelector("#addBtn");
const todoList = document.querySelector("#todoList");

let todos = [];
const savedTodos = JSON.parse(localStorage.getItem("todos"));
if (savedTodos) {
    todos = savedTodos;
}

function renderTodos() {
    todoList.innerHTML = "";
    for (const todo of todos) {
        const li = document.createElement("li");
        li.className = "list-group-item";
        li.textContent = todo;
        todoList.appendChild(li);
    }
}

function addTodo() {
    const todo = todoInput.value.trim();
    if (todo === "") {
        alert("올바른 값을 입력해주세요.");
        return;
    }

    todoInput.value = "";
    todos.push(todo);
    renderTodos();
    localStorage.setItem("todos", JSON.stringify(todos));
}

renderTodos();
addBtn.addEventListener("click", addTodo);
todoInput.addEventListener("keydown", (event) => {
    if (event.key === "Enter") {
        addTodo();
    }
});
```

**왜 클릭할 때는 `addTodo`이고 Enter 쪽은 `addTodo()`일까?** 클릭 리스너를 등록하는 줄에서는 나중에 실행할 함수 자체를 전달한다. Enter 쪽에서는 이미 키 입력이 발생했고, 누른 키까지 확인했으므로 그 자리에서 `addTodo()`를 호출한다. [MDN · addEventListener](https://developer.mozilla.org/ko/docs/Web/API/EventTarget/addEventListener)

## 4. 입력부터 새로고침까지 따라가기

1. 입력창에 `  강의 복습  `을 쓰고 Enter를 누른다. `trim()`을 거치면 앞뒤 공백이 빠진 `"강의 복습"`이 된다. 공백만 입력했다면 경고를 띄우고 여기서 끝난다.
2. `todos.push(todo)`가 배열에 글을 추가한다. `renderTodos()`는 기존 화면 목록을 비우고 배열의 항목마다 `<li>`를 하나씩 만든다. **비우는 것은 화면의 목록**이므로 배열에 저장한 할 일은 그대로 남는다.
3. `JSON.stringify(todos)`가 배열을 문자열로 바꾸고, `localStorage.setItem(...)`이 그 문자열을 브라우저에 저장한다.
4. 같은 주소에서 새로고침하면 스크립트가 처음부터 실행된다. `getItem("todos")`로 저장값을 읽고 `JSON.parse(...)`로 배열을 복원한 뒤, 맨 아래의 `renderTodos()`가 목록을 다시 그린다. [MDN · localStorage](https://developer.mozilla.org/ko/docs/Web/API/Window/localStorage)

타이머의 `seconds`는 새로고침하면 초기화되고, 할 일은 다시 나타난다. 둘 다 브라우저에서 실행하지만 **새로 열었을 때 복원할 값을 저장한 쪽은 할 일 앱**이다. 같은 원리로 개인 학습 페이지의 복습 목록은 브라우저에 보관하고, 학습 시간 측정은 시작·중지 버튼으로 제어할 수 있다.

## 5. 트러블슈팅과 복습

| 직접 해 볼 일 | 확인할 점 |
|---|---|
| 타이머에 2분을 넣고 시작한다. | 복습 버전에서는 `02:00 → 01:59`가 되고, 65초가 남았을 때 `01:05`가 보인다. |
| 빈칸으로 시작을 누른 뒤 1분을 넣는다. | 복습 버전에서는 경고를 닫고 바로 다시 시작할 수 있다. |
| 할 일 두 개를 클릭과 Enter로 각각 추가한다. | 첫 번째 글이 중복으로 그려지지 않고 목록에 두 줄이 보인다. |
| 공백만 입력하고 추가한 뒤 페이지를 새로고침한다. | 빈 항목은 생기지 않고, 앞서 저장한 두 항목이 다시 나타난다. |
