# Source: https://gogs.io/api-reference/users/get-a-single-public-key

Get a single public key

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/user/keys/{id} \
  --header 'Authorization: <api-key>'
```

200

```
{
  "id": 123,
  "key": "<string>",
  "url": "<string>",
  "title": "<string>",
  "created_at": "2023-11-07T05:31:56Z"
}
```

GET

/

user

/

keys

/

{id}

Get a single public key

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/user/keys/{id} \
  --header 'Authorization: <api-key>'
```

200

```
{
  "id": 123,
  "key": "<string>",
  "url": "<string>",
  "title": "<string>",
  "created_at": "2023-11-07T05:31:56Z"
}
```

#### Authorizations

[​](https://gogs.io/api-reference/users/get-a-single-public-key#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/users/get-a-single-public-key#parameter-id)

id

string

required

Key ID

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/users/get-a-single-public-key#response-id)

id

integer

[​](https://gogs.io/api-reference/users/get-a-single-public-key#response-key)

key

string

[​](https://gogs.io/api-reference/users/get-a-single-public-key#response-url)

url

string

[​](https://gogs.io/api-reference/users/get-a-single-public-key#response-title)

title

string

[​](https://gogs.io/api-reference/users/get-a-single-public-key#response-created-at)

created\_at

string<date-time>

[List public keys for a user](https://gogs.io/api-reference/users/list-public-keys-for-a-user) [Delete a public key](https://gogs.io/api-reference/users/delete-a-public-key)

⌘I