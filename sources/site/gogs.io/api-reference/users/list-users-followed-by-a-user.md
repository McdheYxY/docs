# Source: https://gogs.io/api-reference/users/list-users-followed-by-a-user

List users followed by a user

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/users/{username}/following \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "username": "<string>",
    "login": "<string>",
    "full_name": "<string>",
    "email": "jsmith@example.com",
    "avatar_url": "<string>"
  }
]
```

GET

/

users

/

{username}

/

following

List users followed by a user

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/users/{username}/following \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "username": "<string>",
    "login": "<string>",
    "full_name": "<string>",
    "email": "jsmith@example.com",
    "avatar_url": "<string>"
  }
]
```

#### Authorizations

[​](https://gogs.io/api-reference/users/list-users-followed-by-a-user#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/users/list-users-followed-by-a-user#parameter-username)

username

string

required

Username

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/users/list-users-followed-by-a-user#response-items-id)

id

integer

[​](https://gogs.io/api-reference/users/list-users-followed-by-a-user#response-items-username)

username

string

[​](https://gogs.io/api-reference/users/list-users-followed-by-a-user#response-items-login)

login

string

Alias of username for GitHub API compatibility

[​](https://gogs.io/api-reference/users/list-users-followed-by-a-user#response-items-full-name)

full\_name

string

[​](https://gogs.io/api-reference/users/list-users-followed-by-a-user#response-items-email)

email

string<email>

[​](https://gogs.io/api-reference/users/list-users-followed-by-a-user#response-items-avatar-url)

avatar\_url

string

[List your followers](https://gogs.io/api-reference/users/list-your-followers) [List who you are following](https://gogs.io/api-reference/users/list-who-you-are-following)

⌘I