## ✨ 카카오 로그인 POST /kakao/login
**Request Parameters**
| Field | Type |
|:---|:---|
|code|string|
<br>

**Response Parameters**
| Field | Type |
|:---|:---|
|nickname|string|
|email|string|
|accessToken|string|
|refreshToken|string|
|isfirst|boolean|
<br>

Request 예시
```json
{
    "code" : "6GzscYYzvXvvsedslgw2JWyV0JOjYW7wgSla6lKFZrZKPXPsAAABjAbP2gjHP8VuE1ZNOQ"
}
```
<br>

Response 예시
```json
{
    "nickname": "조민서",
    "email": "rove.minseo@gmail.com",
    "accessToken": "eyJ0eXBlIjoiYWNjzIiwiYWxnIjoiSFMyNTYifQ.eyJtZW1iZXJfjMsImlhdCI6MTcwMDkyMTM2NiwiZXhwIjoxNzAyMTMwOTY2fQ.jiG21-gsj3R-u",
    "refreshToken": "eyJ0eXBlIjoicmVmcmCIsImFsZyI6IkhTMjU2In0.eyJtZW1iZXJfjMsImlhdCI6MTcwMDkyMTM2NiwiZXhwIjoxNzAyMTMwOTY2fQ.H-iKeYR0Zy98h",
    "isfirst": false
}
```
<br>

## ✨ 카카오 로그아웃 POST /kakao/logout
**Request Parameters**
- Headers: Authorization
<br>

**Request 예시**
```json
```
<br>

**Response 예시**
```json
redirect:/
```
<br>

## ✨ 회원탈퇴 DELETE /kakao/unlink
**Request Parameters**
- Headers: Authorization
<br>

**Request 예시**
```json
```
<br>

**Response 예시**
```json
redirect:/
```
<br>