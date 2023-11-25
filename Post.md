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
Request 예시
- Headers: Authorization 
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
Request 예시
- Headers: Authorization 
```json
```
<br>

Response 예시
```json
true
```
<br>

## ✨ 모집글 삭제 DELETE /posts/{post_id}
Request 예시
- Headers: Authorization 
```json
```
<br>

Response 예시
```json
"성공적으로 삭제되었습니다."
```
<br>

## ✨ 모집글 상세 조회 GET /posts/{post_id}
Request 예시
- Headers: Authorization (optional)
```json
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
    "view": 4,
    "recruitment": true,
    "category": "CHINESE",
    "meeting": "ONLINE",
    "contact": "KAKAO_OPENCHAT",
    "promotion": false,
    "heartCount": 0,
    "heart": false
}
```
<br>

## ✨ 모집글 전체 목록 조회 GET /posts
Request 예시
- Headers: Authorization (optional)
```json
```
<br>

Response 예시
```json
[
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
        "view": 4,
        "recruitment": true,
        "category": "CHINESE",
        "meeting": "ONLINE",
        "contact": "KAKAO_OPENCHAT",
        "promotion": false,
        "heartCount": 0,
        "heart": false
    },
    {
        "postId": 69,
        "memberName": "태영쓰",
        "profileImage": "http://k.kakaocdn.net/dn/bxsFNI/btsAKTjFS70/0bkk3PfeUaz8WW9qIokeD0/img_640x640.jpg",
        "title": "JS 함께 공부해요!",
        "content": "안녕하세요, JavaScript 스터디를 함께할 스터디원을 모집합니다.\n6달 동안 진행할 예정이고 매주 금요일마다 스터디 인증을 하려고 합니다.\n스터디를 진행할 책은 『모던 자바스크립트 Deep Dive』 입니다.\n진도 범위는 같이 정해봐요!\n왕초보 환영합니다. 열심히 하실 분 환영해요.\n아래 오픈채팅 링크로 들어와서 스윗미 보고 지원했다고 말씀해 주세요.\nhttps://open.kakao.com/o/sweetme",
        "createdDate": "2023-11-25T21:27:28.001607",
        "deadLine": "2023-11-30T00:00:00",
        "startDate": "2023-12-07T00:00:00",
        "endDate": "2024-05-07T00:00:00",
        "people": 3,
        "view": 3,
        "recruitment": false,
        "category": "FRONTEND",
        "meeting": "OFFLINE",
        "contact": "KAKAO_OPENCHAT",
        "promotion": true,
        "heartCount": 1,
        "heart": false
    },
    "..."
]
```
<br>

## ✨ 내가 작성한 글 목록 조회 GET /posts/member
Request 예시
- Headers: Authorization 
```json
```
<br>

Response 예시
```json
[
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
        "view": 4,
        "recruitment": true,
        "category": "CHINESE",
        "meeting": "ONLINE",
        "contact": "KAKAO_OPENCHAT",
        "promotion": false,
        "heartCount": 0,
        "heart": false
    }
]
```
<br>

## ✨ 좋아요한 글 목록 조회 GET /posts/heart
Request 예시
- Headers: Authorization 
```json
```
<br>

Response 예시
```json
[
    {
        "postId": 69,
        "memberName": "태영쓰",
        "profileImage": "http://k.kakaocdn.net/dn/bxsFNI/btsAKTjFS70/0bkk3PfeUaz8WW9qIokeD0/img_640x640.jpg",
        "title": "JS 함께 공부해요!",
        "content": "안녕하세요, JavaScript 스터디를 함께할 스터디원을 모집합니다.\n6달 동안 진행할 예정이고 매주 금요일마다 스터디 인증을 하려고 합니다.\n스터디를 진행할 책은 『모던 자바스크립트 Deep Dive』 입니다.\n진도 범위는 같이 정해봐요!\n왕초보 환영합니다. 열심히 하실 분 환영해요.\n아래 오픈채팅 링크로 들어와서 스윗미 보고 지원했다고 말씀해 주세요.\nhttps://open.kakao.com/o/sweetme",
        "createdDate": "2023-11-25T21:27:28.001607",
        "deadLine": "2023-11-30T00:00:00",
        "startDate": "2023-12-07T00:00:00",
        "endDate": "2024-05-07T00:00:00",
        "people": 3,
        "view": 3,
        "recruitment": false,
        "category": "FRONTEND",
        "meeting": "OFFLINE",
        "contact": "KAKAO_OPENCHAT",
        "promotion": true,
        "heartCount": 2,
        "heart": true
    },
    {
        "postId": 36,
        "memberName": "태영쓰",
        "profileImage": "http://k.kakaocdn.net/dn/bxsFNI/btsAKTjFS70/0bkk3PfeUaz8WW9qIokeD0/img_640x640.jpg",
        "title": "신문 스터디 하실 분",
        "content": "언론고시 준비 같이 할 겸 신문 스터디 하실 분 구해요",
        "createdDate": "2023-11-22T23:46:30.344582",
        "deadLine": "2023-12-05T00:00:00",
        "startDate": "2023-12-05T00:00:00",
        "endDate": "2024-12-05T00:00:00",
        "people": 11,
        "view": 46,
        "recruitment": false,
        "category": "ISSUE",
        "meeting": "ONLINE",
        "contact": "GOOGLE_FORM",
        "promotion": true,
        "heartCount": 2,
        "heart": true
    }
]
```
<br>

## ✨ 홍보 중인 글 목록 조회 GET /posts/promotion
Request 예시
- Headers: Authorization (optional)
```json
```
<br>

Response 예시
```json
[
    {
        "postId": 30,
        "memberName": "최예빈",
        "profileImage": "https://drive.google.com/file/d/1Ty3KesiUVDeWs6YPOP-iXA5IG3Z-h6hD/view?usp=drive_link",
        "title": "알고리즘 스터디",
        "content": "하루에 문제 5개씩 풀고 인증해요~~!",
        "createdDate": "2023-11-22T23:27:06.839538",
        "deadLine": "2024-01-05T00:00:00",
        "startDate": "2024-02-04T00:00:00",
        "endDate": "2024-03-20T00:00:00",
        "people": 15,
        "view": 434,
        "recruitment": false,
        "category": "ALGORITHM",
        "meeting": "ONLINE",
        "contact": "NAVER_FORM",
        "promotion": true,
        "heartCount": 0,
        "heart": false
    },
    {
        "postId": 35,
        "memberName": "태영쓰",
        "profileImage": "http://k.kakaocdn.net/dn/bxsFNI/btsAKTjFS70/0bkk3PfeUaz8WW9qIokeD0/img_640x640.jpg",
        "title": "프랑스어 스터디 같이 하실 분",
        "content": "프랑스어 겨울계절 같이 들어요",
        "createdDate": "2023-11-22T23:44:08.911506",
        "deadLine": "2023-11-28T00:00:00",
        "startDate": "2023-12-20T00:00:00",
        "endDate": "2024-01-15T00:00:00",
        "people": 4,
        "view": 51,
        "recruitment": false,
        "category": "FRENCH",
        "meeting": "OFFLINE",
        "contact": "EMAIL",
        "promotion": true,
        "heartCount": 0,
        "heart": false
    },
    "..."
]
```
<br>

## ✨ 메인페이지 필터링 및 정렬 조회 GET /posts/filtering?recruitment={recruitment}&category={category}&sort={sort}
**Request Parameters**
- Headers: Authorization (optional)

| Field | Type | Description |
|:---|:---|:---|
|recruitment|Boolean|
|category|String|enum: `FRONTEND`, `BACKEND`, `ALGORITHM`, `GAME`, `AI`, `DEV_ETC`, `ENGLISH`, `CHINESE`, `JAPANESE`, `FRENCH`, `GERMAN`, `SPANISH`, `LAN_ETC`, `ISSUE`, `BOOK`, `EXERCISE`, `GET_UP`, `DAILY_ETC`|
|sort|String|enum: `DATE`, `VIEW`, `HEART`|
<br>

Request 예시
```json
```
<br>

Response 예시
```json
[
    {
        "postId": 31,
        "memberName": "하나둘셋",
        "profileImage": "https://drive.google.com/file/d/1Ty3KesiUVDeWs6YPOP-iXA5IG3Z-h6hD/view?usp=drive_link",
        "title": "스프링 스터디원 모집합니다",
        "content": "스프링 스터디원을 모집합니다~ 많은 관심 부탁드려요!!",
        "createdDate": "2023-11-22T23:35:13.467395",
        "deadLine": "2023-10-10T00:00:00",
        "startDate": "2023-10-20T00:00:00",
        "endDate": "2023-12-20T00:00:00",
        "people": 10,
        "view": 26,
        "recruitment": false,
        "category": "BACKEND",
        "meeting": "ONLINE",
        "contact": "KAKAO_OPENCHAT",
        "promotion": false,
        "heartCount": 3,
        "heart": false
    },
    {
        "postId": 68,
        "memberName": "하나둘셋",
        "profileImage": "https://drive.google.com/file/d/1Ty3KesiUVDeWs6YPOP-iXA5IG3Z-h6hD/view?usp=drive_link",
        "title": "JPA 스터디원 모집합니다",
        "content": "안녕하세요, JPA 스터디를 함께할 팀원을 모집합니다.\n3달 동안 진행할 예정이고 매주 금요일마다 스터디 인증을 하려고 합니다.\n스터디를 진행할 책은 『자바 ORM 표준 JPA 프로그래밍』입니다.\n왕초보 환영합니다.\n아래 오픈채팅 링크로 들어와서 스윗미 보고 지원했다고 말씀해 주세요.\n\nhttps://open.kakao.com/o/sweetme",
        "createdDate": "2023-11-25T19:59:27.836884",
        "deadLine": "2024-01-05T00:00:00",
        "startDate": "2024-01-10T00:00:00",
        "endDate": "2024-04-10T00:00:00",
        "people": 5,
        "view": 2,
        "recruitment": false,
        "category": "BACKEND",
        "meeting": "ONLINE",
        "contact": "KAKAO_OPENCHAT",
        "promotion": false,
        "heartCount": 0,
        "heart": false
    }
]
```
<br>
