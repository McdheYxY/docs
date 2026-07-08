# Source: https://gogs.io/api-reference/users/check-if-a-user-follows-another

Check if a user follows another

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/users/{username}/following/{target} \
  --header 'Authorization: <api-key>'
```

GET

/

users

/

{username}

/

following

/

{target}

Check if a user follows another

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/users/{username}/following/{target} \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/users/check-if-a-user-follows-another#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/users/check-if-a-user-follows-another#parameter-username)

username

string

required

Username

[​](https://gogs.io/api-reference/users/check-if-a-user-follows-another#parameter-target)

target

string

required

Target username

#### Response

204

The user is being followed.

[Unfollow a user](https://gogs.io/api-reference/users/unfollow-a-user) [List public keys for a user](https://gogs.io/api-reference/users/list-public-keys-for-a-user)

⌘I