# Source: https://gogs.io/api-reference/users/create-an-access-token

Create an access token

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/users/{username}/tokens \
  --header 'Authorization: Basic <encoded-value>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "name": "<string>"
}
'
```

201

```
{
  "name": "<string>",
  "sha1": "<string>"
}
```

POST

/

users

/

{username}

/

tokens

Create an access token

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/users/{username}/tokens \
  --header 'Authorization: Basic <encoded-value>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "name": "<string>"
}
'
```

201

```
{
  "name": "<string>",
  "sha1": "<string>"
}
```

#### Authorizations

[​](https://gogs.io/api-reference/users/create-an-access-token#authorization-authorization)

Authorization

string

header

required

Basic authentication header of the form `Basic <encoded-value>`, where `<encoded-value>` is the base64-encoded string `username:password`.

#### Path Parameters

[​](https://gogs.io/api-reference/users/create-an-access-token#parameter-username)

username

string

required

Username

#### Body

application/json

[​](https://gogs.io/api-reference/users/create-an-access-token#body-name)

name

string

required

#### Response

201

application/json

Created

[​](https://gogs.io/api-reference/users/create-an-access-token#response-name)

name

string

[​](https://gogs.io/api-reference/users/create-an-access-token#response-sha1)

sha1

string

[List access tokens](https://gogs.io/api-reference/users/list-access-tokens) [List email addresses](https://gogs.io/api-reference/users/list-email-addresses)

Ctrl+I