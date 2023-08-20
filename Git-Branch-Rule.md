# Git Branch Rule

`git flow` 전략을 사용해서 각 branch를 관리한다.

## Branch Rule

- main : 제품으로 출시될 수 있는 브랜치
- develop : 다음 배포를 위해 개발하는 브랜치
- base : 이슈를 해결하는 기능을 구현해 합칠 브랜치, 각자의 ID와 담당할 이슈 번호를 명시한다.
  - `${username}/base-${issue number}`
  - ex) `grolarkim/base-#123`
- feature :  각 기능을 개발하는 브랜치, 각자의 ID와 담당한 이슈 번호, 개발할 기능을 명시한다.
  - `${username}/${type}-${issue number}-${feature details}`
  - ex) `protoseo/refactor-#111-cicd-template`

## Details Rule

- 브랜치를 만들기 전에, Issue를 각자 할당한다.
- develop 브랜치로 가기 위해서는 base 브랜치를 거쳐야 한다.

> **왜 Git flow 를 사용하게 되었을까?**
> 
> 서로 협업을 진행하면서, 서로의 독립적인 개발 환경을 보장하기 위해서 Git flow를 사용하였다.
