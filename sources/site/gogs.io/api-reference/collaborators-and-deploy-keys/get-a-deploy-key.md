# Source: https://gogs.io/api-reference/collaborators-and-deploy-keys/get-a-deploy-key

Get a deploy key

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/keys/{id} \
  --header 'Authorization: <api-key>'
```

200

```
{
  "id": 123,
  "key": "<string>",
  "url": "<string>",
  "title": "<string>",
  "created_at": "2023-11-07T05:31:56Z",
  "read_only": true
}
```

GET

/

repos

/

{owner}

/

{repo}

/

keys

/

{id}

Get a deploy key

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/keys/{id} \
  --header 'Authorization: <api-key>'
```

200

```
{
  "id": 123,
  "key": "<string>",
  "url": "<string>",
  "title": "<string>",
  "created_at": "2023-11-07T05:31:56Z",
  "read_only": true
}
```

#### Authorizations

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/get-a-deploy-key#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/get-a-deploy-key#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/get-a-deploy-key#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/get-a-deploy-key#parameter-id)

id

string

required

Key ID

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/get-a-deploy-key#response-id)

id

integer

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/get-a-deploy-key#response-key)

key

string

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/get-a-deploy-key#response-url)

url

string

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/get-a-deploy-key#response-title)

title

string

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/get-a-deploy-key#response-created-at)

created\_at

string<date-time>

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/get-a-deploy-key#response-read-only)

read\_only

boolean

[Add a deploy key](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-deploy-key) [Remove a deploy key](https://gogs.io/api-reference/collaborators-and-deploy-keys/remove-a-deploy-key)

⌘I