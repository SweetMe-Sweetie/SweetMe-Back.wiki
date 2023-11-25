## ✨ 모집글 작성 POST /posts
**Request Parameters**
- Headers: Authorization 

| Field | Type | Description |
|:---|:---|:---|
|title|String|
|content|String|
|deadLine|LocalDateTime|
|startDate|LocalDateTime|
|endDate|LocalDateTime|
|people|Integer|
|category|String|enum: `FRONTEND`, `BACKEND`, `ALGORITHM`, `GAME`, `AI`, `DEV_ETC`, `ENGLISH`, `CHINESE`, `JAPANESE`, `FRENCH`, `GERMAN`, `SPANISH`, `LAN_ETC`, `ISSUE`, `BOOK`, `EXERCISE`, `GET_UP`, `DAILY_ETC`|
|meeting|String|enum: `OFFLINE`, `ONLINE`|
|contact|String|enum: `KAKAO_OPENCHAT`, `GOOGLE_FORM`, `NAVER_FORM`, `EMAIL`|
<br>

**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|postId|Long|
|memberName|String|
|profileImage|String|
|title|String|
|content|String|
|createdDate|LocalDateTime|
|deadLine|LocalDateTime|
|startDate|LocalDateTime|
|endDate|LocalDateTime|
|people|Integer|
|view|Integer|
|recruitment|Boolean|
|category|String|enum: `FRONTEND`, `BACKEND`, `ALGORITHM`, `GAME`, `AI`, `DEV_ETC`, `ENGLISH`, `CHINESE`, `JAPANESE`, `FRENCH`, `GERMAN`, `SPANISH`, `LAN_ETC`, `ISSUE`, `BOOK`, `EXERCISE`, `GET_UP`, `DAILY_ETC`|
|meeting|String|enum: `OFFLINE`, `ONLINE`|
|contact|String|enum: `KAKAO_OPENCHAT`, `GOOGLE_FORM`, `NAVER_FORM`, `EMAIL`|
|promotion|Boolean|
<br>

Request 예시
```json
{
    "title" : "HSK 5급 스터디 모집합니다!",
    "content" : "매일 단어 암기 인증하고, 일주일에 한 번씩 만나서 같이 실전 모고 풀고 오답 고치는 방식으로 진행하려 합니다.",
    "deadLine" : "2023-12-01 00:00:00",
    "startDate" : "2023-12-01 00:00:00",
    "endDate" : "2024-01-31 00:00:00",
    "people" : 8,
    "category" : "CHINESE",
    "meeting" : "OFFLINE",
    "contact" : "KAKAO_OPENCHAT"
}
```
<br>

Response 예시
```json
{
    "postId": 70,
    "memberName": "민서",
    "profileImage": "http://k.kakaocdn.net/dn/bDl6KQ/btsAr6dlIuo/mWekVJjJR4Ky5WcfEulmT0/img_640x640.jpg",
    "title": "HSK 5급 스터디 모집합니다!",
    "content": "매일 단어 암기 인증하고, 일주일에 한 번씩 만나서 같이 실전 모고 풀고 오답 고치는 방식으로 진행하려 합니다.",
    "createdDate": "2023-11-26T00:30:44.2816525",
    "deadLine": "2023-12-01T00:00:00",
    "startDate": "2023-12-01T00:00:00",
    "endDate": "2024-01-31T00:00:00",
    "people": 8,
    "view": 0,
    "recruitment": false,
    "category": "CHINESE",
    "meeting": "OFFLINE",
    "contact": "KAKAO_OPENCHAT",
    "promotion": false
}
```
<br>

## ✨ 모집글 수정 PUT /posts/{post_id}
**Request Parameters**
- Headers: Authorization 

| Field | Type | Description |
|:---|:---|:---|
|title|String|
|content|String|
|deadLine|LocalDateTime|
|startDate|LocalDateTime|
|endDate|LocalDateTime|
|people|Integer|
|category|String|enum: `FRONTEND`, `BACKEND`, `ALGORITHM`, `GAME`, `AI`, `DEV_ETC`, `ENGLISH`, `CHINESE`, `JAPANESE`, `FRENCH`, `GERMAN`, `SPANISH`, `LAN_ETC`, `ISSUE`, `BOOK`, `EXERCISE`, `GET_UP`, `DAILY_ETC`|
|meeting|String|enum: `OFFLINE`, `ONLINE`|
|contact|String|enum: `KAKAO_OPENCHAT`, `GOOGLE_FORM`, `NAVER_FORM`, `EMAIL`|
<br>

**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|postId|Long|
|memberName|String|
|profileImage|String|
|title|String|
|content|String|
|createdDate|LocalDateTime|
|deadLine|LocalDateTime|
|startDate|LocalDateTime|
|endDate|LocalDateTime|
|people|Integer|
|view|Integer|
|recruitment|Boolean|
|category|String|enum: `FRONTEND`, `BACKEND`, `ALGORITHM`, `GAME`, `AI`, `DEV_ETC`, `ENGLISH`, `CHINESE`, `JAPANESE`, `FRENCH`, `GERMAN`, `SPANISH`, `LAN_ETC`, `ISSUE`, `BOOK`, `EXERCISE`, `GET_UP`, `DAILY_ETC`|
|meeting|String|enum: `OFFLINE`, `ONLINE`|
|contact|String|enum: `KAKAO_OPENCHAT`, `GOOGLE_FORM`, `NAVER_FORM`, `EMAIL`|
|promotion|Boolean|
<br>

Request 예시
```json
{
    "title" : "HSK 5급 스터디 모집합니다!",
    "content" : "매일 단어 암기 인증하고, 일주일에 한 번씩 만나서 같이 실전 모고 풀고 오답 고치는 방식으로 진행하려 합니다.",
    "deadLine" : "2023-11-27 00:00:00",
    "startDate" : "2023-11-27 00:00:00",
    "endDate" : "2024-01-31 00:00:00",
    "people" : 8,
    "category" : "CHINESE",
    "meeting" : "ONLINE",
    "contact" : "KAKAO_OPENCHAT"
}
```
<br>

Response 예시
```json
{
    "postId": 70,
    "memberName": "민서",
    "profileImage": "http://k.kakaocdn.net/dn/bDl6KQ/btsAr6dlIuo/mWekVJjJR4Ky5WcfEulmT0/img_640x640.jpg",
    "title": "HSK 5급 스터디 모집합니다!",
    "content": "매일 단어 암기 인증하고, 일주일에 한 번씩 만나서 같이 실전 모고 풀고 오답 고치는 방식으로 진행하려 합니다.",
    "createdDate": "2023-11-26T00:30:44.281653",
    "deadLine": "2023-11-27T00:00:00",
    "startDate": "2023-11-27T00:00:00",
    "endDate": "2024-01-31T00:00:00",
    "people": 8,
    "view": 1,
    "recruitment": false,
    "category": "CHINESE",
    "meeting": "ONLINE",
    "contact": "KAKAO_OPENCHAT",
    "promotion": false
}
```
<br>

## ✨ 모집 여부 변경 PATCH /posts/{post_id}
## ✨ 모집글 삭제 DELETE /posts/{post_id}
## ✨ 모집글 상세 조회 GET /posts/{post_id}
## ✨ 모집글 전체 목록 조회 GET /posts
## ✨ 내가 작성한 글 목록 조회 GET /posts/member
## ✨ 좋아요한 글 목록 조회 GET /posts/heart
## ✨ 홍보 중인 글 목록 조회 GET /posts/promotion
## ✨ 메인페이지 필터링 및 정렬 조회 GET /posts/filtering
