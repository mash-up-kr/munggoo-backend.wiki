# Munggoo API Document

## HOST

[https://15.164.62.183:8080/](https://15.164.62.183:8080/)

## API

name | method | uri
--- | --- | ---
[디바이스 추가하기](#디바이스-추가하기) | `POST` | /v1/devices
[디바이스 조회하기](#디바이스-조회하기) | `GET` | /v1/devices/{deviceKey}
[모든 파일 목록 조회하기](#모든-파일-목록-조회하기) | `GET` | /v1/devices/{deviceId}/files
[새 파일 추가하기](#새-파일-추가하기) | `POST` | /v1/devices/{deviceId}/files
[단일 파일 모든 하이라이트 조회하기](#단일-파일-모든-하이라이트-조회하기) | `GET` | /v1/devices/{deviceId}/files/{fileId}/highlights
[단일 파일 하이라이트 추가하기](#단일-파일-하이라이트-추가하기) | `POST` | /v1/devices/{deviceId}/files/{fileId}/highlights
[단일 파일 단일 하이라이트 삭제하기](#단일-파일-단일-하이라이트-삭제하기) | `DELETE` | /v1/devices/{deviceId}/files/{fileId}/highlights/{highlightId}
[단일 파일 퀴즈 조회하기](#단일-파일-퀴즈-조회하기) | `GET` | /v1/devices/{deviceId}/files/{fileId}/quiz
[단일 파일 퀴즈 조회하기 재시험](#단일-파일-퀴즈-조회하기-재시험) | `GET` | /v1/devices/{deviceId}/files/{fileId}/quiz/re
[단일 파일 퀴즈 결과 제출하기](#단일-파일-퀴즈-결과-제출하기) | `POST` | /v1/devices/{deviceId}/files/{fileId}/quiz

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

### 디바이스 조회하기
```
[Request]
GET /v1/devices/{deviceKey}

[Response: 200, OK]
{
    "id": 1
}

[Response: 404, NOT_FOUND]
{
    "code": 404,
    "msg": "Device Does Not Exist.",
    "timestamp": "2019-07-11T17:44:45.349"
}
```

### 모든 파일 목록 조회하기
```
[Request]
GET /v1/devices/{deviceId}/files

[Response: 200, OK]
{
    "files": [
        {
            "id": 1,
            "name": "파일이름입니다1"
        },
        {
            "id": 2,
            "name": "파일이름입니다2"
        }    
    ]
}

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
POST /v1/devices/{deviceId}/files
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
GET /v1/devices/{deviceId}/files/{fileId}/highlights

[Response: 200, OK]
{
    "highlights": [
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
}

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
POST /v1/devices/{deviceId}/files/{fileId}/highlights
Accept: application/json
Content-Type: application/json
{
    "highlights": [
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
}

[Response: 200, OK]
{
    "highlights": [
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
}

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
DELETE /v1/devices/{deviceId}/files/{fileId}/highlights/{highlightId}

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
GET /v1/devices/{deviceId}/files/{fileId}/quiz

[Response: 200, OK]
{
    "quizzes": [
        {
            "startIndex": 10,
            "endIndex": 20
        },
        {
            "startIndex": 50,
            "endIndex": 60
        }
    ]
}
```

### 단일 파일 퀴즈 조회하기 재시험
```
[Request]
GET /v1/devices/{deviceId}/files/{fileId}/quiz/re

[Response: 200, OK]
{
    "quizzes": [
        {
            "startIndex": 10,
            "endIndex": 20
        },
        {
            "startIndex": 50,
            "endIndex": 60
        }
    ]
}
```

### 단일 파일 퀴즈 결과 제출하기
```
[Request]
POST /v1/devices/{deviceId}/files/{fileId}/quiz
Accept: application/json
Content-Type: application/json

{
    "answers": [
        {
            "userAnswer": "안녕"
        },
        {
            "userAnswer": "몰라"
        }
    ]
}

[Response: 200, OK]

{
    "score": 1,
    "perfectScore": 2, 
    "results":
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