# Source: https://gogs.io/api-reference/users/unfollow-a-user

Unfollow a user

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/user/following/{target} \
  --header 'Authorization: <api-key>'
```

DELETE

/

user

/

following

/

{target}

Unfollow a user

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/user/following/{target} \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/users/unfollow-a-user#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/users/unfollow-a-user#parameter-target)

target

string

required

Target username

#### Response

204

The resource has been successfully deleted.

[Follow a user](https://gogs.io/api-reference/users/follow-a-user) [Check if a user follows another](https://gogs.io/api-reference/users/check-if-a-user-follows-another)

⌘I