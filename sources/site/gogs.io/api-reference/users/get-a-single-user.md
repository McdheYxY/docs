# Source: https://gogs.io/api-reference/users/get-a-single-user

Get a single user

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/users/{username} \
  --header 'Authorization: <api-key>'
```

200

```
{
  "id": 123,
  "username": "<string>",
  "login": "<string>",
  "full_name": "<string>",
  "email": "jsmith@example.com",
  "avatar_url": "<string>"
}
```

GET

/

users

/

{username}

Get a single user

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/users/{username} \
  --header 'Authorization: <api-key>'
```

200

```
{
  "id": 123,
  "username": "<string>",
  "login": "<string>",
  "full_name": "<string>",
  "email": "jsmith@example.com",
  "avatar_url": "<string>"
}
```

#### Authorizations

[​](https://gogs.io/api-reference/users/get-a-single-user#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/users/get-a-single-user#parameter-username)

username

string

required

Username

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/users/get-a-single-user#response-id)

id

integer

[​](https://gogs.io/api-reference/users/get-a-single-user#response-username)

username

string

[​](https://gogs.io/api-reference/users/get-a-single-user#response-login)

login

string

Alias of username for GitHub API compatibility

[​](https://gogs.io/api-reference/users/get-a-single-user#response-full-name)

full\_name

string

[​](https://gogs.io/api-reference/users/get-a-single-user#response-email)

email

string<email>

[​](https://gogs.io/api-reference/users/get-a-single-user#response-avatar-url)

avatar\_url

string

[Search for users](https://gogs.io/api-reference/users/search-for-users) [Get the authenticated user](https://gogs.io/api-reference/users/get-the-authenticated-user)

Ctrl+I