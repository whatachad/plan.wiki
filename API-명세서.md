## Auth API
### 가입
```http
POST api/users
```

* Request
```json
{
"id" : "abc",
"password" : "123123",
"email" : "example@gmail.com",
"name" : "홍길동",
}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

### 로그인
```http
POST api/users/login
```

* Request
```json
{
"id" : "abc",
"password" : " "
}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```


## 운동시설 API

### 운동시설 리스트
```http
GET /api/workout
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" , "data" : 
[
{
"id" : 1,
"title" : "강남 스포애니",
"location" : {lat: "123.54", lng: "54.24"}
"description" : "스포애니로 오세요",
"image" : "https://spoany.img"
},
{
"id" : 2,
"title" : "강남 놀이터",
"location" : {lat: "123.54", lng: "54.24"}
"description" : "철봉 있어요",
"image" : "https://spoany.img"
},
]
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

### 운동 시설 상세
```http
GET /api/workout/{id}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" , "data" : 
{
"id" : 1,
"location" : {lat: "123.54", lng: "54.24"}
"title" : "강남 스포애니",
"description" : "스포애니로 오세요",
"image" : "https://spoany.img"
}
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

### 운동 시설 추가
```http
POST /api/workout/
```

* Request
```json
{
"location" : {lat: "123.54", lng: "54.24"}
"title" : "강남 스포애니",
"description" : "스포애니로 오세요",
"image" : "https://spoany.img"
}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

### 시설 검색
```http
GET /api/search?term=term
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" , "data" : 
[
{
"id" : 1,
"title" : "강남 스포애니",
"location" : {lat: "123.54", lng: "54.24"}
"description" : "스포애니로 오세요",
"image" : "https://spoany.img"
},
{
"id" : 2,
"title" : "강남 놀이터",
"location" : {lat: "123.54", lng: "54.24"}
"description" : "철봉 있어요",
"image" : "https://spoany.img"
},
]
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

## 캘린더 API

## 예산 API

