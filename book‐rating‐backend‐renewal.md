# 📌 books
## ✔️ `get` : /books

### response
-  `200`
```json
[
    {
        "id": 2,
        "isbn": "2020",
        "title": "코난",
        "tags": [
            {
                "id": 4,
                "name": "Historical"
            },
            {
                "id": 3,
                "name": "Romance"
            }
        ],
        "averageRating": 4.0,
        "thumbnail": "djdkwlkejr"
    }
]
```
## ✔️ `post` : /books
### request
```json
{
  "isbn": "1011",
  "title": "book1",
  "tags": [3, 8],
  "thumbnail": "bookurl"
}
```
### response
- `201`
```json
{
    "id": 38,
    "isbn": "1011",
    "title": "book1",
    "tags": [
        {
            "id": 3,
            "name": "Romance"
        },
        {
            "id": 8,
            "name": "British"
        }
    ],
    "averageRating": 0.0,
    "thumbnail": "bookurl"
}
```
- `409` : isbn 중복

## ✔️ `delete` : /books/{id}
### response
- `200`

# 📌 Reviews
## ✔️ `get` : /books/{bookId}/reviews
### response
- `200`
```json
[
    {
        "bookId": 17,
        "reviews": {
            "id": 10,
            "rating": 5,
            "content": "17번 책 테스트 리뷰2",
            "updatedAt": "2024-11-22T03:43:36.022018",
            "user": {
                "id": 12,
                "username": "김춘배"
            }
        }
    }
]
```

## ✔️ `post` : /books/{bookId}/reviews
### request
```json
{
  "rating": 5,
  "content": "string"
}
```
### respone
- `200`
```json
{
    "review": {
        "id": 14,
        "content": "17 책 리뷰임",
        "rating": 5,
        "updatedAt": "2024-11-22T06:05:43.66585"
    },
    "averageRating": 5.0
}
```
- `400` : 책 없을 경우, 내용 입력안할경우, 평점 0이하 5이상일 경우 

## ✔️ `patch` : /books/{bookId}/reviews/{id}

### request
```json
{
  "content": "17책 리뷰 수정"
}
```

### response
- `200`
```json
{
  "content": "17책 리뷰 수정"
}
```
- `400`

## ✔️ `delete` : /books/{bookId}/reviews/{id}
### response
- `200`

## ✔️ `get` : /books/{bookId}/reviews/my-review
### response
- `200`
```json
[
    {
        "id": 9,
        "rating": 5,
        "content": "17번 책 테스트 리뷰",
        "updatedAt": "2024-11-22T03:39:37.69439",
        "user": {
            "id": 12,
            "username": "김춘배"
        }
    }
]
```

# 📌 Auth
## ✔️ `post` : /auth/register
### request
```json
{
  "username": "나르시스",
  "password": "1234"
}
```

### response
- `200`
```json
{
    "id": 13,
    "providerId": null,
    "username": "나르시스",
    "password": "$2a$10$ATNwO4w2g6qxmoNZbjW1IepiNQzq.mmegOUFtlirCOLyWiQFDcYmq",
    "role": "ROLE_USER"
}
```

## ✔️ `post` : /auth/login ✅
### request
```form-data
username : 나르시스
password : 비밀번호
```
### response
- `201`

## ✔️ `get` : /auth/logout
### response
- `200`

## ✔️ `get` : /auth/me
### response
- `200`
```json
{
    "id": 12,
    "username": "김춘배",
    "reviews": [
        {
            "id": 5,
            "bookId": 2,
            "rating": 5,
            "content": "짱 재밌음",
            "updatedAt": "2024-11-21T04:59:43.174705",
            "userId": 12,
            "user": "김춘배"
        }
}
```

