# Source: https://gogs.io/api-reference/users/list-access-tokens

List access tokens

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/users/{username}/tokens \
  --header 'Authorization: Basic <encoded-value>'
```

200

```
[
  {
    "name": "<string>",
    "sha1": "<string>"
  }
]
```

GET

/

users

/

{username}

/

tokens

List access tokens

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/users/{username}/tokens \
  --header 'Authorization: Basic <encoded-value>'
```

200

```
[
  {
    "name": "<string>",
    "sha1": "<string>"
  }
]
```

#### Authorizations

[​](https://gogs.io/api-reference/users/list-access-tokens#authorization-authorization)

Authorization

string

header

required

Basic authentication header of the form `Basic <encoded-value>`, where `<encoded-value>` is the base64-encoded string `username:password`.

#### Path Parameters

[​](https://gogs.io/api-reference/users/list-access-tokens#parameter-username)

username

string

required

Username

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/users/list-access-tokens#response-items-name)

name

string

[​](https://gogs.io/api-reference/users/list-access-tokens#response-items-sha1)

sha1

string

[Get the authenticated user](https://gogs.io/api-reference/users/get-the-authenticated-user) [Create an access token](https://gogs.io/api-reference/users/create-an-access-token)

⌘I