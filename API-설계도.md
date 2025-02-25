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
  
  * HTTP : POST

  * PATH : /api/users/signUp
  
  * REQUEST : 
{
    "username" : "test19",
    "email" : "test19@email.com",
    "password" : "12345678",
    "role" : "CUSTOMER",
    "adminToken": "AcwNIiPfouAQU0TgGRw"
}

  * RESPOSNE : 201 Created
{
    "status": 201,
    "message": "요청이 성공적으로 처리되었습니다.",
    "data": {
        "userId": 1
    }
}

  * JWT : ❌ 

  * ROLE : NOT LOGIN USER


- 로그인
  
  * HTTP : POST

  * PATH : /api/users/signIn
  
  * REQUEST : 
{
    "username": "test19",
    "password": "12345678"
}

  * RESPOSNE : 200 OK
{
    "status": 200,
    "message": "요청이 성공적으로 처리되었습니다.",
    "data": {
        "token": "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0ZXN0MTkiLCJhdXRoIjoiQ1VTVE9NRVIiLCJleHAiOjE3NDAyODU3ODUsImlhdCI6MTc0MDI4MjE4NX0.--F-HXAU-LmvcGRVCXpXlgM4JB28"
    }
}

  * JWT : ❌ 

  * ROLE : NOT LOGIN USER

- User 단건 조회
  
  * HTTP : GET

  * PATH : /api/users/{id}
  
  * REQUEST : ❌ 
  * RESPOSNE : 200 OK
{
    "status": 200,
    "message": "요청이 성공적으로 처리되었습니다.",
    "data": {
        "userId": 1,
        "username": "test1",
        "email": "test1@email.com"
    }
}

  * JWT : ⭕ 

  * ROLE : CUSTOMER(본인), MASTER, MANAGER


- User 수정
  
  * HTTP : PATCH

  * PATH : /api/users/{id}
  
  * REQUEST : 
{
    "username": "test1",
    "email": "test1111@email.com",
    "newPassword": "test1234",
    "originPassword": "12345678"
}

  * RESPOSNE : 200 OK
{
    "status": 200,
    "message": "요청이 성공적으로 처리되었습니다.",
    "data": {
        "userId": 1,
        "username": "test1",
        "email": "test1111@email.com"
    }
}

  * JWT : ⭕ 

  * ROLE : CUSTOMER(본인), MASTER, MANAGER

- User 삭제
  
  * HTTP : DELETE

  * PATH : /api/users/{id}
  
  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
{
    "status": 200,
    "message": "요청이 성공적으로 처리되었습니다.",
    "data": {
        "userId": 1
    }
}

  * JWT : ⭕ 

  * ROLE : CUSTOMER(본인), MASTER

- User 리스트 조회
  
  * HTTP : GET

  * PATH : /api/users
  
  * REQUEST : ❌ 

  * PARAMETER : page(페이지 번호, default:1), size(페이지 크기, default: 10), orderby(정렬 조건, default: createAt), sort(정렬 방식, default: DESC)

  * RESPOSNE : 200 OK
{
    "status": 200,
    "message": "요청이 성공적으로 처리되었습니다.",
    "data": {
        "page": 1,
        "size": 10,
        "total": 2,
        "users": [
            {
                "userId": 19,
                "username": "test19",
                "email": "test19@email.com",
                "role": "CUSTOMER",
                "deleted": false
            }
       ]
    }
}
  * JWT : ⭕ 
  
  * ROLE : MANAGER, MASTER

</details> 

<details> 
<summary>Menu</summary>

- 메뉴 생성
  
  * HTTP : POST

  * PATH : /api/menus
  
  * REQUEST : {
”name” : “치킨”
”price”  : “15000”,
“discription”:“치킨입니다.”
”menu_image” : “url”
”store_id” : 1 
}
  * RESPOSNE : {
”name” : “치킨”
”price”  : “15000”,
“discription”:“치킨입니다.”
”menu_image” : “url”
”store_id” : 1 
}

  * JWT : ⭕ 
  * ROLE : OWNER, MASTER

- 메뉴 조회
  
  * HTTP : GET

  * PATH : /api/menu/{menuId}

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
{
"id": "uuid",
"name": "김치볶음밥",
"description": "고슬고슬한 밥과 잘 어우러진 매콤한 김치볶음밥",
"price": 10000,
"category": "Korean",
"status": "AVAILABLE",
"created_at": "2025-02-12T12:00:00Z"
}

  * JWT : ⭕ 

  * ROLE : ALL USERS

- 메뉴 수정
  
  * HTTP : PATCH

  * PATH : /api/menu/{menuId}

  * REQUEST : {
”name” : “피자”
”price”  : “17000”,
“discription”:“피자입니다.”
”menu_image” : “url”
}

  * RESPOSNE : 200 OK
{
"message": "메뉴가 수정되었습니다.”
}
  * JWT : ⭕ 

  * ROLE : OWNER, MASTER

- 메뉴 삭제
  
  * HTTP : DELETE

  * PATH : /api/menu/{menuId}

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
{
"message": "메뉴가 삭제되었습니다.”
}

  * JWT : ⭕

  * ROLE : OWNER, MASTER

- 메뉴 조회 리스트
  
  * HTTP : GET

  * PATH : /api/menus?storeId=uuid&page=1&size=10

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
{
"page": 1,
"size": 10,
"total": 50,
"menus": [
{
"id": "uuid",
"name": "제육볶음",
"description": "매콤하고 감칠맛 나는 제육볶음",
"price": 11000,
"category": "Korean",
"status": "AVAILABLE"
}
]
}

  * JWT : ⭕

  * ROLE : ALL USERS

- 메뉴 검색
  
  * HTTP : GET

  * PATH : /api/menus/search?storeId=&keyword=

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
{
"page": 1,
"size": 10,
"total": 50,
"menus": [
{
"id": "uuid",
"name": "제육볶음",
"description": "매콤하고 감칠맛 나는 제육볶음",
"price": 11000,
"category": "Korean",
"status": "AVAILABLE"
}
]
}

  * JWT : ⭕

  * ROLE : ALL USERS

</details> 

<details> 
<summary>Payments</summary>

- 결제 완료
  
  * HTTP : POST

  * PATH : /api/payments
  
  * REQUEST : {
”order_id” : “id”,
”price” : “15000”,
”card_number” : “0000-0000-0000-0000”
}
  * RESPOSNE :200 OK
{
”message” : “결제완료 되었습니다.”
}
  * JWT : ⭕ 
  
* ROLE : CUSTOMER
</details> 

<details> 
<summary>Store</summary>

- 가게 생성
  
  * HTTP : POST

  * PATH : /api/stores/
  
  * REQUEST : {
"ownerId": 1,
"name": "맛있는 김치찌개",
"category_ids": [2, 4],
"address": "서울시 강남구 테헤란로 123",
"tel": "02-1234-5678" ,
”start_time” :  “09:00:00”,
”end_time” : “22:00:00”
}
  * RESPOSNE : 200 OK
{
"storeId": 1001,
"name": "맛있는 김치찌개",
"address": "서울시 강남구 테헤란로 123",
"tel": "02-1234-5678",
"open_status": true,
"start_time": "09:00:00",
"end_time": "22:00:00",
"categories": ["한식", "국밥"]
}

  * JWT : ⭕ 
  
* ROLE : OWNER

- 가게 조회
  
  * HTTP : GET

  * PATH : /api/stores/{id}

  * REQUEST : ❌ 

  * RESPOSNE :200 OK
{
"storeId": 1001,
"name": "맛있는 김치찌개",
"address": "서울시 강남구 테헤란로 123",
"tel": "02-1234-5678",
"open_status": true,
"start_time": "09:00:00",
"end_time": "22:00:00",
"categories": ["한식", "국밥"]
}

  * JWT : ⭕ 

  * ROLE : ALL USERS

- 가게 수정
  
  * HTTP : PATCH

  * PATH : /api/stores/{id}

  * REQUEST : {
"name": "새로운 김치찌개 전문점",
"tel": "02-8888-9999",
"open_status": false,
"category_ids": [2, 4]
}

  * RESPOSNE : 200 OK
{
"storeId": 1001,
"message": "가게 정보가 성공적으로 수정되었습니다."
}
  * JWT : ⭕ 

  * ROLE : OWNER

- 가게 삭제
  
  * HTTP : DELETE

  * PATH : /api/stores/{id}

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
{
"storeId": 1001,
"message": "가게가 성공적으로 삭제되었습니다."
}

  * JWT : ⭕

  * ROLE : OWNER

- 메뉴 조회 리스트
  
  * HTTP : GET

  * PATH : /api/stores?category_id=1&keyword=김치찌개&open_status=true&sort=created_at&order=desc&page=1&size=30

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
{
"totalStores": 2,
"currentPage": 1,
"totalPages": 1,
"pageSize": 30,
"stores": [
{
"storeId": 1001,
"name": "맛있는 김치찌개",
"address": "서울시 강남구 테헤란로 123",
"tel": "02-1234-5678",
"open_status": true,
"categories": ["한식", "국밥"],
"created_at": "2024-02-12T12:34:56.000Z",
"updated_at": "2024-02-14T14:00:00.000Z"
},
{
"storeId": 1002,
"name": "엄마손 김치찌개",
"address": "서울시 서초구 강남대로 321",
"tel": "02-5678-1234",
"open_status": true,
"categories": ["한식"],
"created_at": "2024-02-10T11:20:00.000Z",
"updated_at": "2024-02-15T09:30:00.000Z"
}
]
}

  * JWT : ⭕

  * ROLE : ALL USERS
</details> 

<details> 
<summary>Order</summary>

- 주문 생성
  
  * HTTP : POST

  * PATH : /api/orders
  
  * REQUEST : {
"menu_id": 1,
"user_id": 1,
"order_type": "DELIVERY",
"payment_id": 1
}

  * RESPOSNE : 201 Created
{
"orderId": 1
”message” : “주문이 완료되었습니다.”
}

  * JWT : ⭕ 
  
* ROLE : ALL USERS

- 주문 조회
  
  * HTTP : GET

  * PATH : /api/orders/{id}

  * REQUEST : ❌ 

  * RESPOSNE :200 OK
{
"orderId": 1,
"user_id": 1,
"order_time": "2025-02-12T14:30:00",
"order_status": "PROCESSING",
"order_type": "DELIVERY",
"total_price": 25000,
"payment_id": 1,
"menus": [
{
"menu_id": 1,
"name": "메뉴 1",
"price": 10000,
"description": "메뉴 1 설명",
"public_status": true,
"image": "image_url_1",
"quantity": 2
},
{
"menu_id": 2,
"name": "메뉴 2",
"price": 15000,
"description": "메뉴 2 설명",
"public_status": true,
"image": "image_url_2",
"quantity": 1
}
],
"message": "주문이 성공적으로 조회되었습니다."
}

  * JWT : ⭕ 

  * ROLE : ALL USERS

- 주문 수정
  
  * HTTP : PATCH

  * PATH : /api/orders/{id}

  * REQUEST : {
"menu_id": 1,
"user_id": 1,
"order_type": "DELIVERY",
"total_price": 25000,
"payment_id": 1
}


  * RESPOSNE : 200 OK
{
"orderId": 1,
"message": "주문이 성공적으로 수정되었습니다."
}

  * JWT : ⭕ 

  * ROLE : MANAGER, MASTER

- 주문 삭제
  
  * HTTP : DELETE

  * PATH : /api/orders/{id}

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
{
"message": "주문 삭제가 완료되었습니다."
}

  * JWT : ⭕

  * ROLE : MANAGER, MASTER



- 주문 검색
  
  * HTTP : GET

  * PATH : /api/orders?user_id=1&order_status=PROCESSING&sort=order_time&order=desc&page=1&size=30

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
{
"totalOrders": 25,
"currentPage": 0,
"totalPages": 3,
"orders": [
{
"orderId": 1,
"storeName": "test",
"user_id": 1,
"order_time": "2025-02-12T14:30:00",
"order_status": "PROCESSING",
"order_type": "DELIVERY",
"total_price": 25000,
"payment_id": 1,
"products": [
{
"menu_id": 1,
"name": "메뉴 1",
"price": 10000,
"description": "메뉴 1 설명",
"public_status": true,
"image": "image_url_1",
"quantity": 2
}
]
},
{
"orderId": 2,
"storeName": "test",
"user_id": 2,
"order_time": "2025-02-12T15:00:00",
"order_status": "COMPLETED",
"order_type": "PICKUP",
"total_price": 20000,
"payment_id": 2,
"products": [
{
"menu_id": 2,
"name": "메뉴 2",
"price": 20000,
"description": "메뉴 2 설명",
"public_status": true,
"image": "image_url_2",
"quantity": 1
}
]
}
],
"message": "주문 검색이 성공적으로 완료되었습니다."
}

  * JWT : ⭕

  * ROLE : MANAGER, MASTER
</details> 

<details>
<summary>delivery_address</summary>

- 배송지 생성
  
  * HTTP : POST

  * PATH : /api/address
  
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
  * ROLE : CUSTOMOER

- 배송지 조회
  
  * HTTP : GET

  * PATH : /api/address/{id}

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
 {
 ”id” : “1”,
 ”address” : “대전 갈마동”,
 ”request” : “맛있게 해주세요 ^^”
 }

  * JWT : ⭕ 

  * ROLE : CUSTOMOER

- 배송지 전체 조회
  
  * HTTP : GET

  * PATH : /api/address

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
 {
 ”id” : “1”,
 ”address” : “대전 갈마동”,
 ”request” : “맛있게 해주세요 ^^”,
 ”id” : “2”,
 ”address” : “대전 갈마동”,
 ”request” : “맛있게 해주세요 ^^”
 }

  * JWT : ⭕ 

  * ROLE : CUSTOMOER

- 배송지 수정
  
  * HTTP : PATCH

  * PATH : /api/address/{id}

  * REQUEST : {
”address” : “대전 서구 갈마동”
}

  * RESPOSNE : 200 OK
{
"message": "배송지가 수정되었습니다.”
}

  * JWT : ⭕ 

  * ROLE : CUSTOMOER

- 배송지 삭제
  
  * HTTP : DELETE

  * PATH : /api/address/{id}

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
{
"message": "배송지가 삭제되었습니다.”
}

  * JWT : ⭕

  * ROLE : CUSTOMOER 
</details> 

<details> 
<summary>Review</summary>

- 리뷰 생성
  
  * HTTP : POST

  * PATH : /api/stores/{storeId}/reviews
  
  * REQUEST : {
"rating": 5,
"comment": "음식이 맛있어요!",
"orderId": "uuid"
}
  * RESPOSNE : 201 Created
{
"id": "uuid",
"rating": 5,
"comment": "음식이 맛있어요!",
"created_at": "2025-02-12T12:00:00Z"
}

  * JWT : ⭕ 
  * ROLE : CUSTOMER

- 리뷰 조회
  
  * HTTP : GET

  * PATH : /api/reviews/{reviewId}

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
{
"id": "uuid",
"store_id": "store_uuid",
"customer_id": "customer_uuid",
"rating": 5,
"comment": "음식이 맛있어요!",
"created_at": "2025-02-12T12:00:00Z",
"updated_at": null,
"deleted_at": null
}

  * JWT : ⭕ 

  * ROLE : ALL USERS

- 리뷰 수정
  
  * HTTP : PATCH

  * PATH : /api/reviews/{reviewId}

  * REQUEST : {
"rating": 4,
"comment": "음식이 조금 짰어요."
}

  * RESPOSNE : 200 OK
{
"id": "uuid",
"rating": 4,
"comment": "음식이 조금 짰어요.",
"updated_at": "2025-02-12T14:00:00Z"
}
  * JWT : ⭕ 

  * ROLE : CUSTOMOER

- 리뷰 삭제
  
  * HTTP : DELETE

  * PATH : api/reviews/{reviewId}

  * REQUEST : ❌ 

  * RESPOSNE : 204 No Content
{
"message": "리뷰가 삭제(숨김 처리)되었습니다.",
"deleted_at": "2025-02-12T15:00:00Z"
}

  * JWT : ⭕

  * ROLE : OWNER, CUSTOMER

- 리뷰 조회 리스트
  
  * HTTP : GET

  * PATH : /api/stores/{storeId}/reviews?page=1&size=10

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
{
"page": 1,
"size": 10,
"total": 50,
"reviews": [
{
"id": "uuid",
"rating": 5,
"comment": "음식이 맛있어요!",
"created_at": "2025-02-12T12:00:00Z"
},
{
"id": "uuid2",
"rating": 4,
"comment": "양이 많아요!",
"created_at": "2025-02-10T11:30:00Z"
}
]
}

  * JWT : ⭕

  * ROLE : ALL USERS
</details> 

<details> 
<summary>Category</summary>

- 카테고리 생성
  
  * HTTP : POST

  * PATH : /api/categories
  
  * REQUEST : {
"name": "한식"
}
  * RESPOSNE : 201 Created
{
"id": "uuid",
"name": "한식",
"created_at": "2025-02-12T12:00:00Z"
}

  * JWT : ⭕ 
  
  * ROLE : Master

- 카테고리 조회
  
  * HTTP : GET

  * PATH : /api/categories

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
{
"categories": [
{
"id": "uuid",
"name": "한식",
"deleted_at": null
},
{
"id": "uuid2",
"name": "중식",
"deleted_at": "2025-02-11T15:00:00Z"
}
]
}
  * JWT : ⭕ 

  * ROLE : MASTER

- 카테고리 수정
  
  * HTTP : PATCH

  * PATH : /api/categories/{categoryId}

  * REQUEST : {
"name": "중식"
}

  * RESPOSNE : 200 OK
{
"id": "uuid",
"name": "중식",
"updated_at": "2025-02-12T14:00:00Z"
}
  
  * JWT : ⭕ 

  * ROLE : MASTER

- 카테고리 삭제
  
  * HTTP : DELETE

  * PATH : /api/categories/{categoryId}

  * REQUEST : ❌ 

  * RESPOSNE : 204 No Content
{
"message": "카테고리가 삭제(숨김 처리)되었습니다.",
"deleted_at": "2025-02-12T15:00:00Z"
}

  * JWT : ⭕

  * ROLE : MASTER

- 카테고리 조회 리스트
  
  * HTTP : GET

  * PATH : /api/categories

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
{
"categories": [
{
"id": "uuid",
"name": "한식",
"deleted_at": null
},
{
"id": "uuid2",
"name": "중식",
"deleted_at": "2025-02-11T15:00:00Z"
}
]
}

  * JWT : ⭕

  * ROLE : MASTER
</details> 



<details> 
<summary>Gemini</summary>

- gemini 응답 생성
  
  * HTTP : POST

  * PATH : /api/gemini/ai-suggestion
  
  * REQUEST : {
"requestText": "우리 가게는 광화문에 있는 한식 전문점입니다. 된장찌개를 판매할건데, 메뉴명과 메뉴설명을 추천해주세요.",
"storeId": "UUID"
}
  * RESPOSNE : 201 Created
{
”id”: UUID,
”requestText”: “된장찌개 메뉴명과 메뉴설명을 추천해줘”,
”responseText”: “광화문된장찌개, 왕궁의향기를 담은 특제 된찌”,
”storeId”: UUID,
”createdAt”: “2025-02-11T15:00:00Z”,
”createdBy”: “ownerUser”
}

  * JWT : ⭕ 
  
  * ROLE : Owner, Master

- gemini 응답 개별 조회
  
  * HTTP : GET

  * PATH : /api/gemini/ai-suggestion/{geminiId}

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
{
"categories": [
{
"id": "uuid",
"requestText": "된장찌개 메뉴명과 메뉴설명을 추천해줘",
”responseText”: “광화문된장찌개, 왕궁의향기를 담은 특제 된찌”
"storeId": UUID,
”createdAt”: “2025-02-11T15:00:00Z” 
}]}
  * JWT : ⭕ 

  * ROLE : MASTER


- gemini 응답 삭제
  
  * HTTP : DELETE

  * PATH : /api/gemini/ai-suggestion/{geminiId}

  * REQUEST : ❌ 

  * RESPOSNE : 204 No Content
{
"message": "ai 추천 응답이 삭제(숨김 처리)되었습니다.",
"deleted_at": "2025-02-12T15:00:00Z"
}

  * JWT : ⭕

  * ROLE : MASTER

- gemini 응답 전체 목록 조회
  
  * HTTP : GET

  * PATH : /api/gemini/ai-suggestion

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
{
"categories": [
{
"id": "uuid",
"requestText": "된장찌개 메뉴명과 메뉴설명을 추천해줘",
”responseText”: “광화문된장찌개, 왕궁의향기를 담은 특제 된찌”
"storeId": UUID,
”createdAt”: “2025-02-11T15:00:00Z” 
},
{
"id": "uuid",
"requestText": "김치찌개 메뉴명과 메뉴설명을 추천해줘",
”responseText”: “광화문김치찌개, 왕궁의향기를 담은 특제 김찌”
"storeId": UUID,
”createdAt”: “2025-02-11T15:00:00Z” 
}
]
}
  * JWT : ⭕

  * ROLE : MASTER

- gemini 응답 검색
  
  * HTTP : GET

  * PATH : /api/gemini/ai-suggestion/search?storeId=&keyword=

  * REQUEST : ❌ 

  * RESPOSNE : 200 OK
{
"categories": [
{
"id": "uuid",
"requestText": "된장찌개 메뉴명과 메뉴설명을 추천해줘",
”responseText”: “광화문된장찌개, 왕궁의향기를 담은 특제 된찌”
"storeId": UUID,
”createdAt”: “2025-02-11T15:00:00Z” 
}]}

  * JWT : ⭕

  * ROLE : MASTER
</details> 

***
이 문서는 API 호출의 형태만 보여줄 뿐 별도의 기능은 존재하지 않습니다.
참고용으로 사용하시면 됩니다.
