![image](https://github.com/lemoneeing/e-commerce/assets/138500282/d4439caf-2b40-4c01-9a06-b68a873ed6bb)


## Wallet
사용자의 Money 를 관리하는 Table</br>

![image](https://github.com/lemoneeing/e-commerce/assets/138500282/5b17053f-04bf-4cc5-8832-1d764a4e81ee)


## Item
쇼핑몰에서 판매하는 상품 Table</br>

![image](https://github.com/lemoneeing/e-commerce/assets/138500282/d37a7ac1-0e17-4d49-98db-a6cd7c9aefec)


## Order
주문서 Table. 사용자가 주문하기 버튼을 클릭하면 주문서가 생성된다. </br>

![image](https://github.com/lemoneeing/e-commerce/assets/138500282/3d0b2f2e-0ac0-4232-b94c-c9ca5dcea7d4)

## OrderItem
하나의 주문서에 포함된 상품 Table.

Order 와 논리적으로 1:N 의 관계를 갖는다.

Item 과 논리적으로 1:1 의 관계를 갖는다.

![image](https://github.com/lemoneeing/e-commerce/assets/138500282/2763c02e-c622-4c93-a284-7f2fd6851612)

## Payment
결제서 Table. 사용자 Money 로 결제가 완료될 때 결제서가 생성된다.

Order 와 논리적으로 1:1 의 관계를 갖는다.

![image](https://github.com/lemoneeing/e-commerce/assets/138500282/ebbac1b2-c168-4643-8340-ab371ac1e104)