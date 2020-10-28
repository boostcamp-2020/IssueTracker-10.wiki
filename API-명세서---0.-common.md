## 공통 status code

코드 | 설명
--- | ---
200 | OK (정상 처리)
400 | Bad Request (invalid한 요청)
401 | Unauthorized (auth 토큰 invalid)
404 | Not Found (존재하지 않는 API, 데이터를 찾을 수 없음)

## 공통 헤더필드
```json=
{
    "Authorization": \(토큰 값),
    "Content-Type": "Application/json"
}
```

> 토큰 값이 없으면 401이 리턴됩니당 🤔