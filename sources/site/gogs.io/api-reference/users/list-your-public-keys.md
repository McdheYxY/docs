# Source: https://gogs.io/api-reference/users/list-your-public-keys

List your public keys

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/user/keys \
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

user

/

keys

List your public keys

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/user/keys \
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

[​](https://gogs.io/api-reference/users/list-your-public-keys#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Response

200 - application/json

Success

[​](https://gogs.io/api-reference/users/list-your-public-keys#response-items-id)

id

integer

[​](https://gogs.io/api-reference/users/list-your-public-keys#response-items-key)

key

string

[​](https://gogs.io/api-reference/users/list-your-public-keys#response-items-url)

url

string

[​](https://gogs.io/api-reference/users/list-your-public-keys#response-items-title)

title

string

[​](https://gogs.io/api-reference/users/list-your-public-keys#response-items-created-at)

created\_at

string<date-time>

[Delete a public key](https://gogs.io/api-reference/users/delete-a-public-key) [Create a public key](https://gogs.io/api-reference/users/create-a-public-key)

⌘I