# Source: https://gogs.io/api-reference/users/search-for-users

Search for users

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/users/search \
  --header 'Authorization: <api-key>'
```

200

```
{
  "data": [
    {
      "id": 123,
      "username": "<string>",
      "login": "<string>",
      "full_name": "<string>",
      "email": "jsmith@example.com",
      "avatar_url": "<string>"
    }
  ],
  "ok": true
}
```

GET

/

users

/

search

Search for users

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/users/search \
  --header 'Authorization: <api-key>'
```

200

```
{
  "data": [
    {
      "id": 123,
      "username": "<string>",
      "login": "<string>",
      "full_name": "<string>",
      "email": "jsmith@example.com",
      "avatar_url": "<string>"
    }
  ],
  "ok": true
}
```

#### Authorizations

[​](https://gogs.io/api-reference/users/search-for-users#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Query Parameters

[​](https://gogs.io/api-reference/users/search-for-users#parameter-q)

q

string

required

Keyword of username

[​](https://gogs.io/api-reference/users/search-for-users#parameter-limit)

limit

integer

default:10

Max results

#### Response

200 - application/json

Success

[​](https://gogs.io/api-reference/users/search-for-users#response-data)

data

object\[\]

Show child attributes

[​](https://gogs.io/api-reference/users/search-for-users#response-ok)

ok

boolean

[Delete a milestone](https://gogs.io/api-reference/issues/delete-a-milestone) [Get a single user](https://gogs.io/api-reference/users/get-a-single-user)

⌘I