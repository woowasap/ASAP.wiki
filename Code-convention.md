# 코드 컨벤션

## Java Google Style Guide

코드 스타일의 경우 [Java Google Style Guide](https://github.com/google/styleguide/blob/gh-pages/intellij-java-google-style.xml)를 사용하되 일부를 수정하여 사용하였다.

## 수정 사항

### 1. Tab Size

- Tab size는 `4`로 사용한다. (구글 스타일 : `2`)

### 2. 어노테이션 순서

- Annotation의 순서는 짧은 것이 위로, 긴 것이 아래로 간다.

``` Java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class OrderService implements OrderUseCase {
```

### 3. Nested Test



### 4. 불변 객체 `final` 붙일 것 



### 5. 코드 스멜 0



### 6. 테스트 커버리지 (sonar 기준으로)

