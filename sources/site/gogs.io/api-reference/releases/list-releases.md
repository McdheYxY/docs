# Source: https://gogs.io/api-reference/releases/list-releases

List releases

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/releases \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "tag_name": "<string>",
    "target_commitish": "<string>",
    "name": "<string>",
    "body": "<string>",
    "draft": true,
    "prerelease": true,
    "author": {
      "id": 123,
      "username": "<string>",
      "login": "<string>",
      "full_name": "<string>",
      "email": "jsmith@example.com",
      "avatar_url": "<string>"
    },
    "created_at": "2023-11-07T05:31:56Z"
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

releases

List releases

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/releases \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "tag_name": "<string>",
    "target_commitish": "<string>",
    "name": "<string>",
    "body": "<string>",
    "draft": true,
    "prerelease": true,
    "author": {
      "id": 123,
      "username": "<string>",
      "login": "<string>",
      "full_name": "<string>",
      "email": "jsmith@example.com",
      "avatar_url": "<string>"
    },
    "created_at": "2023-11-07T05:31:56Z"
  }
]
```

#### Authorizations

[​](https://gogs.io/api-reference/releases/list-releases#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/releases/list-releases#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/releases/list-releases#parameter-repo)

repo

string

required

Repository name

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/releases/list-releases#response-items-id)

id

integer

[​](https://gogs.io/api-reference/releases/list-releases#response-items-tag-name)

tag\_name

string

[​](https://gogs.io/api-reference/releases/list-releases#response-items-target-commitish)

target\_commitish

string

[​](https://gogs.io/api-reference/releases/list-releases#response-items-name)

name

string

[​](https://gogs.io/api-reference/releases/list-releases#response-items-body)

body

string

[​](https://gogs.io/api-reference/releases/list-releases#response-items-draft)

draft

boolean

[​](https://gogs.io/api-reference/releases/list-releases#response-items-prerelease)

prerelease

boolean

[​](https://gogs.io/api-reference/releases/list-releases#response-items-author)

author

object

Show child attributes

[​](https://gogs.io/api-reference/releases/list-releases#response-items-created-at)

created\_at

string<date-time>

[Remove a deploy key](https://gogs.io/api-reference/collaborators-and-deploy-keys/remove-a-deploy-key) [List hooks](https://gogs.io/api-reference/webhooks/list-hooks)

Ctrl+I