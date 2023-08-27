# **Flyway**

Flyway는 오픈소스 DB 마이그레이션 도구로, DB 형상관리를 위한 도구입니다.

Git이 소스코드의 형상관리를 하듯, Flyway는 DB 형상관리를 할 때 쓰는 도구입니다.

## **사용 이유**

운영 환경에서는 `spring.jpa.hibernate.ddl-auto` 옵션을 create 또는 update로 할 수 없습니다. 그렇다면 DB 스키마에 변경이 생겼을 때, 직접 DB 서버에 접속해서 일일이 명령어를 쳐서 수정해야 합니다. 하지만, 이렇게 하면 휴먼 에러가 발생할 가능성이 커지고 오타를 낼 수도 있고, 실수로 명령어를 하나 빼먹을 수도 있습니다. 이때 Flyway와 같은 DB 형상관리 도구를 활용하면, 쉽고 안전하게 변경사항을 반영할 수 있습니다. 또, 스키마 버전 관리가 되기 때문에 어떤 변경사항이 있었는지 한눈에 볼 수 있다는 장점도 있습니다.

# **컨벤션**

Flyway를 사용할 때, 스크립트의 위치와 네이밍을 조심해야 한다. 이들에 대한 컨벤션을 꼭 따라야 합니다.

## **위치**

기본 위치는 `main/resources/db/migration` 입니다. 즉 resources 패키지에 `db/migration` 패키지를 만들고, 이 경로에 스크립트 파일을 추가하면 됩니다.

커스텀 설정은 application.yml에서 `spring.flyway.locations` 옵션의 값을 `classpath:db/migration/{다른_경로}`와 같이 변경하면 됩니다.

## **네이밍**

Flyway 스크립트의 네이밍은 다음과 같은 규칙을 가집니다. 

`{Prefix}{Version}__{Description}`

`V1__init.sql`

![image](https://user-images.githubusercontent.com/50176238/138549513-27e9a8a4-15e3-46ac-8c49-86cd35fae24a.png)

> 이미지 출처: Flyway Documentation - Naming
> 

### **Prefix**

V(Versioned), U(Undo), R(Repeatable)의 3가지 종류가 있습니다. V는 현재 버전을 새로운 버전으로 업데이트하는 경우, U는 현재 버전을 이전 버전으로 되돌리는 경우, R은 버전에 관계 없이 매번 실행하는 경우에 사용합니다.

### **Version**

V와 U는 버전을 명시해야 하고, R은 버전을 명시하지 않습니다. 새로 스크립트를 작성한다면, 스크립트의 버전을 이전보다 꼭 높게 적어야 합니다. 예를 들어, 이전에 `1.0`였다면 이후에는 `2.0`과 같이 더 높은 숫자를 써야 합니다. 이전보다 낮은 숫자를 쓰면, Flyway가 이를 무시하고 적용하지 않습니다.

버전은 단순히 `1`, `2`처럼 적을 수도 있고, `20211023`처럼 날짜로 명시할 수도 있습니다.

### **Separator**

무조건 `__(언더바 2개)`로 작성해야 합니다.

### **Description**

스크립트 내용에 맞게 자유롭게 적으면 된다. 단어 구분은 `_(언더바 1개)`로 합니다.

# **적용 방법**

## **설정 파일**

### **build.gradle**

`implementation 'org.flywaydb:flyway-core'`

### **application.yml**

``` yaml
spring:
  flyway:  
    enabled: true # flyway를 사용하게 하는 옵션
    baseline-on-migrate: true # 변경 이력 테이블이 자동으로 생성되는 옵션
    baseline-version: 0  # 몇 버전 부터 적용할 것인지의 옵션, 기본값은 1이며 여기 적힌 버전의 다음 버전의 파일부터 적용된다.
    locations: classpath:/db/migration  # 변경이력 테이블의 저장 위치
    url: ${MYSQL_URL} # datasource의 url, 적지 않으면 spring.datasource 에서 기본적으로 읽어온다  
    user: ${MYSQL_USERNAME}  # datasource의 username, 적지 않으면 spring.datasource 에서 기본적으로 읽어온다 
    password: ${MYSQL_PASSWORD}  # datasource의 password, 적지 않으면 spring.datasource 에서 기본적으로 읽어온다 
```

# **주의할 점**

DB 스키마에 변경사항이 생겼을 때(e.g. 엔티티에 필드가 추가/삭제되는 경우), 이를 Flyway에게 알려주는 스크립트를 잊지 말고 작성해야 합니다. 또한 `spring.jpa.hibernate.ddl-auto` 옵션을 `none`이나 `validate`를 사용해야 합니다.

# **References**

- [Flyway Documentation](https://flywaydb.org/documentation/)
- [테코블 Flyway](https://tecoble.techcourse.co.kr/post/2021-10-23-flyway/)
- [[10분 테코톡] 🐶 코기의 Flyway](https://www.youtube.com/watch?v=pxDlj5jA9z4&t=634s&ab_channel=%EC%9A%B0%EC%95%84%ED%95%9CTech)
- [Flyway 학습 테스트](https://github.com/da-nyee/flyway-learning-test)