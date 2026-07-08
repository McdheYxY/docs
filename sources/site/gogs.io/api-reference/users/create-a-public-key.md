# Source: https://gogs.io/api-reference/users/create-a-public-key

Create a public key

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/user/keys \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "title": "<string>",
  "key": "<string>"
}
'
```

201

```
{
  "id": 123,
  "key": "<string>",
  "url": "<string>",
  "title": "<string>",
  "created_at": "2023-11-07T05:31:56Z"
}
```

POST

/

user

/

keys

Create a public key

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/user/keys \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "title": "<string>",
  "key": "<string>"
}
'
```

201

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

[​](https://gogs.io/api-reference/users/create-a-public-key#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Body

application/json

[​](https://gogs.io/api-reference/users/create-a-public-key#body-title)

title

string

required

[​](https://gogs.io/api-reference/users/create-a-public-key#body-key)

key

string

required

#### Response

201

application/json

Created

[​](https://gogs.io/api-reference/users/create-a-public-key#response-id)

id

integer

[​](https://gogs.io/api-reference/users/create-a-public-key#response-key)

key

string

[​](https://gogs.io/api-reference/users/create-a-public-key#response-url)

url

string

[​](https://gogs.io/api-reference/users/create-a-public-key#response-title)

title

string

[​](https://gogs.io/api-reference/users/create-a-public-key#response-created-at)

created\_at

string<date-time>

[List your public keys](https://gogs.io/api-reference/users/list-your-public-keys) [Create an organization](https://gogs.io/api-reference/organizations/create-an-organization-for-user)

⌘I