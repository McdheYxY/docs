# Source: https://gogs.io/api-reference/repositories/list-tags

List tags

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/tags \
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
        "email": "jsmith@example.com",
        "username": "<string>"
      },
      "committer": {
        "name": "<string>",
        "email": "jsmith@example.com",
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

tags

List tags

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/tags \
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
        "email": "jsmith@example.com",
        "username": "<string>"
      },
      "committer": {
        "name": "<string>",
        "email": "jsmith@example.com",
        "username": "<string>"
      },
      "timestamp": "2023-11-07T05:31:56Z"
    }
  }
]
```

#### Authorizations

[​](https://gogs.io/api-reference/repositories/list-tags#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/repositories/list-tags#parameter-owner)

owner

string

required

Owner of the repository

[​](https://gogs.io/api-reference/repositories/list-tags#parameter-repo)

repo

string

required

Name of the repository

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/repositories/list-tags#response-items-name)

name

string

[​](https://gogs.io/api-reference/repositories/list-tags#response-items-commit)

commit

object

Show child attributes

[List forks](https://gogs.io/api-reference/repositories/list-forks) [List all commits](https://gogs.io/api-reference/repositories/list-all-commits)

⌘I