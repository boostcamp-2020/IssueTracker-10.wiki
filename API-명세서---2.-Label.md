## 레이블 API

### 레이블 목록 조회
```http
GET /api/label
```

- Response Status code

code | 설명
--- | ---
200 | 정상적으로 생성
401 | 헤더에 토큰을 실지 않는 경우 (로그인 X)
500 | 내부 서버 에러

- Response
``` json=
{
    "message": "The request is successfully processed"
    "data": [
        {
            "id": Number,
            "title": String,
            "discription": String,
            "color": String,
        }
    ]
}
```

### 레이블 생성
```http
POST /api/label
```
- Request
```json=
{
    "title": String (required),
    "description": String,
    "color": String (required),
}
```
- Response Status code

code | 설명
--- | ---
200 | 정상적으로 생성
400 | **request body**가 정상적이지 않은 경우 (타이틀/컬러 필드는 필수)
401 | 헤더에 토큰을 실지 않는 경우 (로그인 X)
500 | 내부 서버 에러

- Response
``` json=
{
    "message": "The request is successfully processed"
}
```

### 레이블 갱신
```http
PUT /api/label/{labelId}
```
- Request
```json=
{
    "title": String (required),
    "description": String,
    "color": String (required),
}
```
- Response Status code

code | 설명
--- | ---
200 | 정상적으로 갱신
400 | **request body**가 정상적이지 않은 경우 (타이틀/컬러 필드는 필수)
401 | 헤더에 토큰을 실지 않는 경우 (로그인 X)
500 | 내부 서버 에러

- Response
``` json=
{
    "message": "The request is successfully processed"
}
```

### 레이블 삭제
```http
DELETE /api/label/{labelId}
```

- Response Status code

code | 설명
--- | ---
200 | 정상적으로 삭제
401 | 헤더에 토큰을 실지 않는 경우 (로그인 X)
404 | 해당 id를 가지는 레이블이 존재하지 않는 경우
500 | 내부 서버 에러

- Response
``` json=
{
    "message": "The request is successfully processed"
}
```
