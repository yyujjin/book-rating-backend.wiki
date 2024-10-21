# 로그인

### 1. Get UserInfo
- **Description**: 로그인된 유저의 정보를 받아옵니다.
- **Method**: `POST`
- **Endpoint**: `/loginInfo`



# 태그

### 1. Get tags

- **Description**: 책 등록 시 태그 정보를 받아오기 위해 호출합니다.
- **Method**: `GET`
- **Endpoint**: `/tags`
- **Response**:
    
    ```json
    [
        {
            "id": 1,
            "name": "Classic"
        },
        {
            "id": 2,
            "name": "Dystopian"
        },
        {
            "id": 3,
            "name": "Romance"
        }
    ]
    ```
    
- **Note**: 태그는 조회 API만 필요합니다.

# 책

### 1. Get Books

- **Description**: 모든 책의 목록을 조회합니다.
- **Method**: `GET`
- **Endpoint**: `/books`
- **Response**:
    
    ```json
    [
        {
            "id": 1,
            "isbn": "9780060935467",
            "title": "To Kill a Mockingbird",
            "tags": [
                {
                    "id": 1,
                    "name": "Classic"
                },
                {
                    "id": 7,
                    "name": "American"
                }
            ]
        }
    ]
    
    ```
    

### 2. Create Book

- **Description**: 새로운 책을 등록합니다.
- **Method**: `POST`
- **Endpoint**: `/books`
- **Request**:
    
    ```json
    {
      "isbn": "10101011",
      "title": "book1",
      "tagIds": [3, 8]
    }
    ```
    
- **Response**:
    - **201 OK**:
    
    ```json
    {
        "id": 7,
        "isbn": "10101011",
        "title": "book1",
        "tagIds": [8,3]       
    }
    ```
    
    - **409 Error**:
    
    ```json
    
    {
        "error": "이미 존재하는 책입니다"
    }
    ```
    

### 3.**Update Book**

- **Description**: 특정 책 정보의 제목을 수정합니다.
- **Method**: `PATCH`
- **Endpoint**: `/books/{id}`
- **Request**:
    
    ```json
    {
      "title": "코난"
    }
    ```
    
- **Response**:
    - **200 OK**:
    
    ```json
    {
        "id": 1,
        "isbn": "9780060935467",
        "title": "book"
    }
    ```
    
    - **400 ERROR**:
    
    ```json
    {
        "error": "존재하지 않는 책입니다"
    }
    ```
    

### 4. **Delete Book**

- **Description**: 특정 책을 삭제합니다.
- **Method**: `DELETE`
- **Endpoint**: `/books/{id}`
- **Response**:
    - **200 OK**: No body
    - **400 ERROR**:
    
    ```json
    {
        "error": "존재하지 않는 책입니다"
    }
    ```
    

---

# 리뷰

### 1. **Get Reviews**

- **Description**: 특정 책에 대한 리뷰 목록을 조회합니다.
- **Method**: `GET`
- **Endpoint**: `/books/{bookId}/reviews`
- **Response**:
    
    ```json
    {
        "reviews": [
            {
                "id": 1,
                "rating": 5,
                "content": "Amazing book! A must-read for everyone.",
                "updatedAt": "2024-10-09T18:41:49.47655"
            },
            {
                "id": 2,
                "rating": 4,
                "content": "Really enjoyed the depth of the characters and the storyline.",
                "updatedAt": "2024-10-09T18:41:49.47655"
            }
        ],
        "averageRating": 3.0
    }
    ```
    

### 2. **Create Review**

- **Description**: 책에 대한 리뷰를 등록합니다.
- **Method**: `POST`
- **Endpoint**: `/books/{bookId}/reviews`
- **Request**:
    
    ```json
    {
        "rating": 1, // 0 ~ 5
        "content": "재밌어요!" // non-nullable
    }
    ```
    
- **Response**:
    
    ```json
    {
        "id": 1,
        "rating": 1,
        "content": "재밌어요!",
        "updatedAt": "2024-09-09 11:00:00"
    }
    ```
    

### 3. **Update Review**

- **Description**: 특정 리뷰를 수정합니다.
- **Method**: `PATCH`
- **Endpoint**: `/books/{bookId}/reviews/{reviewId}`
- **Request**:
    
    ```json
    {
    	"잼씀~"
    }
    ```
    
- **Response**:
    - **400 ERROR**:
        
        ```json
        {
            "error": "존재하지 않는 리뷰입니다"
        }
        ```
        

### 4. **Delete Review**

- **Description**: 특정 리뷰를 삭제합니다.
- **Method**: `DELETE`
- **Endpoint**: `/books/{bookId}/reviews/{reviewId}`
- **Response**:
    - **200 OK**: No body
    - **500 ERROR**:
    
    ```json
    {
        "error": "존재하지 않는 책입니다"
    }
    ```