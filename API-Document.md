## GAMETO API Document

<details>
<summary>회원 관련</summary>
 
### 회원 가입

```json
POST http://{ngrok임시주소}/api/members/signup

request
{
	"identifier" : "아이디", // 아이디는 한글, 특수문자가 포함될 수 없으며, 4 ~ 16자 까지만 입력이 가능
	"password" : "password11!!" // 패스워드는 영어, 숫자, 특수문자를 하나 씩 포함해야 하며, 8 ~ 20자 까지만 입력이 가능
	"nickname" : "닉네임이올시다" // 닉네임은 특수문자가 포함될 수 없으며, 2 ~ 8자 까지만 입력이 가능
}

response
{
    "data": {
        "id": 1,
        "identifier": "아이디입니다",
        "password": "{bcrypt}$2a$10$PbgOaYx82ef9CvtKj7zmfedKOibI0SrggvHVTEMSJqymorFklNB96",
        "nickname": "닉네임이올시다",
        "createdAt": "2023-01-14T16:48:00.6999186",
        "modifiedAt": "2023-01-14T16:48:00.6999186"
    }
}
```

## 회원 삭제

```json
DELETE http://{ngrok임시주소}/api/members/{member-id}

response

204 NO_CONTENT // 삭제 시 해당 회원의 팔로우, 좋아요, 차단 리스트도 같이 삭제 됩니다.
```

### 로그인

```json
POST http://{ngrok임시주소}/api/members/login

request
{
	"identifier" : "아이디", // 아이디는 한글, 특수문자가 포함될 수 없으며, 4 ~ 16자 까지만 입력이 가능
	"password" : "password11!!" // 패스워드는 영어, 숫자, 특수문자를 하나 씩 포함해야 하며, 8 ~ 20자 까지만 입력이 가능
}

response

{
    "data": {
        "id": 1,
        "identifier": "아이디",
        "nickname": "탑은내것이다",
        "createdAt": "2023-01-18T17:50:25.720501"
    }
}
```

### 로그아웃

```json
POST http://{ngrok임시주소}/api/members/logout

response

Logout Successful!
```

### 프로필 수정

```json
PATCH http://{ngrok임시주소}/api/members/{member-id}

request(form-data)

data(Content Type : application/json)
{
    "nickname" : "수정했습니다", // 닉네임은 특수문자가 포함될 수 없으며, 2 ~ 8자 까지만 입력이 가능
    "introduction" : "수정한소개문입니다", // 디폴트 값으로 "소개문을 작성해주세요"가 적혀있습니다.
    "games" : ["리그 오브 레전드"] // 무조건 한글타이틀이여야하고, 띄어쓰기에 유의해주세요
}

image
"바다거북이.jpg"

response
{
    "data": {
        "id": 1,
        "identifier": "아이디",
        "nickname": "수정했습니다",
        "profileImage": image가 저장된 url, // 수정할 때 안주면 null로 찍힙니다.
        "followerCount": 0,
        "followingCount": 0,
        "followStatus": false,
        "likeCount": 0,
        "likeStatus": false,
        "blockStatus": false,
        "introduction": "수정한소개문입니다",
        "games": [
            {
                "id": 1,
                "korTitle": "리그 오브 레전드",
                "engTitle": "League of Legends"
            }
        ],
        "createdAt": "2023-01-18T17:50:25.666894",
        "modifiedAt": "2023-01-18T17:51:20.0068203"
    }
}
```

### 프로필 조회

```json
GET http://{ngrok임시주소}/api/members/{member-id}

// 해당 get요청을 보낸 회원의 토큰을 넘겨주셔야 합니다!

response
{
    "data": {
        "id": 1,
        "identifier": "아이디",
        "nickname": "수정했습니다",
        "profileImage": image가 저장된 url,
        "followerCount": 1,   // 2번이 1번 회원을 팔로우 했습니다.
        "followingCount": 0,
        "followStatus": true, // 현재 2번 회원이 1번 회원을 조회했습니다. -> true!
        "likeCount": 1,       // 좋아요나 차단도 동일합니다.
        "likeStatus": true,
        "blockStatus": false,
        "introduction": "수정한소개문입니다",
        "games": [
            {
                "id": 1,
                "korTitle": "리그 오브 레전드",
                "engTitle": "League of Legends"
            }
        ],
        "createdAt": "2023-01-18T17:50:25.666894",
        "modifiedAt": "2023-01-18T17:53:14.696595"
    }
}
```

### 프로필 조회 시 해당 회원이 작성한 스토리, 게시글

```json
GET http://{ngrok임시주소}/api/members/{member-id}/boards // 스토리 조회

response

{
    "data": [
        {
            "memberId": 1,
            "identifier": "아이디",
		        "nickname": "수정했습니다",
		        "profileImage": image가 저장된 url,
            "id": 3,
            "content": "글이자나",
            "uploadFileName": 파일이 저장된 url,
            "contentType": "image/jpeg",
            "commentCount": 0,
            "likeCount": 0,
            "likeStatus": false,
            "createdAt": "2023-01-18T17:56:26.950529",
            "modifiedAt": "2023-01-18T17:56:26.951529",
            "comments": []
        },
        {
            "memberId": 1,
            "identifier": "아이디",
		        "nickname": "수정했습니다",
		        "profileImage": image가 저장된 url,
            "id": 2,
            "content": "글이자나",
            "uploadFileName": 파일이 저장된 url,
            "contentType": "image/jpeg",
            "commentCount": 0,
            "likeCount": 0,
            "likeStatus": false,
            "createdAt": "2023-01-18T17:56:26.370421",
            "modifiedAt": "2023-01-18T17:56:26.371432",
            "comments": []
        },
        {
            "memberId": 1,
            "identifier": "아이디",
		        "nickname": "수정했습니다",
		        "profileImage": image가 저장된 url,
            "id": 1,
            "content": "글이자나",
            "uploadFileName": 파일이 저장된 url,
            "contentType": "image/jpeg",
            "commentCount": 0,
            "likeCount": 0,
            "likeStatus": false,
            "createdAt": "2023-01-18T17:56:25.760326",
            "modifiedAt": "2023-01-18T17:56:25.771107",
            "comments": []
        }
    ],
    "pageInfo": {
        "page": 1,
        "size": 8,
        "totalElements": 3,
        "totalPages": 1
    }
}

--------------------------------------------

GET http://{ngrok임시주소}/api/members/{member-id}/matches // 게시글 조회

response

{
    "data": [
        {
            "memberId": 1,
            "identifier": "아이디",
		        "nickname": "수정했습니다",
		        "profileImage": image가 저장된 url,
            "memberLikeCount": 1,
            "id": 3,
            "title": "글",
            "content": "글 입니다.",
            "game": {
                "id": 1,
                "korTitle": "리그 오브 레전드",
                "engTitle": "League of Legends"
            },
            "team": 2,
            "tags": [],
            "createdAt": "2023-01-18T17:56:18.699336",
            "modifiedAt": "2023-01-18T17:56:18.699336"
        },
        {
            "memberId": 1,
            "identifier": "아이디",
		        "nickname": "수정했습니다",
		        "profileImage": image가 저장된 url,
            "memberLikeCount": 1,
            "id": 2,
            "title": "글",
            "content": "글 입니다.",
            "game": {
                "id": 1,
                "korTitle": "리그 오브 레전드",
                "engTitle": "League of Legends"
            },
            "team": 2,
            "tags": [],
            "createdAt": "2023-01-18T17:56:17.98101",
            "modifiedAt": "2023-01-18T17:56:17.98101"
        },
        {
            "memberId": 1,
            "identifier": "아이디",
		        "nickname": "수정했습니다",
		        "profileImage": image가 저장된 url,
            "memberLikeCount": 1,
            "id": 1,
            "title": "글",
            "content": "글 입니다.",
            "game": {
                "id": 1,
                "korTitle": "리그 오브 레전드",
                "engTitle": "League of Legends"
            },
            "team": 2,
            "tags": [],
            "createdAt": "2023-01-18T17:56:17.262933",
            "modifiedAt": "2023-01-18T17:56:17.262933"
        }
    ],
    "pageInfo": {
        "page": 1,
        "size": 8,
        "totalElements": 3,
        "totalPages": 1
    }
}
```

### 팔로우

```json
POST http://{ngrok임시주소}/api/members/{member-id}/follows

response

"팔로우가 완료되었습니다" // 팔로우 했을 때

--------------------------------------------

"팔로우가 취소되었습니다" // 팔로우를 취소 했을 때
```

### 좋아요

```json
POST http://{ngrok임시주소}/api/members/{member-id}/likes

response

"좋아요가 완료되었습니다" // 좋아요 했을 때

--------------------------------------------

"좋아요가 취소되었습니다" // 좋아요를 취소 했을 때
```

### 차단

```json
POST http://{ngrok임시주소}/api/members/{member-id}/blocks

"해당 유저를 차단하셨습니다. 팔로우와 좋아요가 취소됩니다." // 차단 했을 때

--------------------------------------------

"해당 유저 차단을 취소하셨습니다." // 차단 취소 했을 때
```

### 차단 목록

```json
GET http://{ngrok임시주소}/api/members/{member-id}/blocks

response
{
    "data": [
        {
            "id": 2,
            "identifier": "아이디2",
            "nickname": "두번째회원입니다",
            "profileImage": image가 저장된 url
        },
        {
            "id": 3,
            "identifier": "아이디3",
            "nickname": "세번째회원입니다",
            "profileImage": image가 저장된 url
        }
    ]
}
```

</details>

<details>
<summary>스토리 관련</summary>

### 스토리 작성

```json
Post http://{ngrok 임시 주소}/api/boards

request

data(Content Type : application/json)
{
    "content" : "오늘 펜타킬함ㅋ
}

image
"img.jpg"

response
{
    "data": {
        "memberId": 1,
        "identifier": "showmethy123",
        "nickname": "memberB",
				"profileImage": null,
        "id": 6,
        "content": "오늘 펜타킬함ㅋ",
        "uploadFileName": "https://gameto.s3.ap-northeast-2.amazonaws.com/StoryFiles/e5718888-6676-4a06-a337-548af757380c.gif",
        "commentCount": 2,
        "likeCount": 0,
        "likeStatus": false,
        "createdAt": "2023-01-17T00:10:18.918433",
        "modifiedAt": "2023-01-17T00:10:18.92043",
        "comments": [
            {
                "memberId": 1,
                "identifier": "showmethy123",
                "nickname": "memberB",
                "profileImage": null,
                "userBoardId": 6,
                "id": 11,
                "content": "우와 지린다",
                "likeCount": 0,
                "createdAt": "2023-01-17T00:10:34.922579",
                "modifiedAt": "2023-01-17T00:10:34.922579"
            },
            {
                "memberId": 1,
                "identifier": "showmethy123",
                "nickname": "memberB",
                "profileImage": null,
                "userBoardId": 6,
                "id": 12,
                "content": "별거 없네 ㅋ",
                "likeCount": 0,
                "createdAt": "2023-01-17T00:10:41.346654",
                "modifiedAt": "2023-01-17T00:10:41.346654"
            }
        ]
    }
}
```

### 스토리 수정

```json
PATCH http://{ngrok 임시 주소}/api/boards/{board-id}

request
{
    "content": "오늘 펜타킬함 ㅎㅎ"
}

response
{
    "data": {
        "memberId": 1,
        "identifier": "showmethy123",
        "nickname": "memberB",
        "profileImage": null,
        "id": 6,
        "content": "오늘펜타킬함 ㅎㅎ",
        "uploadFileName": "https://gameto.s3.ap-northeast-2.amazonaws.com/StoryFiles/e5718888-6676-4a06-a337-548af757380c.gif",
        "commentCount": 3,
        "likeCount": 0,
        "createdAt": "2023-01-17T00:10:18.918433",
        "modifiedAt": "2023-01-17T00:12:32.2909435",
        "comments": [
            {
                "memberId": 1,
                "identifier": "showmethy123",
                "nickname": "memberB",
                "profileImage": null,
                "userBoardId": 6,
                "id": 11,
                "content": "우와 지린다",
                "likeCount": 0,
                "createdAt": "2023-01-17T00:10:34.922579",
                "modifiedAt": "2023-01-17T00:10:34.922579"
            },
            {
                "memberId": 1,
                "identifier": "showmethy123",
                "nickname": "memberB",
                "profileImage": null,
                "userBoardId": 6,
                "id": 12,
                "content": "별거 없네 ㅋ",
                "likeCount": 0,
                "createdAt": "2023-01-17T00:10:41.346654",
                "modifiedAt": "2023-01-17T00:10:41.346654"
            },
            {
                "memberId": 1,
                "identifier": "showmethy123",
                "nickname": "memberB",
                "profileImage": null,
                "userBoardId": 6,
                "id": 13,
                "content": "이건 나도 할듯",
                "likeCount": 0,
                "createdAt": "2023-01-17T00:11:46.490341",
                "modifiedAt": "2023-01-17T00:11:46.490341"
            }
        ]
    }
}
```

### 스토리 단일 조회

```json
GET http://{ngork 임시 주소}/api/boards/{board-id}

response
{
    "data": {
        "memberId": 3,
        "identifier": "apeach",
        "nickname": "복숭아대가리",
        "profileImage": "https://gameto.s3.ap-northeast-2.amazonaws.com/ProfileImages/153d447d-798f-4489-8d3a-20f19d489587.gif",
        "id": 177,
        "content": "대경님 너무 재밌어요 만들어주셔서 감사해요",
        "uploadFileName": null,
        "contentType": null,
        "commentCount": 0,
        "likeCount": 0,
        "likeStatus": false,
        "createdAt": "2023-01-19T13:57:06.624128",
        "modifiedAt": "2023-01-19T13:57:06.626756",
        "comments": []
    }
}
```

### 스토리 전체 조회( + 검색)

```json
GET http://{ngork 임시 주소}/api/boards?keyword={검색어}&page={페이지 숫자}
(한 페이지당 게시물 8개)

query parameter
1. 검색어 : keyword (String)
2. 현재 페이지 : page (int) (없는 경우 기본 값으로 page = 1)

response

{
    "data": [
        {
            "memberId": 2,
            "identifier": "ands09277",
            "nickname": "memberA",
            "profileImage": null,
            "id": 2,
            "content": "메세지테스트",
            "uploadFileName": null,
            "contentType": null,
            "commentCount": 0,
            "likeCount": 0,
            "likeStatus": false,
            "createdAt": "2023-01-20T18:33:06.048418",
            "modifiedAt": "2023-01-20T18:33:06.051938",
            "comments": []
        },
        {
            "memberId": 2,
            "identifier": "ands09277",
            "nickname": "memberA",
            "profileImage": null,
            "id": 1,
            "content": "메세지테스트",
            "uploadFileName": null,
            "contentType": null,
            "commentCount": 2,
            "likeCount": 0,
            "likeStatus": false,
            "createdAt": "2023-01-20T18:33:03.661763",
            "modifiedAt": "2023-01-20T18:33:03.669762",
            "comments": [
                {
                    "memberId": 1,
                    "identifier": "ands0927",
                    "nickname": "memberA",
                    "profileImage": null,
                    "userBoardId": 1,
                    "id": 1,
                    "content": "올ㅋ",
                    "likeCount": 0,
                    "likeStatus": false,
                    "createdAt": "2023-01-20T18:42:06.046628",
                    "modifiedAt": "2023-01-20T18:42:06.046628"
                },
                {
                    "memberId": 1,
                    "identifier": "ands0927",
                    "nickname": "memberA",
                    "profileImage": null,
                    "userBoardId": 1,
                    "id": 2,
                    "content": "올ㅋ",
                    "likeCount": 0,
                    "likeStatus": false,
                    "createdAt": "2023-01-20T18:42:07.048663",
                    "modifiedAt": "2023-01-20T18:42:07.048663"
                }
            ]
        }
    ],
    "pageInfo": {
        "page": 2,
        "size": 8,
        "totalElements": 10,
        "totalPages": 2
    }
}
```

### 스토리 조회 / 팔로우

```json
GET http://{ngork 임시 주소}/api/boards/following?keyword={검색어}&page={페이지 숫자}
(한 페이지당 게시물 8개)

query parameter
1. 검색어 : keyword (String)
2. 현재 페이지 : page (int) (없는 경우 기본 값으로 page = 1)

response
{
    "data": [
        {
            "memberId": 33,
            "identifier": "ands0927777",
            "nickname": "memberD",
            "profileImage": null,
            "id": 71,
            "content": "야호 ",
            "uploadFileName": null,
            "contentType": null,
            "commentCount": 2,
            "likeCount": 0,
            "likeStatus": false,
            "createdAt": "2023-01-25T16:14:32.322952",
            "modifiedAt": "2023-01-25T16:14:32.324955",
            "comments": [
                {
                    "memberId": 1,
                    "identifier": "ands0927",
                    "nickname": "memberA",
                    "profileImage": null,
                    "userBoardId": 71,
                    "id": 35,
                    "content": "올ㅋ",
                    "likeCount": 0,
                    "likeStatus": false,
                    "createdAt": "2023-01-25T16:36:47.066189",
                    "modifiedAt": "2023-01-25T16:36:47.066189"
                },
                {
                    "memberId": 1,
                    "identifier": "ands0927",
                    "nickname": "memberA",
                    "profileImage": null,
                    "userBoardId": 71,
                    "id": 36,
                    "content": "올ㅋ",
                    "likeCount": 0,
                    "likeStatus": false,
                    "createdAt": "2023-01-25T16:36:47.756201",
                    "modifiedAt": "2023-01-25T16:36:47.756201"
                }
            ]
        },
        {
            "memberId": 33,
            "identifier": "ands0927777",
            "nickname": "memberD",
            "profileImage": null,
            "id": 70,
            "content": "야호 ",
            "uploadFileName": null,
            "contentType": null,
            "commentCount": 0,
            "likeCount": 0,
            "likeStatus": false,
            "createdAt": "2023-01-25T16:14:31.624006",
            "modifiedAt": "2023-01-25T16:14:31.625004",
            "comments": []
        },
        {
            "memberId": 33,
            "identifier": "ands0927777",
            "nickname": "memberD",
            "profileImage": null,
            "id": 69,
            "content": "야호 ",
            "uploadFileName": null,
            "contentType": null,
            "commentCount": 0,
            "likeCount": 0,
            "likeStatus": false,
            "createdAt": "2023-01-25T16:14:29.44374",
            "modifiedAt": "2023-01-25T16:14:29.444739",
            "comments": []
        }
    ],
    "pageInfo": {
        "page": 1,
        "size": 8,
        "totalElements": 3,
        "totalPages": 1
    }
}
```

### 스토리 삭제

```json
DELETE http://{ngork 임시 주소}/api/boards/{board-id}

response
NO CONTENT
```

## 스토리 좋아요

```json
POST http://{ngork 임시 주소}/api/boards/{board-id}/likes

빈 객체 요청 ex) {}

response
true / false  //true = 좋아요 //false = 좋아요 취소
```

## 스토리 댓글

### 댓글 등록

```json
POST http://{ngork 임시 주소}/api/boards/{board-id}/comments

{
    "content": "올ㅋ"
}

response
{
    "data": {
        "memberId": 1,
        "identifier": "ands0927",
        "nickname": "memberA",
        "profileImage": null,
        "userBoardId": 1,
        "id": 3,
        "content": "올ㅋ",
        "likeCount": 0,
        "likeStatus": false,
        "createdAt": "2023-01-20T18:51:05.0640655",
        "modifiedAt": "2023-01-20T18:51:05.0640655"
    }
}
```

### 댓글 수정

```json
PATCH http://{ngork 임시 주소}/api/boards/comments/{comment-id}

request
{
    "content": "저녁 추천좀"
}

response
{
    "data": {
        "memberId": 1,
        "identifier": "showmethy123",
        "nickname": "memberB",
        "profileImage": null,
        "userBoardId": 7,
        "id": 14,
        "content": "저녁 추천 좀",
        "likeCount": 0,
				"likeStatus": false,
        "createdAt": "2023-01-17T00:23:16.063303",
        "modifiedAt": "2023-01-17T00:24:59.3481267"
    }
}
```

### 댓글 단일 조회

```json
GET http://{ngork 임시 주소}/api/boards/comments/{comment-id}

response
{
    "data": {
        "memberId": 1,
        "identifier": "ands0927",
        "nickname": "memberA",
        "profileImage": null,
        "userBoardId": 1,
        "id": 3,
        "content": "올ㅋ",
        "likeCount": 0,
        "likeStatus": false,
        "createdAt": "2023-01-20T18:51:05.0640655",
        "modifiedAt": "2023-01-20T18:51:05.0640655"
    }
}
```

### 댓글 전체 조회

```json
GET http://{ngork 임시 주소}/api/boards/{board-id}/comments
좋아요가 많은 순서대로

reponse
{
    "data": [
        {
            "memberId": 1,
            "identifier": "ands0927",
            "nickname": "memberA",
            "profileImage": null,
            "userBoardId": 1,
            "id": 1,
            "content": "올ㅋ",
            "likeCount": 0,
            "likeStatus": false,
            "createdAt": "2023-01-20T18:42:06.046628",
            "modifiedAt": "2023-01-20T18:42:06.046628"
        },
        {
            "memberId": 1,
            "identifier": "ands0927",
            "nickname": "memberA",
            "profileImage": null,
            "userBoardId": 1,
            "id": 2,
            "content": "올ㅋ",
            "likeCount": 0,
            "likeStatus": false,
            "createdAt": "2023-01-20T18:42:07.048663",
            "modifiedAt": "2023-01-20T18:42:07.048663"
        },
        {
            "memberId": 1,
            "identifier": "ands0927",
            "nickname": "memberA",
            "profileImage": null,
            "userBoardId": 1,
            "id": 3,
            "content": "올ㅋ",
            "likeCount": 0,
            "likeStatus": false,
            "createdAt": "2023-01-20T18:51:05.064066",
            "modifiedAt": "2023-01-20T18:51:05.064066"
        },
        {
            "memberId": 1,
            "identifier": "ands0927",
            "nickname": "memberA",
            "profileImage": null,
            "userBoardId": 1,
            "id": 4,
            "content": "올ㅋ",
            "likeCount": 0,
            "likeStatus": false,
            "createdAt": "2023-01-20T18:52:16.318659",
            "modifiedAt": "2023-01-20T18:52:16.318659"
        }
    ],
    "pageInfo": {
        "page": 1,
        "size": 15,
        "totalElements": 4,
        "totalPages": 1
    }
}
```

### 댓글 삭제

```json
DELETE http://{ngork 임시 주소}/api/boards/comments/{comment-id}

response
NO CONTENT
```

### 댓글 좋아요

```json
POST http://{ngork 임시 주소}/api/boards/comments/{comment-id}/likes

빈 객체 넣어서 요청 ex) {}
reponse
true / false   //true = 좋아요  //false = 좋아요 취소
```
</details>

<details>
<summary>매칭하기 관련</summary>
 
## 매칭하기 작성

```json
POST http://{ngrok 임시 주소}/api/matches

request

{
    "title" : "자유랭크 탑 놀아요", // 제목
    "content" : "골드 오른 장인 대기중", // 내용
    "game" : "리그 오브 레전드", // 같이 할 게임
    "team" : 1, // 모집 인원 수
    "tags" : [
        "#즐겜환영", "#욕은싫어요", "#든든한국밥챔" // 태그
    ]
}

response
{
    "data": {
        "memberId": 1,
        "identifier": "deekayshin",
        "nickname": "디케이",
				"memberLikeCount" : 0,
				"profileImage" : "https://gameto.s3.ap-northeast-2.amazonaws.com/ProfileImages/cb63c08e-494c-4da7-84f0-905920acc903.png",
        "id": 1,
        "title": "자유랭크 탑 놀아요",
        "content": "골드 오른 장인 대기중",
        "game": {
            "id": 1,
            "korTitle": "리그 오브 레전드",
            "engTitle": "League of Legends"
        },
        "team": 1,
        "tags": [
            "#즐겜환영",
            "#욕은싫어요",
            "#든든한국밥챔"
        ],
        "createdAt": "2023-01-15T13:49:36.0957111",
        "modifiedAt": "2023-01-15T13:49:36.0957111"
    }
}
```

## 매칭하기 수정

```json
PATCH http://{ngrok 임시 주소}/api/matches/{match-id}

request // 수정할 항목들만 body에 담아서 보내면 됩니다.

{
    "title" : "자유랭크 탑 놀아요",
    "content" : "골드 리븐 장인 대기중",
    "game" : "리그 오브 레전드",
    "team" : 1,
    "tags" : [
        "#사실리븐장인", "#부러진검", "#큐큐큐"
    ]
}

response
{
    "data": {
        "memberId": 1,
        "identifier": "deekayshin",
        "nickname": "디케이",
				"memberLikeCount" : 0,
				"profileImage" : "https://gameto.s3.ap-northeast-2.amazonaws.com/ProfileImages/cb63c08e-494c-4da7-84f0-905920acc903.png",
        "id": 1,
        "title": "자유랭크 탑 놀아요",
        "content": "골드 리븐 장인 대기중",
        "game": {
            "id": 1,
            "korTitle": "리그 오브 레전드",
            "engTitle": "League of Legends"
        },
        "team": 1,
        "tags": [
            "#사실리븐장인",
            "#부러진검",
            "#큐큐큐"
        ],
        "createdAt": "2023-01-15T13:49:36.095711",
        "modifiedAt": "2023-01-15T13:57:22.1804798"
    }
}
```

## 매칭하기 단일 조회

```json
GET http://{ngrok 임시 주소}/api/matches/{match-id}

response
{
    "data": {
        "memberId": 1,
        "identifier": "deekayshin",
        "nickname": "디케이",
				"memberLikeCount" : 0,
				"profileImage": "https://gameto.s3.ap-northeast-2.amazonaws.com/ProfileImages/cb63c08e-494c-4da7-84f0-905920acc903.png",
        "id": 1,
        "title": "자유랭크 탑 놀아요",
        "content": "골드 리븐 장인 대기중",
        "game": {
            "id": 1,
            "korTitle": "리그 오브 레전드",
            "engTitle": "League of Legends"
        },
        "team": 1,
        "tags": [
            "#사실리븐장인",
            "#부러진검",
            "#큐큐큐"
        ],
        "createdAt": "2023-01-15T13:49:36.095711",
        "modifiedAt": "2023-01-15T13:57:22.18048"
    }
}
```

## 매칭하기 복수 조회

```json
GET http://{ngrok 임시 주소}/api/matches?page=1

query parameter
1. 현재 페이지 : page (int) (없는 경우 기본 값으로 page = 1)

response
{
    "data": [
        {
            "memberId": 1,
            "identifier": "deekayshin",
            "nickname": "디케이",
						"memberLikeCount" : 0,
						"profileImage": "https://gameto.s3.ap-northeast-2.amazonaws.com/ProfileImages/cb63c08e-494c-4da7-84f0-905920acc903.png",
            "id": 8,
            "title": "자유랭크 탑 놀아요",
            "content": "골드 오른 장인 대기중",
            "game": {
                "id": 1,
                "korTitle": "리그 오브 레전드",
                "engTitle": "League of Legends"
            },
            "team": 1,
            "tags": [
                "#즐겜환영",
                "#욕은싫어요",
                "#든든한국밥챔"
            ],
            "createdAt": "2023-01-15T14:00:06.528243",
            "modifiedAt": "2023-01-15T14:00:06.528243"
        },
        {
            "memberId": 1,
            "identifier": "deekayshin",
            "nickname": "디케이",
						"memberLikeCount" : 0,
						"profileImage": "https://gameto.s3.ap-northeast-2.amazonaws.com/ProfileImages/cb63c08e-494c-4da7-84f0-905920acc903.png",
            "id": 7,
            "title": "자유랭크 탑 놀아요",
            "content": "골드 오른 장인 대기중",
            "game": {
                "id": 1,
                "korTitle": "리그 오브 레전드",
                "engTitle": "League of Legends"
            },
            "team": 1,
            "tags": [
                "#즐겜환영",
                "#욕은싫어요",
                "#든든한국밥챔"
            ],
            "createdAt": "2023-01-15T14:00:05.929244",
            "modifiedAt": "2023-01-15T14:00:05.929244"
        },
        {
            "memberId": 1,
            "identifier": "deekayshin",
            "nickname": "디케이",
						"memberLikeCount" : 0,
						"profileImage": "https://gameto.s3.ap-northeast-2.amazonaws.com/ProfileImages/cb63c08e-494c-4da7-84f0-905920acc903.png",
            "id": 6,
            "title": "자유랭크 탑 놀아요",
            "content": "골드 오른 장인 대기중",
            "game": {
                "id": 1,
                "korTitle": "리그 오브 레전드",
                "engTitle": "League of Legends"
            },
            "team": 1,
            "tags": [
                "#즐겜환영",
                "#욕은싫어요",
                "#든든한국밥챔"
            ],
            "createdAt": "2023-01-15T14:00:05.36211",
            "modifiedAt": "2023-01-15T14:00:05.36211"
        },
        {
            "memberId": 1,
            "identifier": "deekayshin",
            "nickname": "디케이",
						"memberLikeCount" : 0,
						"profileImage": "https://gameto.s3.ap-northeast-2.amazonaws.com/ProfileImages/cb63c08e-494c-4da7-84f0-905920acc903.png",
            "id": 5,
            "title": "자유랭크 탑 놀아요",
            "content": "골드 오른 장인 대기중",
            "game": {
                "id": 1,
                "korTitle": "리그 오브 레전드",
                "engTitle": "League of Legends"
            },
            "team": 1,
            "tags": [
                "#즐겜환영",
                "#욕은싫어요",
                "#든든한국밥챔"
            ],
            "createdAt": "2023-01-15T14:00:03.661559",
            "modifiedAt": "2023-01-15T14:00:03.661559"
        },
        {
            "memberId": 1,
            "identifier": "deekayshin",
            "nickname": "디케이",
						"memberLikeCount" : 0,
						"profileImage": "https://gameto.s3.ap-northeast-2.amazonaws.com/ProfileImages/cb63c08e-494c-4da7-84f0-905920acc903.png",
            "id": 4,
            "title": "자유랭크 탑 놀아요",
            "content": "골드 오른 장인 대기중",
            "game": {
                "id": 1,
                "korTitle": "리그 오브 레전드",
                "engTitle": "League of Legends"
            },
            "team": 1,
            "tags": [
                "#즐겜환영",
                "#욕은싫어요",
                "#든든한국밥챔"
            ],
            "createdAt": "2023-01-15T14:00:02.93249",
            "modifiedAt": "2023-01-15T14:00:02.93249"
        },
        {
            "memberId": 1,
            "identifier": "deekayshin",
            "nickname": "디케이",
						"memberLikeCount" : 0,
						"profileImage": "https://gameto.s3.ap-northeast-2.amazonaws.com/ProfileImages/cb63c08e-494c-4da7-84f0-905920acc903.png",
            "id": 3,
            "title": "자유랭크 탑 놀아요",
            "content": "골드 오른 장인 대기중",
            "game": {
                "id": 1,
                "korTitle": "리그 오브 레전드",
                "engTitle": "League of Legends"
            },
            "team": 1,
            "tags": [
                "#즐겜환영",
                "#욕은싫어요",
                "#든든한국밥챔"
            ],
            "createdAt": "2023-01-15T14:00:01.908538",
            "modifiedAt": "2023-01-15T14:00:01.908538"
        },
        {
            "memberId": 1,
            "identifier": "deekayshin",
            "nickname": "디케이",
						"memberLikeCount" : 0,
						"profileImage": "https://gameto.s3.ap-northeast-2.amazonaws.com/ProfileImages/cb63c08e-494c-4da7-84f0-905920acc903.png",
            "id": 2,
            "title": "자유랭크 탑 놀아요",
            "content": "골드 오른 장인 대기중",
            "game": {
                "id": 1,
                "korTitle": "리그 오브 레전드",
                "engTitle": "League of Legends"
            },
            "team": 1,
            "tags": [
                "#즐겜환영",
                "#욕은싫어요",
                "#든든한국밥챔"
            ],
            "createdAt": "2023-01-15T14:00:01.15719",
            "modifiedAt": "2023-01-15T14:00:01.15719"
        },
        {
            "memberId": 1,
            "identifier": "deekayshin",
            "nickname": "디케이",
						"memberLikeCount" : 0,
						"profileImage": "https://gameto.s3.ap-northeast-2.amazonaws.com/ProfileImages/cb63c08e-494c-4da7-84f0-905920acc903.png",
            "id": 1,
            "title": "자유랭크 탑 놀아요",
            "content": "골드 리븐 장인 대기중",
            "game": {
                "id": 1,
                "korTitle": "리그 오브 레전드",
                "engTitle": "League of Legends"
            },
            "team": 1,
            "tags": [
                "#사실리븐장인",
                "#부러진검",
                "#큐큐큐"
            ],
            "createdAt": "2023-01-15T13:49:36.095711",
            "modifiedAt": "2023-01-15T13:57:22.18048"
        }
    ],
    "pageInfo": {
        "page": 1,
        "size": 8,
        "totalElements": 8,
        "totalPages": 1
    }
}
```

## 매칭하기 검색

```json
GET http://{ngrok 임시 주소}/api/matches/?keyword=리븐&page=2

query parameter
1. 검색어 : keyword (String)
2. 현재 페이지 : page (int) (없는 경우 기본 값으로 page = 1)

response
{
    "data": [
        {
            "memberId": 1,
            "identifier": "deekayshin",
            "nickname": "디케이",
						"profileImage": "https://gameto.s3.ap-northeast-2.amazonaws.com/ProfileImages/cb63c08e-494c-4da7-84f0-905920acc903.png",
            "id": 1,
            "title": "자유랭크 탑 놀아요",
            "content": "골드 리븐 장인 대기중",
            "game": {
                "id": 1,
                "korTitle": "리그 오브 레전드",
                "engTitle": "League of Legends"
            },
            "team": 1,
            "tags": [
                "#사실리븐장인",
                "#부러진검",
                "#큐큐큐"
            ],
            "createdAt": "2023-01-15T13:49:36.095711",
            "modifiedAt": "2023-01-15T13:57:22.18048"
        }
    ],
    "pageInfo": {
        "page": 1,
        "size": 8,
        "totalElements": 1,
        "totalPages": 1
    }
}
```

## 매칭하기 삭제

```json
DELETE http://{ngork 임시 주소}/api/matches/{match-id}

response
204 NO CONTENT
```
</details>