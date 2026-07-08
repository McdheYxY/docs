# Source: https://gogs.io/api-reference/repositories/list-branches

List branches

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/branches \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "name": "<string>",
    "commit": {
      "id": "<string>",
      "message": "<string>",
      "url": "<string>",
      "author": {
        "name": "<string>",
        "email": "<string>",
        "username": "<string>"
      },
      "committer": {
        "name": "<string>",
        "email": "<string>",
        "username": "<string>"
      },
      "timestamp": "2023-11-07T05:31:56Z"
    }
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

branches

List branches

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/branches \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "name": "<string>",
    "commit": {
      "id": "<string>",
      "message": "<string>",
      "url": "<string>",
      "author": {
        "name": "<string>",
        "email": "<string>",
        "username": "<string>"
      },
      "committer": {
        "name": "<string>",
        "email": "<string>",
        "username": "<string>"
      },
      "timestamp": "2023-11-07T05:31:56Z"
    }
  }
]
```

#### Authorizations

[​](https://gogs.io/api-reference/repositories/list-branches#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/repositories/list-branches#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/repositories/list-branches#parameter-repo)

repo

string

required

Repository name

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/repositories/list-branches#response-items-name)

name

string

[​](https://gogs.io/api-reference/repositories/list-branches#response-items-commit)

commit

object

Show child attributes

[Mirror sync](https://gogs.io/api-reference/repositories/mirror-sync) [Get a branch](https://gogs.io/api-reference/repositories/get-a-branch)

⌘I