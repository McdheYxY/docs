# Source: https://gogs.io/api-reference/users/get-the-authenticated-user

Get the authenticated user

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/user \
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

user

Get the authenticated user

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/user \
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

[​](https://gogs.io/api-reference/users/get-the-authenticated-user#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Response

200 - application/json

Success

[​](https://gogs.io/api-reference/users/get-the-authenticated-user#response-id)

id

integer

[​](https://gogs.io/api-reference/users/get-the-authenticated-user#response-username)

username

string

[​](https://gogs.io/api-reference/users/get-the-authenticated-user#response-login)

login

string

Alias of username for GitHub API compatibility

[​](https://gogs.io/api-reference/users/get-the-authenticated-user#response-full-name)

full\_name

string

[​](https://gogs.io/api-reference/users/get-the-authenticated-user#response-email)

email

string<email>

[​](https://gogs.io/api-reference/users/get-the-authenticated-user#response-avatar-url)

avatar\_url

string

[Get a single user](https://gogs.io/api-reference/users/get-a-single-user) [List access tokens](https://gogs.io/api-reference/users/list-access-tokens)

⌘I