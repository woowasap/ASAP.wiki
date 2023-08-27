# Auth

## 회원 가입

새로운 사용자를 등록합니다.

- **URL:** `/v1/signup`
- **메서드:** `POST`
- **Request body**

``` json
{
    "username": "string",
    "password": "string"
}
```

- **요청 파라미터:**
  - `username` (문자열, 필수): 사용자의 아이디
  - `password` (문자열, 필수): 사용자의 비밀번호

- **응답 예시:**
  - 성공 시 응답 코드: 201 Created

- **에러 상황:**
  - 중복된 사용자 아이디일 경우 응답 코드: 409 Conflict

## 로그인

사용자 로그인을 처리합니다.

- **URL:** `/v1/login`
- **메서드:** `POST`
- **Request Body:**

```json
{
    "username": "string",
    "password": "string"
}
```

- **요청 파라미터:**
  - `username` (문자열, 필수): 사용자의 아이디
  - `password` (문자열, 필수): 사용자의 비밀번호

- **응답 예시:**
  - 성공 시 응답 코드: 200 OK

```json
{
    "accessToken": "string"
}
```

- **에러 상황:**
  - 인증 예외 발생 시 응답 코드: 400 Bad Request

# 어드민 - Product

## 어드민 - 제품 정보 수정

특정 제품의 정보를 수정합니다.

- **URL:** `/v1/admin/products/{product-id}`
- **메서드:** `PUT`
- **요청 헤더:**
  - `Authorization:` JWT
- **Request Body:**

``` json
{
    "name": "멋진스마트폰",
    "price": "1000",
    "description" : "멋진 스마트폰 설명",
    "quantity" : 123
    "startTime": "2023-08-22T12:53:31.950954000",
    "endTime": "2023-09-01T12:53:31.950954000"
}
```

- **요청 파라미터:**
  - `product-id` (경로 변수, 필수): 수정할 제품의 식별자
  - `name` (문자열, 필수): 제품의 새로운 이름
  - `description` (문자열, 필수): 제품의 내용
  - `price` (문자열, 필수): 제품의 가격
  - `quantity` (정수, 필수): 제품의 수량
  - `startTime` (문자열, 필수): 제품의 판매 시작 시간
  - `endTime` (문자열, 필수): 제품의 판매 종료 시간

- **응답 예시:**
  - 성공 시 응답 코드: 200 OK

## 어드민 - 제품 등록

새로운 제품을 등록합니다.

- **URL:** `/v1/admin/products`
- **메서드:** `POST`
- **요청 헤더:**
  - `Authorization:` JWT
- **요청 예시:**

``` json
{
    "name": "멋진스마트폰",
    "price": "1000",
    "description" : "멋진 스마트폰 설명",
    "quantity" : 123
    "startTime": "2023-08-22T12:53:31.950954000",
    "endTime": "2023-09-01T12:53:31.950954000"
}
```

- **요청 파라미터:**
  - `product-id` (경로 변수, 필수): 수정할 제품의 식별자
  - `name` (문자열, 필수): 제품의 새로운 이름
  - `description` (문자열, 필수): 제품의 내용
  - `price` (문자열, 필수): 제품의 가격
  - `quantity` (정수, 필수): 제품의 수량
  - `startTime` (문자열, 필수): 제품의 판매 시작 시간
  - `endTime` (문자열, 필수): 제품의 판매 종료 시간

- **응답 예시:**
  - 성공 시 응답 코드: 201 Created
  - 응답 헤더: `Location: /v1/admin/products/{product-id}`

## 어드민 - 제품 목록 조회

제품 목록을 조회합니다.

- **URL:** `/v1/admin/products`
- **메서드:** `GET`
- **요청 헤더:**
  - `Authorization:` JWT
- **요청 파라미터:**
  - `page` (정수, 선택): 페이지 번호 (기본값: 1)
  - `size` (정수, 선택): 페이지당 제품 수 (기본값: 20)

- **응답 예시:**
  - 성공 시 응답 코드: 200 OK

``` json
{
     "products" : [
        {
            "productId": 482432227901911225,
            "name": "멋진스마트폰",
            "price": "1000",
            "description" : "멋진 스마트폰 설명",
            "quantity" : 123
            "startTime": [ 2023, 8, 22, 12, 53, 31, 950954000 ],
            "endTime": [ 2023, 9, 1, 12, 53, 31, 950954000 ]
        }
     ],
     "page" : 1,
     "totalPage" : 1
}
```

## 어드민 - 제품 상세 조회

특정 제품의 상세 정보를 조회합니다.

- **URL:** `/v1/admin/products/{product-id}`
- **메서드:** `GET`
- **요청 헤더:**
  - `Authorization:` JWT
- **요청 파라미터:**
  - `product-id` (경로 변수, 필수): 조회할 제품의 식별자

- **응답 예시:**
  - 성공 시 응답 코드: 200 OK

``` json
{
    "productId": 482432227901911225,
    "name": "멋진스마트폰",
    "price": "1000",
    "description" : "멋진 스마트폰 설명",
    "quantity" : 123
    "startTime": [ 2023, 8, 22, 12, 53, 31, 950954000 ],
    "endTime": [ 2023, 9, 1, 12, 53, 31, 950954000 ]
}
```

## 에러 처리

### 존재하지 않는 제품 예외 처리

- **예외 타입:** `NotExistsProductException`
- **응답 코드:** 400 Bad Request

# Product

## 제품 상세 조회

특정 제품의 상세 정보를 조회합니다.

- **URL:** `/v1/products/{product-id}`
- **메서드:** `GET`
- **요청 파라미터:**
  - `product-id` (경로 변수, 필수): 조회할 제품의 식별자

- **응답 예시:**
  - 성공 시 응답 코드: 200 OK

``` json
{
    "productId": 482432227901911225,
    "name": "멋진스마트폰",
    "price": "1000",
    "description" : "멋진 스마트폰 설명",
    "quantity" : 123
    "startTime": [ 2023, 8, 22, 12, 53, 31, 950954000 ],
    "endTime": [ 2023, 9, 1, 12, 53, 31, 950954000 ]
}
```

## 유효한 제품 목록 조회

유효한 상태의 제품 목록을 조회합니다.

- **URL:** `/v1/products`
- **메서드:** `GET`
- **요청 파라미터:**
  - `page` (정수, 선택): 페이지 번호 (기본값: 1)
  - `size` (정수, 선택): 페이지당 제품 수 (기본값: 20)

- **응답 예시:**
  - 성공 시 응답 코드: 200 OK

``` json
{
    "products": [
        {
            "productId": 482432227901911225,
            "name": "멋진스마트폰",
            "price": "1000",
            "startTime": [ 2023, 8, 22, 12, 53, 31, 950954000 ],
            "endTime": [ 2023, 9, 1, 12, 53, 31, 950954000 ]
        },
        {
            "productId": 482432227901911225,
            "name": "멋진스마트폰",
            "price": "1000",
            "startTime": [ 2023, 8, 22, 12, 53, 31, 950954000 ],
            "endTime": [ 2023, 9, 1, 12, 53, 31, 950954000 ]
        },
    ],
    "hasNext": true
}
```

## 에러 처리

### 존재하지 않는 제품 예외 처리

- **예외 타입:** `NotExistsProductException`
- **응답 코드:** 400 Bad Request

# Cart

## 장바구니 조회

사용자의 장바구니 정보를 조회합니다.

- **URL:** `/v1/carts`
- **메서드:** `GET`
- **요청 헤더:**
  - `Authorization:` JWT

- **응답 예시:**
  - 성공 시 응답 코드: 200 OK

```json
{
    "cartId": "482432227901911225",
    "cartProducts": [
      {
        "productId": 482432227901911225,
        "name": "멋진스마트폰",
        "price": "100000",
        "quantity": 1,
        "productRemainQuantity": 23,
      },
      {
        "productId": 482432227901911226,
        "name": "좋은스마트폰",
        "price": "10000",
        "quantity": 2,
        "productRemainQuantity": 11,
      },
    ],
}
```

## 장바구니에 제품 추가

장바구니에 새로운 제품을 추가합니다.

- **URL:** `/v1/carts`
- **메서드:** `POST`
- **요청 헤더:**
  - `Authorization:` JWT
- **요청 예시:**

```json
{
    "productId": "number",
    "quantity": "number"
}
```

- **요청 파라미터:**
  - `productId` (정수, 필수): 추가할 제품의 식별자
  - `quantity` (정수, 필수): 추가할 제품의 수량

- **응답 예시:**
  - 성공 시 응답 코드: 200 OK

## 장바구니 제품 수정

장바구니에 있는 제품의 정보를 수정합니다.

- **URL:** `/v1/carts`
- **메서드:** `PATCH`
- **요청 헤더:**
  - `Authorization:` JWT
- **요청 예시:**

```json
{
    "productId": "number",
    "quantity": "number"
}
```

- **요청 파라미터:**
  - `productId` (정수, 필수): 수정할 제품의 식별자
  - `quantity` (정수, 필수): 수정할 제품의 새로운 수량

- **응답 예시:**
  - 성공 시 응답 코드: 200 OK

## 장바구니 제품 삭제

장바구니에서 제품을 삭제합니다.

- **URL:** `/v1/carts?product-id={product-id}`
- **메서드:** `DELETE`
- **요청 헤더:**
  - `Authorization:` JWT
- **요청 파라미터:**
  - `product-id` (정수, 필수): 삭제할 제품의 식별자

- **응답 예시:**
  - 성공 시 응답 코드: 200 OK

## 에러 처리

장바구니 관련 예외 상황에 대한 처리를 수행합니다.

### 존재하지 않는 장바구니 제품 예외 처리

- **예외 타입:** `NotExistsCartProductException`
- **응답 코드:** 400 Bad Request

### 존재하지 않는 제품 예외 처리

- **예외 타입:** `NotExistsProductException`
- **응답 코드:** 400 Bad Request

# Order

## 제품 주문

특정 제품을 주문합니다.

- **URL:** `/v1/orders/products/{product-id}`
- **메서드:** `POST`
- **요청 파라미터:**
  - `product-id` (경로 변수, 필수): 주문할 제품의 식별자
- **요청 헤더:**
  - `Authorization:` JWT

- **Request Body**
```json
{
	"quantity": "number"
}
```
  
- **응답 예시:**
  - 성공 시 응답 코드: 200 OK

- **Response Body**
```json
{
	"orderId": "482432227901911225"
}
```

## 장바구니 주문

장바구니에 있는 제품들을 주문합니다.

- **URL:** `/v1/orders/carts/{cart-id}`
- **메서드:** `POST`
- **요청 파라미터:**
  - `cart-id` (경로 변수, 필수): 주문할 장바구니의 식별자
- **요청 헤더:**
  - `Authorization:` JWT

- **응답 예시:**
  - 성공 시 응답 코드: 200 OK
- **Response Body**
```json
{
	"orderId": "482432227901911225"
}
```

## 사용자 주문 목록 조회

특정 사용자의 주문 목록을 조회합니다.

- **URL:** `/v1/orders`
- **메서드:** `GET`
- **요청 파라미터:**
  - `page` (정수, 선택): 페이지 번호 (기본값: 1)
  - `size` (정수, 선택): 페이지당 주문 수 (기본값: 20)
- **요청 헤더:**
  - `Authorization:` JWT

- **응답 예시:**
  - 성공 시 응답 코드: 200 OK
  
- **ResponseBody**
```json
{
    "orders": [
        {
            "orderId": 483257690673637896,
            "products": [
                {
                    "productId": 482432227901911225,
                    "name": "멋진스마트폰",
                    "price": "1000",
                    "quantity": 1
                }
            ],
            "totalPrice": "1000",
            "createdAt": [ 2023, 8, 26, 12, 53, 31, 950954000 ]
        },
        {
            "orderId": 483257690673637896,
            "products": [
                {
                    "productId": 482432227901911225,
                    "name": "멋진스마트폰",
                    "price": "1000",
                    "quantity": 1
                }
            ],
            "totalPrice": "1000",
            "createdAt": [ 2023, 8, 26, 12, 53, 31, 950954000 ]
        },
    ],
    "page": 1,
    "totalPage": 1
}
```

## 주문 상세 조회

특정 주문의 상세 정보를 조회합니다.

- **URL:** `/v1/orders/{order-id}`
- **메서드:** `GET`
- **요청 파라미터:**
  - `order-id` (경로 변수, 필수): 조회할 주문의 식별자
- **요청 헤더:**
  - `Authorization:` JWT

- **응답 예시:**
  - 성공 시 응답 코드: 200 OK

- **Response Body**
```json
{
    "orderId": 483257690673637896,
    "products": [
        {
            "productId": 482432227901911225,
            "name": "멋진스마트폰",
            "price": "1000",
            "quantity": 1
        }
    ],
    "totalPrice": "1000",
    "createdAt": [ 2023, 8, 26, 12, 53, 31, 950954000 ]
}
```

## 에러 처리

주문 관련 예외 상황에 대한 처리를 수행합니다.

### 제품을 찾을 수 없는 예외 처리

- **예외 타입:** `DoesNotFindProductException`
- **응답 코드:** 400 Bad Request

### 주문이 이루어지지 않은 예외 처리

- **예외 타입:** `DoesNotOrderedException`
- **응답 코드:** 400 Bad Request

### 유효하지 않은 주문 제품 예외 처리

- **예외 타입:** `InvalidOrderProductException`
- **응답 코드:** 400 Bad Request

### 유효하지 않은 가격 예외 처리

- **예외 타입:** `InvalidPriceException`
- **응답 코드:** 400 Bad Request

### 유효하지 않은 제품 판매 시간 예외 처리

- **예외 타입:** `InvalidProductSaleTimeException`
- **응답 코드:** 400 Bad Request

### 유효하지 않은 수량 예외 처리

- **예외 타입:** `InvalidQuantityException`
- **응답 코드:** 400 Bad Request

### 주문을 찾을 수 없는 예외 처리

- **예외 타입:** `DoesNotFindOrderException`
- **응답 코드:** 400 Bad Request

### 장바구니를 찾을 수 없는 예외 처리

- **예외 타입:** `DoesNotFindCartException`
- **응답 코드:** 400 Bad Request

# Pay

## 결제 요청

주문에 대한 결제를 요청합니다.

- **URL:** `/v1/pays/{orderId}`
- **메서드:** `POST`
- **요청 파라미터:**
  - `orderId` (경로 변수, 필수): 결제할 주문의 식별자
- **RequestBody:**
```json
{
	"payType": "string",
	"isSuccess": "boolean"
}
```
- **요청 헤더:**
  - `Authorization:` JWT

- **응답 예시:**
  - 성공 시 응답 코드: 200 OK
- **Response Body:**
```json
{
        "payStatus": "SUCCESS"
}
```

## 에러 처리

### 결제 정보를 찾을 수 없는 예외 처리

- **예외 타입:** `DoesNotFindPaymentException`
- **응답 코드:** 400 Bad Request

### 주문을 찾을 수 없는 예외 처리

- **예외 타입:** `DoesNotFindOrderException`
- **응답 코드:** 400 Bad Request

### 중복 결제 예외 처리

- **예외 타입:** `DuplicatedPayException`
- **응답 코드:** 400 Bad Request

### 유효하지 않은 인자 예외 처리

- **예외 타입:** `MethodArgumentNotValidException`
- **응답 코드:** 400 Bad Request

### 결제 사용자 불일치 예외 처리

- **예외 타입:** `PayUserNotMatchException`
- **응답 코드:** 403 Forbidden