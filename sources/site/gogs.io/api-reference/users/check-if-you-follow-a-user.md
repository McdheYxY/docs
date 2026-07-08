# Source: https://gogs.io/api-reference/users/check-if-you-follow-a-user

Check if you follow a user

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/user/following/{target} \
  --header 'Authorization: <api-key>'
```

GET

/

user

/

following

/

{target}

Check if you follow a user

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/user/following/{target} \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/users/check-if-you-follow-a-user#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/users/check-if-you-follow-a-user#parameter-target)

target

string

required

Target username

#### Response

204

The user is being followed.

[List who you are following](https://gogs.io/api-reference/users/list-who-you-are-following) [Follow a user](https://gogs.io/api-reference/users/follow-a-user)

⌘I