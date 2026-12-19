# 5장. MkDocs 설치와 프로젝트 만들기

## 1. MkDocs 설치

Python이 설치되어 있는지 먼저 확인한다.

``` bash
python --version
```

이후 터미널에서 MkDocs를 설치한다.

``` bash
pip install mkdocs
```

설치가 끝나면 버전을 확인할 수 있다.

``` bash
mkdocs --version
```

## 2. 프로젝트 초기화

작업할 폴더로 이동한 다음 새 프로젝트를 만든다.

``` bash
mkdocs new my-site
cd my-site
```

기본 폴더 구조는 다음과 같다.

``` text
my-site/
├─ docs/
│  └─ index.md
└─ mkdocs.yml
```

-   `docs/`: Markdown 문서를 저장하는 폴더
-   `docs/index.md`: 사이트 첫 화면에 표시되는 문서
-   `mkdocs.yml`: 사이트 이름, 테마, 메뉴 등을 설정하는 파일

## 3. 설정 파일 수정

`mkdocs.yml` 예시:

``` yaml
site_name: 나의 학습 노트

theme:
  name: readthedocs
```

YAML은 들여쓰기가 중요하다. 같은 단계의 항목은 들여쓰기 수준을 맞춰야
한다.

## 4. 로컬 미리보기

프로젝트 폴더에서 다음 명령어를 실행한다.

``` bash
mkdocs serve
```

브라우저에서 `http://127.0.0.1:8000`에 접속하면 내 컴퓨터에서 사이트를
미리 볼 수 있다.

``` mermaid
flowchart TD
    A[Markdown 수정] --> B[mkdocs serve]
    B --> C[로컬 브라우저 확인]
    C --> D{수정할 부분이 있는가?}
    D -->|예| A
    D -->|아니요| E[배포 준비]
```

**참고:** `127.0.0.1`은 현재 내 컴퓨터를 가리키는 주소이므로, 이
미리보기 사이트가 자동으로 인터넷에 공개되는 것은 아니다.
