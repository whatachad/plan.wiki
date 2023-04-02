## 1. Auth API
### 1.1. 가입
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

### 1.2. 로그인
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


## 2. 운동시설 API

### 2.1. 주변 운동시설 조회
```http
GET /v1/facilities?page=0&size=10&category=HEALTH&latitude=37.484231&longitude=126.929699&&distance=1500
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

### 2.2. 운동 시설 상세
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

### 2.3. 운동 시설 추가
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

### 2.4. 시설 검색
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

## 3. 스케쥴 API
### 3.1. 스케쥴

#### 3.1.1. 스케쥴 생성
```http
POST /api/schedules
```

* Request
```json
{
  "year": "2023",
  "month": "03",
  "day": "23"
}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

#### 3.1.2. 스케쥴 리스트 조회
```http
GET /api/schedules
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" , "data" : 
  [
    {
      "scheduleId": "1",
      "userId": "1",
      "totalIncome": 10000,
      "totalSpend": 2000,
      "status": false,
      "year": "2023",
      "month": "03",
      "day": "23"
    },
    {
      "scheduleId": "2",
      "userId": "1",
      "totalIncome": 10000,
      "totalSpend": 2000,
      "status": false,
      "year": "2023",
      "month": "03",
      "day": "23"
    },
  ]
}
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```
#### 3.1.3. 스케쥴 수정
#### 3.1.4. 스케쥴 삭제

### 3.2. 가계부
#### 3.2.1. 가계부 생성
```http
POST /api/schedules/:scheduleId/accounts
```

* Request
```json
{
  "title": "식료품 구매",
  "cost": 10000,
  "type": "spend",
  "category": "식비"
}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

> 지출 카테고리 : 식비, 교육, 경조/선물, 고정지출, 술/유흥, 교통, 금융, 문화/여가, 카페/간식, 의복/미용, 주거/통신, 생활, 업무, 여행/숙박, 곗돈, 의료/건강, 쇼핑, 교육/학습, 기타

> 수입 카테고리 : 사업수입, 금융수입, 기타수입, 용돈

#### 3.2.2. 가계부 리스트 조회

```http
GET /api/schedules/:scheduleId/accounts
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" , "data" : 
  [
    {
      "accountId": "1",
      "scheduleId": "1",
      "userId": "1",
      "title": "식료품 구매",
      "category": "식비",
      "cost": 10000,
      "type": "spend",
      "year": "2023",
      "month": "03",
      "day": "23",
      "time": "22:20"
    },
    {
      "accountId": "2",
      "scheduleId": "1",
      "userId": "1",
      "title": "세뱃돈",
      "category": "용돈",
      "cost": 1000,
      "type": "income",
      "year": "2023",
      "month": "03",
      "day": "23",
      "time": "06:21"
    },
  ]
}
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```
#### 3.2.3. 가계부 수정
#### 3.2.4. 가계부 삭제

### 3.3. DayWork
#### 3.3.1. DayWork 생성
```http
POST /api/schedules/:scheduleId/dayworks/
```

* Request
```json
{
  "title": "런닝 3km",
  "color": "red",
}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```
> 컬러 : 사용자가 자유롭게 할 일을 색상으로 마킹하는 카테고리, 우선은 중요도에 따라 디폴트,빨,노,초만 기입하였습니다. (다양한 색상을 넣을 수있게 만들지는 의견 필요.)

> 컬러종류 : "defalut", "red", "yellow", "green"

#### 3.3.2. DayWork 리스트 조회
```http
GET /api/schedules/:scheduleId/dayworks/
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" , "data" : 
  [
    {
      "dayWorkId": "1",
      "scheduleId": "1",
      "userId": "1",
      "title": "런닝 3km",
      "status": true,
      "color": "red",
    },
    {
      "dayWorkId": "2",
      "scheduleId": "1",
      "userId": "1",
      "title": "장보기",
      "status": false,
      "color": "green",
    },
  ]
}
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```
#### 3.3.3. DayWork 수정
#### 3.3.4. DayWork 삭제

### 3.4. 예산
#### 3.4.1. 예산 생성
```http
POST /api/budget/
```

* Request
```json
{
  "budget": 10000,
}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```
#### 3.4.2. 예산 조회
#### 3.4.3. 예산 수정
#### 3.4.4. 예산 삭제
