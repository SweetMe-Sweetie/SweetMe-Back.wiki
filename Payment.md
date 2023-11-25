## ✨ 결제 요청 POST /payment
**Request Parameters**
- Headers: Authorization 

| Field | Type |
|:---|:---|
|postId|Long|
<br>

**Response Parameters**
| Field | Type |
|:---|:---|
|postId|Long|
|pg|String|
|merchant_uid|String|
|name|String|
|amount|Long|
|buyer_name|String|
|buyer_email|String|
|promotion|Boolean|
|createdDate|LocalDateTime|

<br>

Request 예시
```json
{
    "postId" : 5
}
```
<br>

Response 예시
```json
{
    "postId": 5,
    "pg": "kakaopay.TC0ONETIME",
    "merchant_uid": "sweetme_1699428715853",
    "name": "스윗미 모집글 홍보비",
    "amount": 1000,
    "buyer_name": "조민서",
    "buyer_email": "rove.minseo@gmail.com",
    "promotion": true,
    "createdDate": "2023-11-08T16:31:55.9116324"
}
```
<br>