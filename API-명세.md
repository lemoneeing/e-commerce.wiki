# 📗 Money 조회
## Request
@Get<br/>
/money?user=userId
<br /><br />

# 📗 Money 충전
## Request
@Patch<br/>
/money/charge/<br /><br />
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
@Patch<br/>
/order/
Body
```
{
    "user": 1,
    "amount": 1000
}
```
<br /><br />