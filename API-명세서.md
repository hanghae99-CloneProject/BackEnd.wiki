API 명세서
## api
| 멤버 | 포스트 | 마이페이지 | 검색 | 장바구니 | 카카오소셜로그인 |
| :--------: | :--------: | :--------: | :--------: |:--------: |:--------: |
| [member](#member) | [post](#post) |[mypage](#mypage) | [search](#search) | [collect](#collect) | [kakaoLogin](#kakaoLogin) |

---

## member
| Members | Descriptions |
|--|--|
| **POST** /bunjang/signup | [회원가입](#회원가입-bunjang-bunjangsignup) | 
| **POST** /bunjang/login  | [로그인](#로그인-bunjang-bunjanglogin) | 
| **POST** /bunjang/logout | [토큰 재발급](#로그아웃-bunjang-bunjanglogout) | 

## post
| Posts | Descriptions |
|--|--|
| **GET** /bunjang/posts/get | [전체 게시글 조회](#전체글조회-get-postsget)   | 
| **GET** /bunjang/posts/get/{postid} | [상세 게시글 조회](#상세글조회-get-bunjangpostspostid) | 
| **POST** /bunjang/posts | [게시글 작성](#전체글작성-post-bunjangposts)  | 
| **PUT** /bunjang/posts/{postid} | [게시글 수정](#전체글수정-put-bunjangposts) | 
| **DELETE** /bunjang/posts/{postid} | [게시글 삭제](#전체글삭제-delete-bunjangposts) | 

## mypage
| Posts | Descriptions |
|--|--|
| **GET** /bunjang/myposts | [마이페이지](#마이페이지-get-bungjangmyposts) | 

## imageUpload
| Posts | Descriptions |
|--|--|
| **POST** /bunjang/file | [이미지업로드](#이미지업로드-get-bunjangfile) | 

### 회원가입 POST /api/member/signup
- 프론트에서 이메일, 비밀번호, 이름을 보내줍니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| emailId | string | 유저가 사용할 이메일입니다.
| nickname | string | 유저의 닉네임 입니다.
| password | string | 유저가 사용할 비밀번호입니다.
| passwordConfirm | string | 유저의 사용할 비밀번호를 다시한번 입력 받습니다.


**Request**
```
{
  "emailId": "string",
  "nickname": "string",
  "password": "string",
  "passwordConfirm": "string"
}
```
**Response**
```
{
    "success": true,
    "data": {
        "id": 9,
        "nickname": "test5",
        "createdAt": "2022-10-27T04:04:23.824361179",
        "modifiedAt": "2022-10-27T04:04:23.824361179",
        "emailId": "test5@gmail.com"
    },
    "error": null
}
```


### 로그인 POST /api/member/login
- 프론트에서 이메일, 비밀번호를 보내줍니다.


**Request parameters**
| Parameter | Type | Description
|--|--|--
| emailId | string | 유저의 이메일입니다.
| password | string | 유저의 비밀번호입니다.

**Request**
```
{
  "emailId": "string",
  "password": "string"
}
```
**Response**
```
{
    "success": true,
    "data": {
        "id": 1,
        "nickname": "test",
        "createdAt": "2022-10-25T15:54:43.079153",
        "modifiedAt": "2022-10-25T15:54:43.079153",
        "emailId": "test@gmail.com"
    },
    "error": null
}
```
