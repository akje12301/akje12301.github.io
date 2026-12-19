# 3장. Markdown과 MkDocs

## 1. Markdown이란?

Markdown은 일반 텍스트에 간단한 기호를 붙여 제목, 목록, 링크, 코드 등의
문서 구조를 표현하는 문법이다. 복잡한 HTML을 직접 작성하지 않아도 읽기
쉬운 문서를 만들 수 있다.

``` markdown
# 큰 제목
## 작은 제목

**굵은 글씨**와 *기울임 글씨*

- 첫 번째 항목
- 두 번째 항목

[구글 바로가기](https://www.google.com)
```

## 2. 자주 사용하는 문법

  목적     Markdown          결과
  -------- ----------------- ------------------
  제목     `## 제목`         제목
  굵게     `**중요**`        **중요**
  목록     `- 항목`          글머리 목록
  링크     `[이름](주소)`    클릭 가능한 링크
  코드     `` `print()` ``   `print()`
  구분선   `---`             가로 구분선

코드 블록은 언어 이름을 함께 적으면 읽기 쉽다.

```` markdown
```python
print("Hello, Markdown!")
```
````

## 3. MkDocs란?

MkDocs는 Markdown 파일을 바탕으로 문서형 웹사이트를 만들어 주는 도구다.

``` mermaid
flowchart LR
    A[Markdown 파일] --> B[MkDocs]
    C[mkdocs.yml 설정] --> B
    B --> D[HTML 웹사이트]
    D --> E[브라우저]
```

즉, 글은 Markdown으로 작성하고 사이트의 메뉴와 디자인 등은 설정 파일에서
관리한다.

## 4. Markdown과 MkDocs의 관계

-   Markdown: 각 페이지의 내용을 작성한다.
-   MkDocs: 여러 Markdown 파일을 하나의 웹사이트로 구성한다.
-   테마: 사이트의 색상, 메뉴, 글꼴 등의 외관을 결정한다.

**실습:** `index.md` 파일에 제목과 목록을 작성한 뒤 MkDocs 미리보기에서
어떻게 표시되는지 확인한다.
