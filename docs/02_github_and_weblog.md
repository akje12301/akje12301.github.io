# 2장. GitHub 시작하기와 웹로그

> 원본 `02_starting_github_n_weblog.txt`는 비어 있어, 파일명에 나타난
> 주제를 기준으로 기초 내용을 보충했다.

## 1. GitHub란?

GitHub는 코드를 온라인에 저장하고 다른 사람과 공유할 수 있는 서비스다.
Git을 이용해 파일의 변경 이력을 관리하고, 저장소(Repository)에 프로젝트
파일을 보관한다.

-   **Repository(저장소)**: 프로젝트 파일과 변경 기록을 보관하는 공간
-   **Commit(커밋)**: 특정 시점의 변경 내용을 기록하는 작업
-   **Push(푸시)**: 내 컴퓨터의 커밋을 GitHub에 올리는 작업
-   **Pages**: 저장소의 웹 문서를 웹사이트로 공개하는 기능

## 2. 기본 작업 흐름

``` mermaid
flowchart TD
    A[프로젝트 파일 작성] --> B[Git 저장소 준비]
    B --> C[변경 내용 Commit]
    C --> D[GitHub로 Push]
    D --> E[온라인에서 파일 확인]
```

GitHub 웹사이트에서 저장소를 만든 뒤 `Add file` 또는 `Upload files`로
파일을 올릴 수 있다.

## 3. 웹로그(Weblog) 구성 예시

웹로그는 글을 날짜나 주제별로 게시하는 웹사이트 형태다. 간단한 학습 기록
사이트라면 다음처럼 구성할 수 있다.

``` text
my-blog/
├─ index.html
├─ posts/
│  ├─ first-post.md
│  └─ second-post.md
└─ images/
   └─ study.png
```

MkDocs를 사용하면 HTML을 직접 작성하지 않고 Markdown 문서 중심으로
비슷한 사이트를 만들 수 있다.

## 4. 저장소를 만들 때 확인할 점

1.  저장소 이름을 정한다. 예: `my-study-blog`
2.  공개 여부(Public/Private)를 선택한다.
3.  README 파일을 추가하면 프로젝트 소개를 작성하기 편하다.
4.  웹사이트로 공개할 목적이라면 GitHub Pages 설정도 확인한다.

**주의:** 비밀번호, API 키, 개인 인증 정보가 들어 있는 파일은 저장소에
올리지 않는다.
