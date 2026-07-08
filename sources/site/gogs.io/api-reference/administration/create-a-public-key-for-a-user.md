# Source: https://gogs.io/api-reference/administration/create-a-public-key-for-a-user

Create a public key for a user

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/admin/users/{username}/keys \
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

admin

/

users

/

{username}

/

keys

Create a public key for a user

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/admin/users/{username}/keys \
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

[​](https://gogs.io/api-reference/administration/create-a-public-key-for-a-user#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/administration/create-a-public-key-for-a-user#parameter-username)

username

string

required

Username

#### Body

application/json

[​](https://gogs.io/api-reference/administration/create-a-public-key-for-a-user#body-title)

title

string

required

[​](https://gogs.io/api-reference/administration/create-a-public-key-for-a-user#body-key)

key

string

required

#### Response

201

application/json

Created

[​](https://gogs.io/api-reference/administration/create-a-public-key-for-a-user#response-id)

id

integer

[​](https://gogs.io/api-reference/administration/create-a-public-key-for-a-user#response-key)

key

string

[​](https://gogs.io/api-reference/administration/create-a-public-key-for-a-user#response-url)

url

string

[​](https://gogs.io/api-reference/administration/create-a-public-key-for-a-user#response-title)

title

string

[​](https://gogs.io/api-reference/administration/create-a-public-key-for-a-user#response-created-at)

created\_at

string<date-time>

[Delete a user](https://gogs.io/api-reference/administration/delete-a-user) [Create a repository for a user](https://gogs.io/api-reference/administration/create-a-repository-for-a-user)

⌘I