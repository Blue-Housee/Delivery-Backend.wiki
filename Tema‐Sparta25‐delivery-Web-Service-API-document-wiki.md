# 📘 Blue House 딜리버리 웹 서비스 API 문서 wiki
***
## 소개
이 페이지는 딜리버리 웹 서비스 프로젝트의 **API 문서**를 기록한 페이지입니다.

🔗 Base Url : https://teamsparta.notion.site/API-1982dc3ef514802b8fd3cff0fc6fc2ea
***
### ENTITY
<details> 
<summary>Users</summary>

 - 회원가입

 - 로그인

 - 마이페이지 조회

 - 마이페이지 수정

 - 회원 탈퇴

 - 회원 리스트 조회

</details> 

<details> 
<summary>Menu</summary>

- 메뉴 생성

- 메뉴 조회

- 메뉴 수정

- 메뉴 삭제

- 메뉴 리스트 조회
</details> 

<details> 
<summary>Payments</summary>

- 결제 완료
</details> 

<details> 
<summary>Store</summary>

- 가게 생성

- 가게 조회

- 가게 수정

- 가게 삭제

- 가게 리스트 조회
</details> 

<details> 
<summary>Order</summary>

- 주문 생성

- 주문 조회

- 주문 수정

- 주문 삭제

- 주문 리스트 조회

- 주문 검색
</details> 

<details>
<summary>P_delivery_adrress<summary>

- 배송지 생성
  
  * HTTP : POST

  * PATH : /api/adress
  
  * REQUEST : {
”id” : “1”,
”address” : “대전 갈마동”,
”request” : “맛있게 해주세요 ^^”
 }

  * RESPOSNE : 200 OK
{
"message": "배송지가 생성되었습니다.”
}

  * JWT : ⭕ 


- 배송지 조회
  
  * HTTP : GET

  * PATH : /api/adrress/{id}

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
 {
 ”id” : “1”,
 ”address” : “대전 갈마동”,
 ”request” : “맛있게 해주세요 ^^”
 }

  * JWT : ⭕ 


- 배송지 수정
  
  * HTTP : PATCH

  * PATH : /api/adress/{id}

  * REQUEST : {
”address” : “대전 서구 갈마동”
}

  * RESPOSNE : 200 OK
{
"message": "배송지가 수정되었습니다.”
}

  * JWT : ⭕ 

- 배송지 삭제
  
  * HTTP : DELETE

  * PATH : /api/adress/{id}

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
{
"message": "배송지가 삭제되었습니다.”
}

  * JWT : ⭕ 
</details> 

<details> 
<summary>Review</summary>

- 리뷰 생성

- 리뷰 조회

- 리뷰 수정

- 리뷰 삭제

- 리뷰 검색
</details> 

<details> 
<summary>Category</summary>

- 카테고리 생성

- 카테고리 조회

- 카테고리 수정

- 카테고리 삭제
</details> 
