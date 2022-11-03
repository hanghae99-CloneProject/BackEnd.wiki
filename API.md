## apis
| 멤버 | 게시글 | 댓글 | 게시글 좋아요 | 댓글 좋아요 | 마이페이지 |
| :--------: | :--------: | :--------: | :--------: | :--------: | :--------: |
| [member](#member) | [post](#post) | [comment](#comment) | [postLike](#postLike) | [postCommentLike](#postCommentLike) |[mypage](#mypage) |

---

## member
| Members | Descriptions |
|--|--|
| **POST** /api/member/signup | [회원가입](#회원가입-post-apimembersignup) | 
| **POST** /api/member/login | [로그인](#로그인-post-apimemberlogin) | 
| **POST** /api/member/reissue | [토큰 재발급](#로그아웃-post-apiauthmemberreissue) | 
| **POST** /api/auth/member/logout | [로그아웃](#로그아웃-post-apiauthmemberlogout) | 


## post
| Posts | Descriptions |
|--|--|
| **GET** /api/post | [전체 게시글 조회](#전체글조회-get-apipost) | 
| **GET** /api/post/{id} | [상세 게시글 조회](#상세글조회-get-apipostid) | 
| **POST** /api/auth/post | [게시글 작성](#전체글작성-post-apiauthpost) | 
| **PUT** /api/auth/post/{id} | [게시글 수정](#전체글수정-put-apiauthpostid) | 
| **DELETE** /api/auth/post/{id} | [게시글 삭제](#전체글삭제-delete-apiauthpostid) | 

---
## Comment 
| Posts | Descriptions |
|--|--|
| **POST** /api/auth/comment | [댓글 등록](#댓글등록-post-apiauthcomment) | 
| **POST** /api/auth/comment/{comment_id} | [대댓글 등록](#상세글조회-get-apiauthcommentcommentid) | 
| **DELETE** /api/auth/comment/{comment_id} | [댓글 삭제](#전체글작성-post-apiauthcommentcommentid) | 
| **PUT** /api/auth/comment/{comment_id} | [댓글 수정](#전체글수정-put-apiauthcommentcommentid) | 
| **GET** /api/comment/{post_id} | [댓글 조회](#전체글삭제-delete-apicommentpostid) | 

## like
| Posts | Descriptions |
|--|--|
| **POST** /api/auth/post/like | [게시글 좋아요 등록](#전체글수정-put-apiauthcommentcommentid) | 
| **POST** /api/auth/postComment/like | [댓글 좋아요 등록](#전체글수정-put-apiauthcommentcommentid) | 

## mypage
| Posts | Descriptions |
|--|--|
| **GET** /api/auth/mypage | [마이페이지](#마이페이지-get-apiauthcommentcommentid) | 

## imageUpload
| Posts | Descriptions |
|--|--|
| **POST** /api/auth/image | [이미지업로드](#이미지업로드-get-apiauthcommentcommentid) | 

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
