# Source: https://gogs.io/api-reference/users/follow-a-user

Follow a user

cURL

```
curl --request PUT \
  --url https://gogs.example.com/api/v1/user/following/{target} \
  --header 'Authorization: <api-key>'
```

PUT

/

user

/

following

/

{target}

Follow a user

cURL

```
curl --request PUT \
  --url https://gogs.example.com/api/v1/user/following/{target} \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/users/follow-a-user#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/users/follow-a-user#parameter-target)

target

string

required

Target username

#### Response

204

Successfully followed the user.

[Check if you follow a user](https://gogs.io/api-reference/users/check-if-you-follow-a-user) [Unfollow a user](https://gogs.io/api-reference/users/unfollow-a-user)

Ctrl+I