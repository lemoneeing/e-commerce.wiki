# 📗 잔액 조회
## Request
@Get<br/>
/wallet/balance<br /><br />

# 📗 Money 충전
## Request
@Patch<br/>
/wallet/charge/<br /><br />
Body
```
{
    "user": 1,
    "amount": 1000
}
```

# 📗 상품 조회(기본 상세 조회)
## Request
@Get<br/>
/products

@Get<br/>
/product/{productId}
<br /><br />

# 📗 상품 주문
## Request
@Post<br/>
/order/<br/><br/>
Body
```
{
    "user": 1,
    "orderItems": [
        {
            "itemId": 1,
            "price": 1000,
            "count": 1,
        },
        {
            "itemId": 2,
            "price": 2000,
            "count": 2,
        },
        ...
    ]
}
```
## Response
Body
```
{
    "user": 1,
    "orderId": 1,
    "orderItemIds": [ 1, 2, 3, ... ]
}
```
<br /><br />

# 📗 주문 결제
## Request
@Post<br/>
/pay/{orderId}<br/><br/>
Body
```
{
    "user": 1
}
```
