## ✨ 사용자 정보 가져오기 GET /members
**Request Parameters**
- Headers: Authorization
<br>

**Response Parameters**
| Field | Type |
|:---|:---|
|nickname|string|
|email|string|
|profileImage|string|
<br>

Request 예시
```json
```
<br>

Response 예시
```json
{
    "nickname": "조민서",
    "email": "rove.minseo@gmail.com",
    "profileImage": "http://k.kakaocdn.net/dn/bDl6KQ/btsAr6dlIuo/mWekVJjJR4Ky5WcfEulmT0/img_640x640.jpg"
}
```
<br>

## ✨ 사용자 닉네임 수정 PATCH /members
**Request Parameters**
- Headers: Authorization
<br>
| Field | Type |
|:---|:---|
|nickname|string|
<br>

**Response Parameters**
| Field | Type |
|:---|:---|
|nickname|string|
|email|string|
|profileImage|string|
<br>

Request 예시
```json
{
    "nickname" : "민서"
}
```
<br>

Response 예시
```json
{
    "nickname": "민서",
    "email": "whalstj2007@naver.com",
    "profileImage": "http://k.kakaocdn.net/dn/bDl6KQ/btsAr6dlIuo/mWekVJjJR4Ky5WcfEulmT0/img_640x640.jpg"
}
```
<br>