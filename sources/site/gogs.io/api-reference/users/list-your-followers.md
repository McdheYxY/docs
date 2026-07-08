# Source: https://gogs.io/api-reference/users/list-your-followers

List your followers

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/user/followers \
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

user

/

followers

List your followers

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/user/followers \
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

[​](https://gogs.io/api-reference/users/list-your-followers#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Response

200 - application/json

Success

[​](https://gogs.io/api-reference/users/list-your-followers#response-items-id)

id

integer

[​](https://gogs.io/api-reference/users/list-your-followers#response-items-username)

username

string

[​](https://gogs.io/api-reference/users/list-your-followers#response-items-login)

login

string

Alias of username for GitHub API compatibility

[​](https://gogs.io/api-reference/users/list-your-followers#response-items-full-name)

full\_name

string

[​](https://gogs.io/api-reference/users/list-your-followers#response-items-email)

email

string<email>

[​](https://gogs.io/api-reference/users/list-your-followers#response-items-avatar-url)

avatar\_url

string

[List followers of a user](https://gogs.io/api-reference/users/list-followers-of-a-user) [List users followed by a user](https://gogs.io/api-reference/users/list-users-followed-by-a-user)

⌘I