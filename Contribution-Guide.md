# Branch 전략
![Alt text](https://miro.medium.com/v2/resize%3Afit%3A1400/format%3Awebp/1%2AdRtIbjRK64BCbXzT7f_rPw.png)
Project-pinned 프로젝트는 위와 같은 git branching 전략을 준용한다.

## 'main' branch

각 개발단계의 버전 전략은 다음과 같다: [Link](https://github.com/bnbong/Project-Pinned/wiki/Versioning)

예를 들어 version 0.1을 개발하고 있는 상황이라고 가정할 때,

모든 기능 관련 개발은 dev branch에서 작업이 된다. ***절대 remote main branch에 변경 사항을 바로 Commit해서는 안된다.***

모든 커밋은 해당 스프린트의 버전이 들어간 git tag를 활용하여 커밋 및 PUSH를 한다.

```
# Remote의 dev branch에 로컬 작업 내용을 푸시하는 상황

~~ 변경 사항을 stash에 올린 후,
$ git commit -m "작업내용"
$ git tag v0.1 <방금 올린 commit의 hash 코드. ex) 6e0ab54>
$ git push origin dev
```

버전이 부여된 스프린트 개발과정이 종료되면 remote의 dev branch에서 remote의 main branch로 PR을 보낸 후

검토 및 병합이 완료되면 해당 버전의 release를 github에 배포한다.

## 'dev' branch

모든 기능 관련 개발은 dev branch에서 작업이 된다.

이때, 스프린트에서 메인으로 개발하고 있는 기능이 아니라 추가 기능을 개발하고자 할 때에는 feat이라는 branch를 생성해서 작업한다.

dev branch에 업로드 되어 있는 각 커밋은 버전 태그가 반드시 붙어있어야 한다.

## 'feat/<추가기능제목>' branch

스프린트에서 메인으로 개발하는 기능이 아닌 추가 기능을 개발하고자 할 때 사용하는 branch이다.

추가하고자하는 feature에 대해 간략한 제목을 branch 이름에 포함시켜야 한다.

```
# dev 스프린트 '회원 로그인 기능'을 구현하는 상황. OAuth2.0을 사용하여 소셜 로그인 기능을 추가하고 싶을 때,

Remote Github repository에 feat/social_login branch 생성.
$ ~ 작업 내용 stash & commit
$ git push origin feat/social_login
```

추가 기능 개발이 끝나면 dev branch로 PR을 보낸다.

feat branch에 업로드 되어 있는 각 커밋은 버전 태그가 반드시 붙어있어야 한다.

## 'hotfix' branch

main branch에서 바로 파생이 되는 branch로, 정말 심각한 변경사항을 적용하거나 혹은 문서 관련 update를 업로드하는 branch이다.

문서 변경과 관련된 서술은 하단의 Documentation Contribution 에서 설명한다.

# Commit 전략

## 커밋 메시지 양식

커밋 메시지는 업로드하는 커밋이 어떤 변경사항을 가졌는지 간단하게 설명할 수 있어야 한다.

```
# dev 스프린트 '회원 로그인 기능'을 구현하는 상황,

~~ 변경 사항을 stash에 올린 후,
$ git commit -m "로그인 validation check 기능 구현."
```

또한 커밋이 특정 이슈와 관련이 있는 커밋이라면 이슈 번호도 함께 포함해야 한다.

이슈를 포함하고 있는 커밋은 다음과 같은 양식으로 작성한다: `작업내용 (#이슈번호)`

```
# commit message에 issue 번호 링크. 이때, 관련되어 있는 이슈 번호가 1번일 때,

~~ 변경 사항을 stash에 올린 후,
$ git commit -m "작업내용 (#1)"
```

JIRA의 특정 스프린트 이슈와 연관이 있는 커밋의 경우, JIRA 이슈의 티켓 번호를 커밋 메시지 앞에 부여해야 한다.
```
# JIRA의 스프린트 이슈 중, 관련이 있는 이슈 티켓 번호가 PP-4 일 때,

~~ 변경 사항을 stash에 올린 후,
$ git commit -m "[PP-4] 작업내용"


# JIRA의 스프린트 이슈 중, 관련이 있는 이슈 티켓 번호가 PP-4이고 Github repository에서 report된 이슈 1번과 연관이 있는 커밋일 때,

~~ 변경 사항을 stash에 올린 후,
$ git commit -m "[PP-4] 작업내용 (#1)"
```

## 버전 태그 생성

각 개발단계의 버전 전략은 다음과 같다: [Link](https://github.com/bnbong/Project-Pinned/wiki/Versioning)

버전 태그가 붙은 커밋은 상단의 각 버전에서 구현해야하는 기능 구현이 모두 끝나고 나서 그 단계의 마지막 커밋에 태그를 붙여 커밋한다.

버전이름이 들어간 tag를 생성할 때에 다음과 같은 명령어를 차례로 입력한다.

```
# 버전 0.2 태그를 만들고 remote에 push 할 때(이때, 제일 최근 커밋에 태그가 붙는다),

$ git tag v0.2
$ git push origin v0.2

# 버전 0.2 태그를 만들고 특정 커밋에 버전 0.2 태그를 붙여 커밋할 때(태그가 붙은 커밋을 푸쉬),

$ git tag v0.2 <특정 커밋 hash>
$ git push origin v0.2
```

Remote에 Push된 tag는 local환경에서도 사용할 수 있다.

# PR 전략

Github에서 PR을 보낼 때, 자동으로 .github 폴더의 PULL_REQUEST_TEMPLATE.md 양식이 적용된다.

양식에 맞춰서 작성한 후, Create Pull Request 버튼을 누르면 원하는 branch로 PR을 보낼 수 있다.

PR내용을 작성하고 나면 적절한 Assignees를 선택하고, Reviewers에 bnbong(이준혁)을 할당하거나 개인적으로 PR을 올렸다고 연락한다.

Github Actions의 CI action이 정상적으로 완료 되는지 확인한 후 PR을 올린다.

# Documentation Contribution
기능 개발과 관련되지 않는 단순한 Documentation관련 변경사항을 업데이트하고 싶을 때,

remote main branch에서 파생된 hotfix branch에 문서 변경사항을 업로드 한다.

모든 문서 변경작업이 끝나면 remote hotfix branch에서 remote main branch로 PR을 보내면 된다.

이때, 버전 체인지 로그 같은 버전과 직접적인 관련을 가진 문서를 제외한 나머지 문서에 대한 변경은 커밋 시 따로 버전 태그를 붙이지 않아도 된다.

다만 버전과 직접적인 연관이 있는 문서라면 버전 태그를 반드시 붙여야 한다.

# Coding Convention

백엔드 Django 프로젝트는 Pylint Linter와 Black Formatter를 사용하고 있다.

프로젝트 소스 폴더의 setup.cfg파일에 저장되어 있는 linter configuration과 test configuration을 바탕으로 작업 및 테스트 환경이 정의된다.

특정 소스코드를 작업하고 나면 터미널에 다음과 같이 입력하여 소스코드의 format을 통일시킨다.

```
# (Backend의 경우) 소스코드를 변경하고 나서,

$ black <변경한 소스코드 파일 이름.py>
```

프론트엔드의 코딩컨벤션은 추후 추가 예정.

# Issue 발행

테스팅 과정 혹은 따로 추가하고 싶은 기능이나 오류 등을 발견하여 이슈를 발행하고 싶을 때에는 Github repository의 Issues 탭에서 발행한다.

변경 혹은 보고하고 싶은 내용에 대해서 상세하게 기재한 후 이슈를 발행하면 된다.

이슈 발행 시 팀원에게 반드시 이를 알려야한다.

# 프로젝트 빌드

## 전체 프로젝트 빌드

### Requirements
 - .env 파일

.env 파일의 위치는 메인 README.md의 디렉토리 트리부분에 나와있다.


 - 명령어 입력

```
# 개발용 프로젝트 빌드

$ bash scripts/build_dev.sh
$ cd front & npm install & npm run build & npm run dev

# 커밋 전 도커 컨테이너 환경에서 테스트

$ bash scripts/build_test.sh

# 배포 서버에서 프로덕션 빌드

$ bash scripts/build_prod.sh

# API 서버 테스트

$ bash scripts/apitest.sh
```


## Backend Application 빌드 방법

### Requirements
 - .env 파일   
.env, serviceAccountKey.json 파일의 위치는 다음과 같이 존재해야 한다.

```
...
├── project_pinned (backend sources)
│   ├── project_pinned (sources)
│   │   └── source files ...
│   ├── Dockerfile (백엔드 앱 컨테이너 빌드 파일)
│   ├── manage.py
│   ├── setup.cfg (linter or test env configurations)
│   ├── requirements.txt (백엔드 프로젝트 의존성 파일)
│   ├── serviceAccountKey.json (개발자 각자 반드시 개인적으로 받아야 하는 파일)
│   └── .env (개발자 각자 반드시 개인적으로 받아야 하는 파일)
...
```

 - 명령어 입력   

```
# Django로 작성된 Backend Application을 빌드하려고 할 때,

~~ docker-compose.yml 파일이 있는 폴더로 이동,
$ docker compose -f docker-compose.yml up // backend, db, cache db를 모두 컨테이너화 시켜서 빌드하는 명령어.

~~ 다른 터미널을 열어서,
$ docker exec -it "project-pinned-backend-1" python manage.py migrate // 코드로 적혀있는 DB 스키마를 실제 Table로 만드는 명령어.
$ docker exec -it "project-pinned-backend-1" python manage.py landmarkloader media/RB_LANDMARK_INFO_20211231.csv // 빅데이터에 있는 랜드마크 정보를 DB에 반영하는 명령어.

또는 

$ bash scripts/build_dev.sh // DB 마이그레이션 및 mock user, post data도 DB에 한번에 반영
```

## Frontend Application 빌드 방법

### Requirements
 - .env 파일   
.env 파일의 위치는 다음과 같이 존재해야 한다.

```
...
│   ├── .dockerignore
│   ├── .env (개발자 각자 반드시 개인적으로 받아야 하는 파일)
│   ├── .eslintrc.json
...
```

 - 명령어 입력   

```
# NextJS로 작성된 Frontend Application을 빌드하려고 할 때,

$ cd front
$ npm install (프로젝트에 .next, node_modules 폴더가 없을 때)
$ npm run build (프로젝트에 .next, node_modules 폴더가 없을 때)
$ npm run dev
```

# Backend 참고 사항

## DB Schema 수정 사항 반영
```
# Django Application의 models.py를 변경하여 DB에 반영할 때,

$ black <Django app 디렉토리>/models.py
$ cd ~<manage.py가 있는 폴더>
$ python manage.py makemigrations <Schema가 변경된 Django application 이름>
$ docker exec -it "project-pinned-backend-1" python manage.py migrate // 이때, docker의 postgreSQL DB 컨테이너 "project-pinned-db-1"이 실행중인 상태이어야 한다.

## DB에 새로 정의한 schema가 잘 반영되었는지 확인

$ docker exec -it project-pinned-db-1 bin/bash //db 컨테이너로 접속 (with bash terminal)
$ psql -U pinned -d pinned_db //docker compose 파일에 정의한 postgreSQL user와 db로 바로 접속.
$ \dt // 모든 table 출력
$ SELECT * FROM <변경한 table 이름> // 변경한 table의 모든 row 출력.
$ 이하 직접 확인하고 싶은 컬럼, 테이블은 SQL 명령어를 통해 직접 확인.
```

## django test 라이브러리를 통한 test

```
# django 기본 제공 기능인 test를 사용,

$ docker exec -it project-pinned-backend-1 python manage.py test // 이때, docker의 postgreSQL DB 컨테이너 "project-pinned-db-1"이 실행중인 상태이어야 한다.

또는

$ bash scripts/apitest.sh // coverage report도 함께 보여준다.
```

## django landmark 로더 실행, Landmark DB 인스턴스 생성

```
# 다음 명령어를 입력하여 랜드마크 빅데이터의 모든 값을 Landmark 테이블에 반영시킨다.

$ docker exec -it "project-pinned-backend-1" python manage.py landmarkloader media/RB_LANDMARK_INFO_20211231.csv 

# 만약, 내부 동작 로직들이 꼬여 DB migration이 제대로 되지 않아 모든 서비스와 볼륨을 한 번에 삭제해야 한다면,

~~ docker-compose.yml이 있는 폴더로 이동,
$ docker compose down --volumes
$ docker compose up // 다시 도커 컨테이너들을 빌드한다.
```

## redis container 접속

```
# 다음 명령어를 입력하여 redis docker 컨테이너로 접속,

$ docker exec -it project-pinned-redis-1 sh
$ redis-cli

# redis cache server에서 저장된 모든 값을 보려고 할 때,

$ KEYS *

# redis cache server에서 특정 키 값을 보려고 할 때,

$ get <키 이름>
```

# Frontend 참고 사항

## 프로덕션 빌드용 프론트앤드 이미지 빌드

 - components/axiosBaseUrl.js의 baseURL 부분을 localhost가 아니라 실제 서버 DNS으로 변경한 후 빌드해야한다.
