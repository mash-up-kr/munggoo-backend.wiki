# Munggoo API Document

## HOST

[https://13.124.132.184:8080/](https://13.124.132.184:8080/)

## API

name | method | uri
--- | --- | ---
[디바이스 추가히기](#디바이스-추가하기) | `POST` | /v1/devices
[모든 파일 목록 조회하기](#모든-파일-목록-조회하기) | `GET` | /v1/devices/{device_id}/files
[새 파일 추가하기](#새-파일-추가하기) | `POST` | /v1/devices/{device_id}/files
[단일 파일 모든 하이라이트 조회하기](#단일-파일-모든-하이라이트-조회하기) | `GET` | /v1/devices/{device_id}/files/{file_id}/highlights
[단일 파일 하이라이트 추가하기](#단일-파일-하이라이트-추가하기) | `POST` | /v1/devices/{device_id}/files/{file_id}/highlights
[단일 파일 단일 하이라이트 삭제하기](#단일-파일-단일-하이라이트-삭제하기) | `DELETE` | /v1/devices/{device_id}/files/{file_id}/highlights/{highlight-id}
[단일 파일 퀴즈 조회하기](#단일-파일-퀴즈-조회하기) | `GET` | /v1/devices/{device_id}/files/{file_id}/quiz
[단일 파일 퀴즈 조회하기 재시험](#단일-파일-퀴즈-조회하기-재시험) | `GET` | /v1/devices/{device_id}/files/{file_id}/quiz/re
[단일 파일 퀴즈 결과 제출하기](#단일-파일-퀴즈-결과-제출하기) | `POST` | /v1/devices/{device_id}/files/{file_id}/quiz

### 디바이스 추가하기
```
[Request]
POST /v1/devices
Accept: application/json
Content-Type: application/json

{
    "deviceKey": "qwer1234"
}

[Response: 200, OK]
{
    "id": 123,
    "deviceKey": "qwer1234",
    "createdAt": "2019-06-30T14:01:32.967Z"
}

[Response: 409, CONFLICT]
{
    "code": 409,
    "msg": "Duplicated Device.",
    "timestamp": "2019-07-11T17:44:45.349"
}
```

### 모든 파일 목록 조회하기
```
[Request]
GET /v1/devices/{device-id}/files

[Response: 200, OK]
[
    {
        "id": 1,
        "name": "파일이름입니다1"
    },
    {
        "id": 2,
        "name": "파일이름입니다2"
    }    
]

[Response: 404, NOT_FOUND]
{
    "code": 404,
    "msg": "File Does Not Exist.",
    "timestamp": "2019-07-11T17:44:45.349"
}
```

### 새 파일 추가하기
```
[Request]
POST /v1/devices/{device-id}/files
Accept: application/json
Content-Type: application/json

{
    "name": "파일이름입니다"
}

[Response: 200, OK]
{
    "id" : 1,
    "name": "파일이름입니다"
}

[Response: 409, CONFLICT]
{
    "code": 409,
    "msg": "Duplicated File Name.",
    "timestamp": "2019-07-11T17:44:45.349"
}
```

### 단일 파일 모든 하이라이트 조회하기
```
[Request]
GET /v1/devices/{device-id}/files/{file-id}/highlights

[Response: 200, OK]
[
    {
        "id": 1,
        "startIndex": 10,
        "endIndex": 20,
        "content": "안녕",
        "isImportant": true
    },
    {
        "id": 2,
        "startIndex": 50,
        "endIndex": 60,
        "content": "반가워",
        "isImportant": false
    }
]

[Response: 404, NOT_FOUND]
{
       "code": 404,
       "msg": "Highlight Does Not Exist.",
       "timestamp": "2019-07-11T17:44:45.349"
}
```

### 단일 파일 하이라이트 추가하기
```
[Request]
POST /v1/devices/{device-id}/files/{file-id}/highlights
Accept: application/json
Content-Type: application/json

[
    {
        "startIndex": 10,
        "endIndex": 20,
        "content": "안녕",
        "isImportant": 1
    },
    {
        "startIndex": 50,
        "endIndex": 60,
        "content": "반가워 정말로 진짜야",
        "isImportant": 0
    }
]

[Response: 200, OK]
[
    {
        "id": 1,
        "fileId": 1,
        "startIndex": 10,
        "endIndex": 20,
        "content": "안녕",
        "type": "WORD",
        "isImportant": true
    },
    {
        "id": 2,
        "fileId": 1,
        "startIndex": 50,
        "endIndex": 60,
        "content": "반가워 정말로 진짜야",
        "type": "SENTENCE",
        "isImportant": false
    }
]

[Response: 400, BAD_REQUEST]
{
    "code": 400,
    "msg": "Request Body Is Empty.",
    "timestamp": "2019-07-11T17:44:45.349"
}
```

### 단일 파일 단일 하이라이트 삭제하기
```
[Request]
DELETE /v1/devices/{device-id}/files/{file-id}/highlights/{highlight-id}

[Response: 200, OK]

{
    "id": 1,
    "fileId": 1,
    "startIndex": 10,
    "endIndex": 20,
    "content": "안녕",
    "type": "WORD",
    "isImportant": true
}

[Response: 404, NOT_FOUND]
{
    "code": 404,
    "msg": "Highlight Does Not Exist.",
    "timestamp": "2019-07-11T17:44:45.349"
}
```

### 단일 파일 퀴즈 조회하기
```
[Request]
GET /v1/devices/{device-id}/files/{file-id}/quiz

[Response: 200, OK]
[
    {
        "startIndex": 10,
        "endIndex": 20
    },
    {
        "startIndex": 50,
        "endIndex": 60
    }
]
```

### 단일 파일 퀴즈 조회하기 재시험
```
[Request]
GET /v1/devices/{device-id}/files/{file-id}/quiz/re

[Response: 200, OK]
[
    {
        "startIndex": 10,
        "endIndex": 20
    },
    {
        "startIndex": 50,
        "endIndex": 60
    }
]
```

### 단일 파일 퀴즈 결과 제출하기
```
[Request]
POST /v1/devices/{device-id}/files/{file-id}/quiz
Accept: application/json
Content-Type: application/json

[
    {
        "userAnswer": "안녕"
    },
    {
        "userAnswer": "몰라"
    }
]

[Response: 200, OK]

{
    "score": 1,
    "perfect_score": 2, 
    "result":
        [
            {
                "userAnswer": "안녕",
                "realAnswer": "안녕",
                "mark": 1
            },
            {
                "userAnswer": "몰라",
                "realAnswer": "반가워",
                "mark": 0
            } 
        ]
}
```