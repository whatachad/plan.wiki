## Auth API
### 가입
```http
POST api/users
```

* Request
```json
{
"id" : "abc",
"password" : " ",
"student_num" : 12345678,
"name" : "홍길동",
"position" : "회장",
"sex" : "남",
"phone_number" : "010-1234-5678"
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
GET /api/workout-list
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" , "data" : 
[
{
"id" : 1,
"title" : "강남 스포애니",
"description" : "스포애니로 오세요",
"image" : "https://spoany.img"
},
{
"id" : 2,
"title" : "제목2",
"reply_count" : 0,
"writer" : "성춘향",
"reg_date" : "2018-01-01"
}
]
}
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```
