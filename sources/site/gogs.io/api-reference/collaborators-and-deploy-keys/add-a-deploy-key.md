# Source: https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-deploy-key

Add a deploy key

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/keys \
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
  "created_at": "2023-11-07T05:31:56Z",
  "read_only": true
}
```

POST

/

repos

/

{owner}

/

{repo}

/

keys

Add a deploy key

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/keys \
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
  "created_at": "2023-11-07T05:31:56Z",
  "read_only": true
}
```

#### Authorizations

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-deploy-key#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-deploy-key#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-deploy-key#parameter-repo)

repo

string

required

Repository name

#### Body

application/json

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-deploy-key#body-title)

title

string

required

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-deploy-key#body-key)

key

string

required

#### Response

201

application/json

Created

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-deploy-key#response-id)

id

integer

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-deploy-key#response-key)

key

string

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-deploy-key#response-url)

url

string

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-deploy-key#response-title)

title

string

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-deploy-key#response-created-at)

created\_at

string<date-time>

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-deploy-key#response-read-only)

read\_only

boolean

[List deploy keys](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-deploy-keys) [Get a deploy key](https://gogs.io/api-reference/collaborators-and-deploy-keys/get-a-deploy-key)

⌘I