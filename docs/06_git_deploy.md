# 6장. GitHub에 배포하기

## 1. 배포란?

배포(Deploy)는 작성한 웹사이트를 다른 사람도 인터넷에서 접속할 수 있도록
공개하는 과정이다. 이 과정에서는 GitHub 저장소와 GitHub Pages를 사용할
수 있다.

## 2. 전체 흐름

``` mermaid
flowchart TD
    A[Markdown 문서 수정] --> B[GitHub 저장소에 반영]
    B --> C[GitHub Actions 실행]
    C --> D[사이트 빌드]
    D --> E[GitHub Pages 배포]
    E --> F[공개 주소에서 확인]
```

## 3. GitHub Pages 배포 준비

MkDocs 프로젝트의 `mkdocs.yml`에 다음 설정을 추가할 수 있다.

``` yaml
site_name: 나의 학습 노트

theme:
  name: readthedocs
```

GitHub 저장소에 프로젝트를 올린 뒤 저장소의 **Settings → Pages**에서
배포 설정을 확인한다. GitHub Actions를 사용하는 경우 저장소의
**Actions** 탭에서 빌드와 배포 작업의 성공 여부를 확인한다.

## 4. 터미널에서 배포하기

GitHub 원격 저장소 연결과 인증이 완료된 프로젝트라면 다음과 같이 변경
사항을 올릴 수 있다.

``` bash
git add .
git commit -m "문서 업데이트"
git push
```

MkDocs의 GitHub Pages 배포 명령을 사용하는 방식도 있다.

``` bash
mkdocs gh-deploy
```

프로젝트에서 선택한 배포 방식에 맞는 명령을 사용해야 한다.

## 5. 배포 후 확인

-   Actions 작업이 성공했는가?
-   공개 사이트에서 최신 문서가 보이는가?
-   메뉴와 링크가 정상적으로 작동하는가?
-   이미지 경로가 올바른가?

## 6. GitHub 로그인 정보 문제

Windows에서 잘못 저장된 GitHub 인증 정보 때문에 push가 실패한다면
**제어판 → 자격 증명 관리자 → Windows 자격 증명**에서 GitHub 관련 항목을
확인할 수 있다. 자격 증명을 삭제하면 다음 인증 때 다시 로그인해야 할 수
있으므로 계정 정보를 확인한 뒤 진행한다.
