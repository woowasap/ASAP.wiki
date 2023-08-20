## Git convention 
Git commit,PR convention은 `AngularJS Git Commit Message Conventions` 을 따른다.

https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y/edit

commit message Title은 다음 구조와 같이 적는다.

``` rust
type: message
```
``` 
feat: ~~~을 를 만든다
```

Type에 들어갈 수 있는 내용
``` js
feat (feature)
fix (bug fix)
docs (documentation)
style (formatting, missing semi colons, …)
refactor (refactoring)
test (when adding missing tests)
chore (maintain)
```

## PR rule
review for merge : 최소 1명   
merge 방식 : 모든 브랜치 squash   
PR template : https://github.com/woowasap/ASAP/blob/main/.github/pull_request_template.md

------------------------------
# Git Convention

## Git Convention

기본적으로 `Git Commit Convention`은 [AngularJS Git Commit Message Conventions](https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y) 을 따른다.

## Commit Convention

### Format of the commit message

```text
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

### Type 

- feat : 새로운 기능 추가
- fix : 버그 수정
- docs : 문서 수정
- style : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
- refactor : 코드 리팩토링
- test : 테스트 코드, 리팩토링 테스트 코드 추가
- chore : 빌드 업무 수정, 유지

### Subject

어떤 기능을 구현했는지, 혹은 어떤 변경 사항이 생겼는지를 작성한다.

### Body

필요에 따라, 구체적으로 어떤 기능을 어떻게 구현했는지에 대한 내용을 작성한다.

## Git branch Rule

`git flow` 전략을 사용해서 각 branch를 관리한다.

### Branch Rule

- main : 제품으로 출시될 수 있는 브랜치
- develop : 다음 배포를 위해 개발하는 브랜치
- base : 이슈를 해결하는 기능을 구현해 합칠 브랜치, 각자의 ID와 담당할 이슈 번호를 명시한다.
  - `${username}/base-${issue number}`
  - ex) `grolarkim/base-#123`
- feature :  각 기능을 개발하는 브랜치, 각자의 ID와 담당한 이슈 번호, 개발할 기능을 명시한다.
  - `${username}/${type}-${issue number}-${feature details}`
  - ex) `protoseo/refactor-#111-cicd-template`

### Details Rule

- 브랜치를 만들기 전에, Issue를 각자 할당한다.
- develop 브랜치로 가기 위해서는 base 브랜치를 거쳐야 한다.

> **왜 Git flow 를 사용하게 되었을까?**
> 
> 서로 협업을 진행하면서, 서로의 독립적인 개발 환경을 보장하기 위해서 Git flow를 사용하였다.

## PR Rule

- review for merge : 최소 1명의 Approve를 받아야 한다.
- 깔끔하게 Git Commit 이력을 관라하기 위해서 Squash And Merge 사용한다.
- 자신의 PR은 자신이 Merge 한다.

### PR Title

기본적으로 `PR Title`  도, `Angular JS Git Commit Message` 규칙과 비슷하게 가져간다.

```text
<type>: <subject>
```

### Type

- feat : 새로운 기능 추가
- fix : 버그 수정
- docs : 문서 수정
- style : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
- refactor : 코드 리팩토링
- test : 테스트 코드, 리팩토링 테스트 코드 추가
- chore : 빌드 업무 수정, 유지

### Subject

어떤 기능을 구현했는지를 적는다.

### PR Message

구성되어 있는 PR Template을 참고하여 작성한다. 필수로 들어가야 하는 내용은 다음과 같다.

- 어떤 기능을 개발했는지에 대하여 적는다.
- 해당 기능을 개발하는데, 어떻게 해결했는지를 작성한다.
- 어떤 이슈를 해결하는 PR인지, 이슈 번호를 작성한다.

추가적으로 작성할 수 있는 내용은 다음과 같다.

- 리뷰를 받을 떄, 어떤 부분에 집중해서 리뷰해야 하는지에 대한 내용을 적는다.
- 어떤 자료를 참고하여 개발했는지, 참고 자료를 추가적으로 적을 수 있다.
