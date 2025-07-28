Welcome to the my-journey-log-BE wiki!

# API

## Account

## Chatbot
### Chatbot
HTTP Method: **POST** 
`/api/v1/chatbot`
- Request
```json
{
    "place": "속초",
    "date": "2",
    "target": "해산물 맛집 탐방"
}
```
- Response
```json
[
    {
        "day": "1일차",
        "time": "아침",
        "recomm": "영금정 & 대포항튀김골목",
        "description": "영금정은 속초 등대전망대와 함께 속초 시내와 동해안을 한눈에 조망할 수 있는 곳입니다. 파도 소리를 들으며 탁 트인 바다를 감상하세요.\n대포항튀김골목은 다양한 튀김을 맛볼 수 있는 곳입니다. 새우튀김, 오징어튀김 등 신선한 해산물 튀김을 즐겨보세요."
    },
    {
        "day": "1일차",
        "time": "점심",
        "recomm": "속초중앙시장 & 붉은대게수산",
        "description": "속초중앙시장은 다양한 먹거리와 볼거리가 있는 속초의 대표적인 시장입니다. 싱싱한 해산물과 닭강정, 씨앗호떡 등을 맛보세요.\n속초중앙시장 내에 위치한 붉은대게수산은 신선한 붉은 대게를 저렴하게 즐길 수 있는 맛집입니다. 찜 요리 또는 탕 요리로 즐겨보세요."
    },
    ...,
    {
        "day": "2일차",
        "time": "저녁",
        "recomm": "외옹치바다향기로 & 장안횟집",
        "description": "외옹치바다향기로는 해안가를 따라 조성된 데크길로, 아름다운 바다 풍경을 감상하며 산책을 즐길 수 있습니다. 특히 밤에는 조명이 켜져 더욱 로맨틱한 분위기를 연출합니다.\n외옹치항 근처에 위치한 장안횟집은 싱싱한 활어회와 해산물을 맛볼 수 있는 곳입니다. 푸짐한 해산물 한 상 차림을 즐겨보세요."
    }
]

```


## Course
### Create Course
HTTP Method: **POST** 
`/api/v1/Course`
- Request
```json
[
    {
        "day": "1일차",
        "time": "아침",
        "recomm": "영금정 & 대포항튀김골목",
        "description": "영금정은 속초 등대전망대와 함께 속초 시내와 동해안을 한눈에 조망할 수 있는 곳입니다. 파도 소리를 들으며 탁 트인 바다를 감상하세요.\n대포항튀김골목은 다양한 튀김을 맛볼 수 있는 곳입니다. 새우튀김, 오징어튀김 등 신선한 해산물 튀김을 즐겨보세요."
    },
    {
        "day": "1일차",
        "time": "점심",
        "recomm": "속초중앙시장 & 붉은대게수산",
        "description": "속초중앙시장은 다양한 먹거리와 볼거리가 있는 속초의 대표적인 시장입니다. 싱싱한 해산물과 닭강정, 씨앗호떡 등을 맛보세요.\n속초중앙시장 내에 위치한 붉은대게수산은 신선한 붉은 대게를 저렴하게 즐길 수 있는 맛집입니다. 찜 요리 또는 탕 요리로 즐겨보세요."
    },
    ...,
    {
        "day": "2일차",
        "time": "저녁",
        "recomm": "외옹치바다향기로 & 장안횟집",
        "description": "외옹치바다향기로는 해안가를 따라 조성된 데크길로, 아름다운 바다 풍경을 감상하며 산책을 즐길 수 있습니다. 특히 밤에는 조명이 켜져 더욱 로맨틱한 분위기를 연출합니다.\n외옹치항 근처에 위치한 장안횟집은 싱싱한 활어회와 해산물을 맛볼 수 있는 곳입니다. 푸짐한 해산물 한 상 차림을 즐겨보세요."
    }
]

```
- Response
```
Course added successfully!
```

### Read Course
HTTP Method: **GET** 
`/api/v1/Course`
- Request
```
Query Param
userId: number
```
- Response
```json
[
    {
        "day": "1일차",
        "time": "아침",
        "recomm": "영금정 & 대포항튀김골목",
        "description": "영금정은 속초 등대전망대와 함께 속초 시내와 동해안을 한눈에 조망할 수 있는 곳입니다. 파도 소리를 들으며 탁 트인 바다를 감상하세요.\n대포항튀김골목은 다양한 튀김을 맛볼 수 있는 곳입니다. 새우튀김, 오징어튀김 등 신선한 해산물 튀김을 즐겨보세요."
    },
    {
        "day": "1일차",
        "time": "점심",
        "recomm": "속초중앙시장 & 붉은대게수산",
        "description": "속초중앙시장은 다양한 먹거리와 볼거리가 있는 속초의 대표적인 시장입니다. 싱싱한 해산물과 닭강정, 씨앗호떡 등을 맛보세요.\n속초중앙시장 내에 위치한 붉은대게수산은 신선한 붉은 대게를 저렴하게 즐길 수 있는 맛집입니다. 찜 요리 또는 탕 요리로 즐겨보세요."
    },
    ...,
    {
        "day": "2일차",
        "time": "저녁",
        "recomm": "외옹치바다향기로 & 장안횟집",
        "description": "외옹치바다향기로는 해안가를 따라 조성된 데크길로, 아름다운 바다 풍경을 감상하며 산책을 즐길 수 있습니다. 특히 밤에는 조명이 켜져 더욱 로맨틱한 분위기를 연출합니다.\n외옹치항 근처에 위치한 장안횟집은 싱싱한 활어회와 해산물을 맛볼 수 있는 곳입니다. 푸짐한 해산물 한 상 차림을 즐겨보세요."
    }
]

```


## User

### 회원가입 (Sign up)

* **URL:** `/api/v1/users/signup`
* **Method:** `POST`

#### Request Body

```json
{
  "email": "test1@example.com",
  "password": "test1234",
  "nickname": "testtest",
  "profileImgUrl": "https://example.com/profile.jpg",
  "bio": "자기소개입니다."
}
```

#### Response

```
회원가입 성공
```

### 회원정보 수정 (Update Profile)

* **URL:** `/api/v1/users/me`
* **Method:** `PATCH`

#### Request Body

```json
{
  "nickname": "새닉네임",
  "profileImgUrl": "https://example.com/my-new-profile.jpg",
  "bio": "안녕하세요, 자기소개 바꿨어요!"
}
```

#### Response

```
회원 정보 수정 성공
```

---

## Place API

### 장소 등록 (Create Place)

* **URL:** `/api/v1/places`
* **Method:** `POST`

#### Request Body

```json
{
  "name": "서울타워",
  "latitude": 37.5512,
  "longitude": 126.9882,
  "description": "서울의 명소",
  "imageUrl": "https://image.com/namsan.jpg",
  "category": "관광지",
  "createdBy": 1
}
```

#### Response

```json
{
  "id": 2,
  "name": "서울타워",
  "latitude": 37.5512,
  "longitude": 126.9882,
  "description": "서울의 명소",
  "imageUrl": "https://image.com/namsan.jpg",
  "category": "관광지",
  "createdBy": 1
}
```

## Plan


## Post

### Create Post
HTTP Method: **POST** 
`/api/v1/post/create`
- Request
```json
{
    "placeId": 3,
    "userId": 3,
    "title": "인천",
    "content": "생선구이 !!"
}
```
- Response
```
Post created
```

### Get Posts (본인 글만 확인 가능)
HTTP Method: **POST**
`/api/v1/post/posts`
- Request
```json
{
    "userId": number
}
```
- Response
```json
[
    {
        "id": 7,
        "placeId": 3,
        "userId": 1,
        "title": "제주",
        "content": "생선구이22",
        "imageUrl": null,
        "createdAt": null
    },
    {
        "id": 11,
        "placeId": 3,
        "userId": 1,
        "title": "제주",
        "content": "생선구이 ~111",
        "imageUrl": null,
        "createdAt": null
    }
]
```

### Get Post Detail
HTTP Method: **POST**
`/api/v1/post/detail`
- Request
```json
{
    "id": 6
}
```
- Response
```json
{
    "id": 6,
    "userId": 1,
    "title": "목포",
    "content": "포항 스틸스",
    "imageUrl": null
}
```

### Patch Post (일부 수정)
HTTP Method: **PATCH**
`/api/v1/post/update`
- Request
```json
{
    "id": 6,
    "userId": 1,
    "title": "목포",
    "content": "포항 스틸스",
    "imageUrl": null
}
```
- Response
```
정보 수정 성공
```

### Delete Post
HTTP Method: **DELETE**
`/api/v1/post/remove`
- Request
```
/api/v1/post/remove/{number}
```
- Response
```
Post deleted
```