# Source: https://gogs.io/api-reference/users/list-public-keys-for-a-user

List public keys for a user

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/users/{username}/keys \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "key": "<string>",
    "url": "<string>",
    "title": "<string>",
    "created_at": "2023-11-07T05:31:56Z"
  }
]
```

GET

/

users

/

{username}

/

keys

List public keys for a user

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/users/{username}/keys \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "key": "<string>",
    "url": "<string>",
    "title": "<string>",
    "created_at": "2023-11-07T05:31:56Z"
  }
]
```

#### Authorizations

[​](https://gogs.io/api-reference/users/list-public-keys-for-a-user#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/users/list-public-keys-for-a-user#parameter-username)

username

string

required

Username

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/users/list-public-keys-for-a-user#response-items-id)

id

integer

[​](https://gogs.io/api-reference/users/list-public-keys-for-a-user#response-items-key)

key

string

[​](https://gogs.io/api-reference/users/list-public-keys-for-a-user#response-items-url)

url

string

[​](https://gogs.io/api-reference/users/list-public-keys-for-a-user#response-items-title)

title

string

[​](https://gogs.io/api-reference/users/list-public-keys-for-a-user#response-items-created-at)

created\_at

string<date-time>

[Check if a user follows another](https://gogs.io/api-reference/users/check-if-a-user-follows-another) [Get a single public key](https://gogs.io/api-reference/users/get-a-single-public-key)

⌘I