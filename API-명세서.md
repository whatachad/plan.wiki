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
> 지정한 시간에 신규 스케쥴을 생성합니다. (신규 스케쥴은 예산이 0(number) 입니다.)
> designatedTime은 클라이언트가 지정한 시간을 의미합니다. 값이 null 일 경우, 서버에서 현재 시간을 대신 삽입합니다.

* Request
```jsonc
{
  "designatedTime": "2023-12-14T16:34"
}
```

* Response
```jsonc
SUCCESS { "code" : 200, "message" : "Success" }
```
```jsonc
FAIL { "code" : 500, "message" : "Fail" }
```

#### 3.1.2. 스케쥴 리스트 조회
```http
GET /api/schedules?month=202303
```

> 쿼리가 없다면 이번 달을, 쿼리가 있다면 해당하는 달의 모든 리스트를 조회합니다.
> soft-delete를 적용하여, deletedAt 이 null인 항목만 조회합니다.

* Response
```jsonc
SUCCESS { "code" : 200, "message" : "Success" , "data" : 
  {
    "scheduleId": 1,
    "totalIncome": 10000,
    "totalSpend": 2000,
    "status": false,
    "designatedTime": "2023-12-14T16:34",
    "createdAt": "2023-12-14T16:34",
    "updatedAt": null,
    "deletedAt": null,
    "budget": "10000",
    "accountData": [
      {
        "accountId": 1,
        "title": "식료품 구매",
        "category": "식비",
        "cost": 10000,
        "type": "spend",
        "designatedTime": "2023-12-14T16:34",
        "createdAt": "2023-12-14T16:34",
        "updatedAt": null,
        "deletedAt": null
      },
      {
        "accountId": 2,
        "title": "세뱃돈",
        "category": "용돈",
        "cost": 1000,
        "type": "income",
        "designatedTime": "2023-12-14T16:34",
        "createdAt": "2023-12-14T16:34",
        "updatedAt": null,
        "deletedAt": null
      },
    ],
    "dayworkData": [
      {
        "dayworkId": 1,
        "title": "런닝 3km",
        "status": true,
        "color": "red",
        "designatedTime": "2023-12-14T16:34",
        "createdAt": "2023-12-14T16:34",
        "updatedAt": null,
        "deletedAt": null
      },
      {
        "dayworkId": 2,
        "title": "쇼핑하기",
        "status": false,
        "color": "green",
        "designatedTime": "2023-12-14T16:34",
        "createdAt": "2023-12-14T16:34",
        "updatedAt": null,
        "deletedAt": null
      },
      {
        "dayworkId": 3,
        "title": "심부름하기",
        "status": false,
        "color": "yellow",
        "designatedTime": "2023-12-14T16:34",
        "createdAt": "2023-12-14T16:34",
        "updatedAt": null,
        "deletedAt": null
      }
    ]
  }
}
```

```jsonc
FAIL { "code" : 500, "message" : "Fail" }
```
#### 3.1.3. 스케쥴 수정
```http
UPDATE /api/schedules/:scheduleId
```
> scheduleId에 해당하는 스케쥴의 날짜 혹은 예산을 변경합니다.

* Request
```jsonc
{
  "designatedTime": "2023-12-14T16:34",
  "budget": "10000"
}
```

* Response
```jsonc
SUCCESS { "code" : 200, "message" : "Success" }
```
```jsonc
FAIL { "code" : 500, "message" : "Fail" }
```

#### 3.1.4. 스케쥴 삭제
```http
DELETE /api/schedules/:scheduleId
```
> scheduleId에 해당하는 스케쥴을 삭제합니다.

* Response
```jsonc
SUCCESS { "code" : 200, "message" : "Success" }
```
```jsonc
FAIL { "code" : 500, "message" : "Fail" }
```

### 3.2. 가계부
#### 3.2.1. 가계부 생성
```http
POST /api/schedules/:scheduleId/accounts
```
> scheduleId에 해당하는 스케쥴 내에, 신규 가계부를 작성합니다.

* Request
```jsonc
{
  "title": "식료품 구매",
  "cost": 10000,
  "type": "spend",
  "category": "식비"
}
```

> 지출 카테고리 : 식비, 교육, 경조/선물, 고정지출, 술/유흥, 교통, 금융, 문화/여가, 카페/간식, 의복/미용, 주거/통신, 생활, 업무, 여행/숙박, 곗돈, 의료/건강, 쇼핑, 교육/학습, 기타

> 수입 카테고리 : 사업수입, 금융수입, 기타수입, 용돈

* Response
```jsonc
SUCCESS { "code" : 200, "message" : "Success" }
```
```jsonc
FAIL { "code" : 500, "message" : "Fail" }
```

#### 3.2.2. 가계부 수정

```http
UPDATE /api/schedules/:scheduleId/accounts/:accountId
```
> scheduleId에 해당하는 스케쥴 내에서, accountId에 해당하는 가계부 항목을 수정합니다.

```jsonc
{
  "title": "식료품 구매",
  "category": "식비",
  "cost": 10000,
  "type": "spend",
  "designatedTime": "2023-12-14T16:34",
}
```

* Response
```jsonc
SUCCESS { "code" : 200, "message" : "Success"}
```
```jsonc
FAIL { "code" : 500, "message" : "Fail" }
```

#### 3.2.3. 가계부 삭제
```http
DELETE /api/schedules/:scheduleId/accounts/:accountId
```
> scheduleId에 해당하는 스케쥴 내에서, accountId에 해당하는 가계부 항목을 삭제합니다.

* Response
```jsonc
SUCCESS { "code" : 200, "message" : "Success"}
```
```jsonc
FAIL { "code" : 500, "message" : "Fail" }
```

### 3.3. Daywork
#### 3.3.1. Daywork 생성
```http
POST /api/schedules/:scheduleId/dayworks/
```
> scheduleId에 해당하는 스케쥴 내에, 신규 할 일 항목을 작성합니다.


* Request
```jsonc
{
  "title": "런닝 3km",
  "color": "red",
}
```

* Response
```jsonc
SUCCESS { "code" : 200, "message" : "Success" }
```
```jsonc
FAIL { "code" : 500, "message" : "Fail" }
```
> 컬러 : 사용자가 자유롭게 할 일을 색상으로 마킹하는 카테고리, 우선은 중요도에 따라 빨,노,초만 기입하였습니다. (다양한 색상을 넣을 수있게 만들지는 의견 필요.)

> 컬러종류 : "red" | "yellow" | "green"

#### 3.3.2. DayWork 수정

```http
UPDATE /api/schedules/:scheduleId/dayworks/:dayworkId
```
> scheduleId에 해당하는 스케쥴 내에서, dayworkId에 해당하는 할 일 항목을 수정합니다.

```jsonc
{
  "title": "런닝 3km",
  "color": "red",
  "designatedTime": "2023-12-14T16:34",
}
```

* Response
```jsonc
SUCCESS { "code" : 200, "message" : "Success"}
```
```jsonc
FAIL { "code" : 500, "message" : "Fail" }
```

#### 3.3.3. DayWork 삭제
```http
DELETE /api/schedules/:scheduleId/dayworks/:dayworkId
```
> scheduleId에 해당하는 스케쥴 내에서, dayworkId에 해당하는 가계부 항목을 삭제합니다.

* Response
```jsonc
SUCCESS { "code" : 200, "message" : "Success"}
```
```jsonc
FAIL { "code" : 500, "message" : "Fail" }
```
