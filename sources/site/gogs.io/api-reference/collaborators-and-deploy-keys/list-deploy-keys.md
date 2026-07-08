# Source: https://gogs.io/api-reference/collaborators-and-deploy-keys/list-deploy-keys

List deploy keys

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/keys \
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
    "created_at": "2023-11-07T05:31:56Z",
    "read_only": true
  }
]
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

List deploy keys

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/keys \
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
    "created_at": "2023-11-07T05:31:56Z",
    "read_only": true
  }
]
```

#### Authorizations

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-deploy-keys#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-deploy-keys#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-deploy-keys#parameter-repo)

repo

string

required

Repository name

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-deploy-keys#response-items-id)

id

integer

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-deploy-keys#response-items-key)

key

string

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-deploy-keys#response-items-url)

url

string

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-deploy-keys#response-items-title)

title

string

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-deploy-keys#response-items-created-at)

created\_at

string<date-time>

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-deploy-keys#response-items-read-only)

read\_only

boolean

[Remove a collaborator](https://gogs.io/api-reference/collaborators-and-deploy-keys/remove-a-collaborator) [Add a deploy key](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-deploy-key)

⌘I