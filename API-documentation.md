모든 request, response form format은 JSON입니다.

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
 > 200 OK
{
    "is_success": true,
    "detail": register success,
}
```

## Get User Profile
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
* user verify required,
```

 - response

```
 > 200 OK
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
```

 - response

```
 > 200 OK
```

## Get Post
 > [GET] /post/{post_id}
 - request

```
```

 - response

```
 > 200 OK
```

## Edit Post
 > [PUT] /post/{post_id}
 - request

```
```

 - response

```
 > 200 OK
```

## Delete Post
 > [DELETE] /post/{post_id}
 - request

```
```

 - response

```
 > 200 OK
```

## Make Comment
 > [POST] /post/comment/{comment_id}
 - request

```
```

 - response

```
 > 200 OK
```

## Get Comment
 > [GET] /post/comment/{comment_id}
 - request

```
```

 - response

```
 > 200 OK
```

## Edit Comment
 > [PUT] /post/comment/{comment_id}
 - request

```
```

 - response

```
 > 200 OK
```

## Delete Comment
 > [DELETE] /post/comment/{comment_id}
 - request

```
```

 - response

```
 > 200 OK
```

## Make Like
 > [POST] /post/{post_id}/like
 - request

```
```

 - response

```
 > 200 OK
```

## Get Likes
 > [GET] /post/{post_id}/likes
 - request

```
```

 - response

```
 > 200 OK
```

## Delete Like
 > [DELETE] /post/{post_id}/unlike
 - request

```
```

 - response

```
 > 200 OK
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
```

## Search Landmark
 > [GET] /landmark/{landmark_name}
 - request

```
```

 - response

```
 > 200 OK
```

## Get All Posts at Landmark
 > [GET] /landmark/posts
 - request

```
```

 - response

```
 > 200 OK
```

## Get All Likes at Landmark
 > [GET] /landmark/likes
 - request

```
```

 - response

```
 > 200 OK
```
