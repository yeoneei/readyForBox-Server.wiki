## 유유 정보 조회
| 메소드 | 경로                        | 짧은 설명             |
| ------ | --------------------------- | --------------------- |
| GET   | /api/user | 유저 정보 조회 |


### 요청 헤더

```
Content-Type: application/json
token: '로그인 JWT 값'
```
(로그인 JWT 값에 user_id, email, name이 들어있음.)

### 요청 바디
```json
{
}
```


### 응답 바디

#### 유저 정보 조회 성공
```json
{
    "status": 200,
    "success": true,
    "message": "데이터 조회 성공",
    "data": {
        "user_id": "2"
        "name": "박재성"
        "email": "qkrwotjd1445@naver.com"
        "phone": 01051984332
        "address": "인천광역시 남구 용현동 66-29 패밀리고시원 202호"
        "birth": "941011"
        "gender": 1
    }
}

```
#### 유저 정보 조회 실패
```json
{
    "status": 400,
    "success": false,
    "message": "유저 정보 조회 실패"
}
```
#### 존재하지 않는 리뷰에 댓글 작성

```json
{
    "status": 404,
    "message": "리뷰를 찾을 수 없습니다",
    "data": null
}
```

#### 인증 실패

```json
{
    "status": 401,
    "message": "인증 실패",
    "data": null
}
```
#### DB 에러
```json
{
    "status": 600,
    "message": "데이터베이스 에러",
    "data": null
}
```
#### INTERNAL SERVER ERROR
```json
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```