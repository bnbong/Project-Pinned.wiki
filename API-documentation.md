모든 request, response form format은 JSON이다.

# User Application
## User Login
 > [POST] /user/login
 - request

```
{
    "email": string,
    "password": string,
}
```

 - response

```
 > 200 OK
{
    "token": string,
    "user": {
        "user_name": string,
        "email": string,
        "profile_image": Object[Image],
    }
}
```

## JWT Verify
 > [POST] /user/verify
 - request

```
{
    "token": string
}
```

 - response

```
 > 200 OK
{
    "token": string,
    "user": {
        "user_name": string,
        "email": string,
        "profile_image": Object[Image],
    }
}
```

## JWT Refresh
 > [POST] /user/refresh
 - request

```
{
    "token": string
}
```

 - response

```
 > 200 OK
{
    "token": string,
    "user": {
        "user_name": string,
        "email": string,
        "profile_image": Object[Image],
    }
}
```


## User Register
 > [POST] /user/register
 - request

```
{
    "user_name": string,
    "email": string,
    "password": string,
}
```

 - response

```
 > 201 OK
{
    "is_success": true,
    "detail": register success,
}
```

## Get User Profile

여기서 사용되는 user_id는 1, 2, 3... 씩 늘어나는 autoincrease 속성을 가진 컬럼이 아니라
as1qQWnD4lsAA 형식같이 uuid를 가지는 컬럼이다.

 > [GET] /user/{user_id}/profile
 - request

```
```

 - response

```
 > 200 OK
{
    "user_name": string,
    "profile_image": Object[Image],
    "followers": int,
    "followings": int,
}
```

## Edit User Profile
 > [PUT] /user/{user_id}/profile
 - request

```
* user verify required,
{
    "user_name": string,
    "profile_image": Object[Image],
}
```

 - response

```
 > 200 OK
{
    "is_success": true,
    "detail": profile edit success,
}
```

## User Delete
 > [DELETE] /user/{user_id}
 - request

```
* user verification required,
```

 - response

```
 > 204 OK
{
    "is_success": true,
    "detail": user deleted,
}
```

## Follow User
 > [POST] /user/{user_id}/follow
 - request

```
{
    "user_id": string,
}
```

 - response

```
 > 200 OK
{
    "is_success": true,
    "detail": user follow success,
}
```

## Unfollow User
 > [POST] /user/{user_id}/unfollow
 - request

```
{
    "user_id": string
}
```

 - response

```
 > 200 OK
{
    "is_success": true,
    "detail": user unfollow success,
}
```

## Followers Check
 > [GET] /user/{user_id}/followers
 - request

```
```

 - response

```
 > 200 OK
{
    "followers_list": [
        {
            "user_name": string,
            "profile_image": Object[Image],
        },
        {
            "user_name": string,
            "profile_image": Object[Image],
        },
        ...
    ]
}
```

## Followings Check
 > [GET] /user/{user_id}/followings
 - request

```
```

 - response

```
 > 200 OK
{
    "followings_list": [
        {
            "user_name": string,
            "profile_image": Object[Image],
        },
        {
            "user_name": string,
            "profile_image": Object[Image],
        },
        ...
    ]
}
```

# Post Application
## Make Post
 > [POST] /post/{post_id}
 - request

```
{
    "post_title": string,
    "post_content": string,
    "post_picture": [
        Object[Image],
        Object[Image],
        ...
    ],
    "landmark_name": string,
    "landmark_latitude": float,
    "landmark_longitude": float,
}
```

 - response

```
 > 201 OK
{
    "is_success": true,
    "detail": post success,
}
```

## Get Post
 > [GET] /post/{post_id}
 - request

```
```

 - response

```
 > 200 OK
{
    "post_id": int,
    "user_id": string,
    "post_title": string,
    "post_content": string,
    "post_image": [
        Object[Image],
        Object[Image],
        ...
    ],
    "landmark_name": string,
    "landmark_latitude": float,
    "landmark_longitude": float,
    "created_at": Datetime,
    "likes": int,
    "comments": int,
}
```

## Edit Post
 > [PUT] /post/{post_id}
 - request

```
{
    "post_title": string,
    "post_content": string,
    "post_image": [
        Object[Image],
        ...
    ],
}
```

 - response

```
 > 200 OK
{
    "post_id": int,
    "user_id": string,
    "post_title": string,
    "post_content": string,
    "post_image": [
        Object[Image],
        Object[Image],
        ...
    ],
    "landmark_name": string,
    "landmark_latitude": float,
    "landmark_longitude": float,
    "created_at": Datetime,
    "likes": int,
    "comments": int,
}
```

## Delete Post
 > [DELETE] /post/{post_id}
 - request

```
* user verification required.
```

 - response

```
 > 204 OK
{
    "is_success": true,
    "detail": post delete success,
}
```

## Get Posts

메인 페이지에 표시되는 유저 피드 게시물들을 불러올 때 사용되는 endpoint.   
trending, following, recommend 포스트들을 불러올 알고리즘 및 cache기능 구현 필요.

 > [GET] /post/feed
 - request

```
```

 - response

```
 > 200 OK
{
    "followed_posts": [
        {
            "post_id": int,
            "user_id": string,
            "post_title": string,
            "post_content": string,
            "post_image": [
                Object[Image],
                Object[Image],
                ...
            ],
            "landmark_name": string,
            "landmark_latitude": float,
            "landmark_longitude": float,
            "created_at": Datetime,
            "likes": int,
            "comments": int,
        },
        ...
    ],
    "trending_posts": [
        {
            "post_id": int,
            "user_id": string,
            "post_title": string,
            "post_content": string,
            "post_image": [
                Object[Image],
                Object[Image],
                ...
            ],
            "landmark_name": string,
            "landmark_latitude": float,
            "landmark_longitude": float,
            "created_at": Datetime,
            "likes": int,
            "comments": int,
        },
        ...
    ],
    "recommended_posts": [
        {
            "post_id": int,
            "user_id": string,
            "post_title": string,
            "post_content": string,
            "post_image": [
                Object[Image],
                Object[Image],
                ...
            ],
            "landmark_name": string,
            "landmark_latitude": float,
            "landmark_longitude": float,
            "created_at": Datetime,
            "likes": int,
            "comments": int,
        },
        ...
    ]
}

// Example response:

{
    "followed_posts": [
        {
            "post_id": 1,
            "user_id": "as1qQWnD4lsAA",
            "post_title": "post title",
            "post_content": "post content",
            "post_image": [
                "http://example.com/media/images/post1.jpg"
                ...
            ],
            "landmark_name": "name of location",
            "landmark_latitude": "76.5",
            "landmark_longitude": "123",
            "created_at": "2022-10-10T14:48:00.000Z",
            "likes": 100,
            "comments": 50,
        },
        // more posts...
    ],
    "trending_posts": [
        // similar structure as followed_posts...
    ],
    "recommended_posts": [
        // similar structure as followed_posts...
    ]
}
```

## Make Comment
 > [POST] /post/{post_id}/comments
 - request

```
{
    "comment_content": string
}
```

 - response

```
 > 201 OK
{
    "is_success": true,
    "detail": "comment create success",
}
```

## Get Comment
 > [GET] /post/{post_id}/comments/{comment_id}
 - request

```
```

 - response

```
 > 200 OK
{
    "user_name": string,
    "comment_content": string,
    "created_at": Datetime,
}
```

## Get All Comments
 > [GET] /post/{post_id}/comments
 - request

```
```

 - response

```
 > 200 OK
{
    "comments": [
        {
            "user_name": string,
            "comment_content": string,
            "created_at": Datetime,
        },
        {
            "user_name": string,
            "comment_content": string,
            "created_at": Datetime,
        },
        ...
    ]
}
```

## Edit Comment
 > [PUT] /post/{post_id}/comments/{comment_id}
 - request

```
* user verification required.
{
    "comment_content": string,
}
```

 - response

```
 > 200 OK
{
    "is_success": true,
    "detail": "comment edit success"
}
```

## Delete Comment
 > [DELETE] /post/{post_id}/comments/{comment_id}
 - request

```
* user verification required.
```

 - response

```
 > 204 OK
{
    "is_success": true,
    "detail": "comment delete success"
}
```

## Make Like

**주의:like, likes 구분 잘하기**

 > [POST] /post/{post_id}/like
 - request

```
* user verification required.
```

 - response

```
 > 201 OK
{
    "is_success": true,
    "detail": "post like success"
}
```

## Cancel Like
 > [POST] /post/{post_id}/unlike
 - request

```
* user verification required.
```

 - response

```
 > 204 OK
{
    "is_success": true,
    "detail": "cancel post like success"
}
```

# Landmark Application
## Get 3 Random Landmarks
 > [GET] /landmark/recommends
 - request

```
```

 - response

```
 > 200 OK
{
    "recommends": [
        {
            "landmark_name": string,
            "landmark_latitude": float,
            "landmark_longitude": float,
            "landmark_thumbnail": Object[Image]
        },
        {
            "landmark_name": string,
            "landmark_latitude": float,
            "landmark_longitude": float,
            "landmark_thumbnail": Object[Image]
        },
        {
            "landmark_name": string,
            "landmark_latitude": float,
            "landmark_longitude": float,
            "landmark_thumbnail": Object[Image]
        },
    ]
}
```

## Get Landmark
 > [GET] /landmark/{landmark_id}
 - request

```
```

 - response

```
 > 200 OK
{
    "landmark_name": string,
    "landmark_latitude": float,
    "landmark_longitude": float,
    "landmark_thumbnail": Object[Image],
    "landmark_likes": int,
    "landmark_posts": int,
}
```


## Search Landmark
 > [GET] /landmark/search
 - request

```
{
    "request_location_name": string
}
```

 - response

```
 > 200 OK
{
    "landmark_name": string,
    "landmark_latitude": float,
    "landmark_longitude": float,
    "landmark_thumbnail": Object[Image],
    "landmark_likes": int,
    "landmark_posts": int,
}
```

## Get All Posts at Landmark
 > [GET] /landmark/{landmark_id}/posts
 - request

```
```

 - response

```
 > 200 OK
{
    "landmark_posts": [
        {
            "post_id": int,
            "user_id": string,
            "post_title": string,
            "post_content": string,
            "post_image": [
                Object[Image],
                Object[Image],
                ...
            ],
            "landmark_name": string,
            "landmark_latitude": float,
            "landmark_longitude": float,
            "created_at": Datetime,
            "likes": int,
            "comments": int,
        },
        {
            "post_id": int,
            "user_id": string,
            "post_title": string,
            "post_content": string,
            "post_image": [
                Object[Image],
                Object[Image],
                ...
            ],
            "landmark_name": string,
            "landmark_latitude": float,
            "landmark_longitude": float,
            "created_at": Datetime,
            "likes": int,
            "comments": int,
        },
        ...
    ]
}
```
