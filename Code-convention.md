# 코드 컨벤션

## Java Google Style Guide

코드 스타일의 경우 [Java Google Style Guide](https://github.com/google/styleguide/blob/gh-pages/intellij-java-google-style.xml)를 사용하되 일부를 수정하여 사용하였다.

## 수정 사항

### 1. Tab Size

- Tab size는 `4`로 사용한다. (구글 스타일 : `2`)

### 2. 어노테이션 순서

- Annotation의 순서는 짧은 것이 위로, 긴 것이 아래로 간다.
- 예시
    ``` Java
    @Service
    @RequiredArgsConstructor
    @Transactional(readOnly = true)
    public class OrderService implements OrderUseCase {
    ```

### 3. 불변 객체 `final` 

- 불변 객체의 경우 선언시 `final`을 붙인다.
- 예시 
    ``` Java
    @Override
    @Transactional
    public OrderIdResponse orderCartByCartIdAndUserId(final long cartId, final long userId) {
        final Cart cart = cartConnector.findByCartIdAndUserId(cartId, userId)
            .orElseThrow(() -> new DoesNotFindCartException(cartId, userId));
        final Order order = OrderMapper.toDomain(idGenerator, userId, cart, timeUtil.now());
        orderRepository.persist(order);
        return new OrderIdResponse(order.getId());
    }
    ```


### 4. Nested Test

- 테스트 코드를 작성하면서 `@Nested`를 활용한 계층 구조로 테스트를 작성한다.
- 예시 
    ``` Java
    @DisplayName("OrderService 클래스")
    @ExtendWith(SpringExtension.class)
    @ContextConfiguration(classes = OrderService.class)
    class OrderServiceTest {

        @Nested
        @DisplayName("orderCartByCartIdAndUserId 메소드는")
        class orderCartByCartIdAndUserIdMethod {

            @Test
            @DisplayName("cartId와 userId를 받아, 주문에 성공하면, cartId를 반환한다.")
            void returnCartIdWhenOrderSuccess() {
                // given, when, then ... 
      
            }
        }
    }
    ```

### 5. Test Coverage

- 테스트 커버리지의 목표는 100%로 한다.
- 단 DTO, Lombok 등 자동생성되거나 테스트가 필요없는 경우 테스트 커버리지에서 제외한다.

### 6. Code Smell with SonarLint

- SonarLint를 사용하여 코드 스멜이 발생할 수 있는 부분을 없앤다.
<img width="918" alt="스크린샷 2023-08-20 오후 3 00 42" src="https://github.com/woowasap/ASAP/assets/91328539/f8c6ef08-ea92-4b70-995b-8005e9409fd7">
