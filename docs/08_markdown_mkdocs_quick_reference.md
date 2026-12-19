# 8장. Markdown·MkDocs 빠른 참고

> 원본 `08_Markdown_Mkdocs_reperance.txt`는 비어 있어, 앞 장의 내용을
> 한눈에 확인할 수 있는 참고표로 구성했다.

## 1. Markdown 문법 모음

  기능          작성 예시
  ------------- ----------------------------------
  제목          `# 제목`, `## 소제목`
  굵게          `**중요한 내용**`
  기울임        `*강조*`
  목록          `- 항목`
  번호 목록     `1. 첫째`
  링크          `[검색](https://www.google.com)`
  이미지        `![설명](images/pic.png)`
  인라인 코드   `` `print()` ``
  구분선        `---`

## 2. 자주 사용하는 명령어

  명령어                     기능
  -------------------------- --------------------
  `pip install mkdocs`       MkDocs 설치
  `mkdocs new my-site`       프로젝트 생성
  `mkdocs serve`             로컬 미리보기
  `mkdocs build`             웹사이트 파일 빌드
  `mkdocs gh-deploy`         GitHub Pages 배포
  `git status`               변경 상태 확인
  `git add .`                변경 사항 스테이징
  `git commit -m "메시지"`   변경 기록
  `git push`                 GitHub에 업로드

## 3. 기본 프로젝트 구조

``` text
my-site/
├─ docs/
│  ├─ index.md
│  ├─ chapter1.md
│  └─ images/
│     └─ example.png
└─ mkdocs.yml
```

## 4. 자주 생기는 문제

  문제                        확인할 부분
  --------------------------- ------------------------------------
  `mkdocs` 명령을 찾지 못함   설치 여부와 Python 환경 확인
  페이지가 메뉴에 안 보임     `mkdocs.yml`의 `nav`와 파일명 확인
  이미지가 표시되지 않음      `docs/` 기준 상대 경로 확인
  YAML 오류 발생              콜론과 들여쓰기 확인
  배포 후 변경이 안 보임      Actions 결과와 배포 완료 여부 확인

## 5. 전체 제작 순서

``` mermaid
flowchart TD
    A[주제와 자료 준비] --> B[Markdown 작성]
    B --> C[MkDocs 프로젝트 구성]
    C --> D[로컬 미리보기·수정]
    D --> E[GitHub 저장소에 반영]
    E --> F[Pages 배포]
    F --> G[공개 사이트 점검]
```

## 마지막 점검 목록

-   [ ] 모든 문서가 `docs/` 폴더 안에 있는가?
-   [ ] `mkdocs.yml`의 메뉴 경로가 정확한가?
-   [ ] 코드 블록과 표가 정상적으로 표시되는가?
-   [ ] 링크와 이미지가 열리는가?
-   [ ] GitHub Actions와 공개 사이트가 정상인가?
