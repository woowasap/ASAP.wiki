# Github Actions

## 사용한 이유

코드를 Github 에 저장하고 있기 때문에, 깃허브 레포지토리에서 발생하는 이벤트를 활용해서 쉽게 CI/CD를 구축할 수 있다.

- Github Actions Marketplace에 이미 등록된 액션들을 통해서, CI/CD를 구축할 수 있다.
- 우리의 경우 코드 품질 관리를 위해서 SonarCloud를 사용하고 있는데 제공되는 액션을 활용해 쉽게 파이프라인을 구성할 수 있었다.
- `Code Deploy` 를 사용하지 못하는 상황에서, Github Hosted Runner를 등록해서 CD를 구성할 수 있었다.

## Github Actions

빌드, 테스트 및 배포 파이프라인을 자동화할 수 있는 CI/CD 플랫폼이다. 

Github Actions는 단순한 DevOps를 넘어 Repository에서 다른 이벤트를 발생할 때 워크플로우를 실행할 수 있다. 

Github 는 워크플로우를 실행할 수 있는 Linux, Window 및 MacOS 가상 머신을 제공한다. 또는 자체 데이터 센터 또는 클라우드 인프라에서 Self Hosting Runner를 호스팅할 수 있다.

## 다른 대안

다른 대안으로는 Jenkins가 있었지만, Jenkins가 필요로 하는 사양이 크다는 것을 알게 되었고, 이 때문에 사용하지 않게 되었다.