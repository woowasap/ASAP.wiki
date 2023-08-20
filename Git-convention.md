# Git Convention

기본적으로 `Git Commit Convention`은 [AngularJS Git Commit Message Conventions](https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y) 을 따른다.

## Commit Convention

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