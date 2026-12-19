# 7장. MkDocs 문서 디자인과 게시

## 1. AI를 활용해 Markdown으로 변환하기

기존 TXT나 메모를 AI 채팅에 넣고 Markdown으로 정리하도록 요청할 수 있다.
다만 변환 결과를 그대로 게시하기보다 내용과 코드가 정확한지 확인해야
한다.

**프롬프트 예시**

> 아래 학습 노트를 Markdown 문서로 정리해 줘. 제목과 소제목을 구분하고,
> 순서가 있는 과정은 번호 목록으로 작성해 줘. 코드 예시는 코드 블록으로
> 표시하고, 원문에 없는 사실은 임의로 추가하지 마.

## 2. VS Code에서 문서 확인

1.  `docs/` 폴더 안에 새 `.md` 파일을 만든다.
2.  AI가 정리한 Markdown 내용을 붙여넣는다.
3.  `Ctrl + Shift + V`로 미리보기를 연다.
4.  제목 단계, 코드 블록, 표, 링크가 제대로 표시되는지 확인한다.

예시 파일명:

``` text
docs/
├─ index.md
├─ chapter1-html.md
└─ chapter2-markdown.md
```

## 3. 메뉴 구성하기

`mkdocs.yml`에 `nav`를 추가하면 사이트 메뉴를 직접 정리할 수 있다.

``` yaml
site_name: 나의 학습 노트

theme:
  name: readthedocs

nav:
  - 홈: index.md
  - 웹 기초: chapter1-html.md
  - Markdown: chapter2-markdown.md
```

메뉴에 적은 파일명과 실제 `docs/` 안의 파일명이 일치해야 한다.

## 4. 수정부터 배포까지

``` mermaid
flowchart TD
    A[노트 작성] --> B[Markdown 변환]
    B --> C[VS Code 미리보기]
    C --> D[내용·디자인 수정]
    D --> E[GitHub에 Commit/Push]
    E --> F[배포 결과 확인]
```

디자인을 바꾼 뒤에는 로컬 미리보기에서 먼저 확인하고, 문제가 없을 때
GitHub에 반영하는 것이 좋다.

## 5. 터미널 작업이 유용한 이유

-   여러 명령을 반복해서 실행하기 쉽다.
-   파일 변경과 배포 과정을 일관되게 수행할 수 있다.
-   오류 메시지를 확인해 문제 원인을 찾기 쉽다.
-   나중에 자동화 스크립트나 GitHub Actions와 연결하기 편하다.

**추천:** 처음에는 VS Code와 GitHub 웹 화면으로 익숙해진 다음,
`git add`, `git commit`, `git push` 순서로 터미널 작업을 연습하자.
