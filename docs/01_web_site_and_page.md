# 1장. 웹사이트와 웹페이지

## 1. 웹사이트는 어떻게 동작할까?

웹사이트는 인터넷을 통해 콘텐츠를 제공하는 공간이다. 사용자는 **웹
브라우저(Client)**로 주소에 접속하고, 웹 서버(Server)는 요청받은 파일을
전달한다.

``` mermaid
flowchart LR
    A[사용자] -->|URL 입력·요청| B[웹 브라우저<br/>Client]
    B -->|Request| C[웹 서버<br/>Server]
    C -->|HTML·CSS·JS 응답| B
    B -->|화면으로 표시| A
```

-   **Client**: 웹사이트에 접속하고 화면을 표시하는 쪽
-   **Server**: 웹사이트 파일을 보관하고 요청에 응답하는 쪽
-   **URL**: 웹 자원의 위치를 나타내는 주소

## 2. HTML: 페이지의 구조

브라우저는 HTML을 읽어 제목, 문단, 이미지, 버튼 등의 구조를 만든다. VS
Code에서 `index.html`을 만들고 다음 코드를 입력해 보자.

``` html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <title>내 첫 페이지</title>
</head>
<body>
  <h1>안녕하세요!</h1>
  <p>이것은 첫 번째 웹페이지입니다.</p>
</body>
</html>
```

파일을 저장한 뒤 브라우저로 열면 제목과 문단이 표시된다.

## 3. CSS: 디자인

HTML이 뼈대라면 CSS는 색상과 배치 같은 디자인을 담당한다.

``` html
<style>
  body {
    font-family: sans-serif;
    background: #f2f6ff;
    text-align: center;
  }

  h1 { color: #2457a7; }
  p  { font-size: 18px; }
</style>
```

## 4. JavaScript: 동작

JavaScript는 버튼 클릭, 계산, 화면 변경처럼 페이지에 기능을 추가한다.

``` html
<button onclick="sayHello()">눌러 보기</button>

<script>
  function sayHello() {
    alert("안녕하세요!");
  }
</script>
```

## 핵심 정리

  기술         역할            비유
  ------------ --------------- -------------
  HTML         콘텐츠와 구조   뼈대
  CSS          색상과 배치     옷과 디자인
  JavaScript   기능과 동작     움직임

**실습 아이디어:** HTML로 계산기 버튼과 입력창을 만들고, CSS로 꾸민
다음, JavaScript로 사칙연산 기능을 추가해 보자.
