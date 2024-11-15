# 로그인

- **Description**: 사용자를 Google 로그인 페이지로 리다이렉트합니다.
- **Method**: `GET`
- **Endpoint**: `/login`
- **Response**: 
  - **Success**: 사용자가 성공적으로 로그인하면, https://book-rating-frontend.vercel.app/loginSuccess로 리다이렉트됩니다.
  - **Fail**: 로그인에 실패하면, https://book-rating-frontend.vercel.app/loginSuccess?error=true로 리다이렉트됩니다.

# 로그아웃

- **Description**: 사용자가 로그아웃을 요청하면 `JWT`토큰을 삭제합니다.
- **Method**: `GET`
- **Endpoint**: `/logout`
- **Response**: 
  - **200 OK**
  

# 유저 정보

### 1. Get UserInfo
- **Description**: 로그인된 유저의 정보를 받아옵니다.
- **Method**: `POST`
- **Endpoint**: `/loginInfo`
- **Response**:
  ```json
    {
       "id": null,
       "providerId": "구글 고유 ID",
       "email": "구글 이메일",
       "avatar": "이미지 URL"
     }
  ```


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

- **Description**: 모든 책의 목록을 조회합니다. 페이징 처리가 되어 있어, 특정 페이지의 데이터를 가져올 수 있습니다.
- **Method**: `GET`
- **Endpoint**: `/books?page={page}`
   - `page`는 조회할 페이지 번호입니다.
   - 기본값은 1이고, 한 페이지당 10개의 데이터가 조회됩니다.
 
- **Response**:
  
    ```json
    [
        {
           "id": 1,
           "isbn": "1010",
           "title": "세일러문",
           "tagIds": null,
           "tags": [
               {
                   "id": 1,
                   "name": "Classic"
               },
               {
                   "id": 2,
                   "name": "Dystopian"
               }
           ],
           "bookCoverUrl": "asdfdefe"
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
      "tagIds": [3, 8],
      "bookCoverUrl": "bookurl"
    }
    ```
    
- **Response**:
    - **201 OK**:
    
    ```json
    {
        {
           "id": 22,
           "isbn": "10101011",
           "title": "book1",
           "average": 0.0,
           "bookCoverUrl": "bookurl",
           "tags": [
               {
                   "id": 3,
                   "name": "Romance"
               },
               {
                   "id": 8,
                   "name": "British"
               }
           ]
       }    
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
    

# 리뷰

### 1. **Get Reviews**

- **Description**: 특정 책에 대한 리뷰 목록을 조회합니다.
- **Method**: `GET`
- **Endpoint**: `/books/{bookId}/reviews?page={page}`
  - `page`는 조회할 페이지 번호입니다.
  - 기본값은 1이고, 한 페이지당 10개의 데이터가 최신순(내림차순)으로 조회됩니다.
  
- **Response**:
    
    ```json
    {
        "reviews": [
            {
                "id": 5,
                "rating": 5,
                "content": "Amazing book! A must-read for everyone.",
                "updatedAt": "2024-10-09T18:41:49.47655"
                "userId": 2,
                "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocIKKLUq7hj4FYALKlcvrzrA5UkfQZTfQow271Wgq6paIhVAVSRu=s96-c"
            },
            {
                "id": 4,
                "rating": 4,
                "content": "Really enjoyed the depth of the characters and the storyline.",
                "updatedAt": "2024-10-09T18:41:49.47655"
                "userId": 3,
                "userAvatar": "https://lh3.googleusercontent.com/a/ACg8ocIKKLUq7hj4FYALKlcvrzrA5UkfQZTfQow271Wgq6paIhVAVSRu=s96-c"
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