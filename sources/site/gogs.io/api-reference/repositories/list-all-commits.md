# Source: https://gogs.io/api-reference/repositories/list-all-commits

List all commits

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/commits \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "url": "<string>",
    "sha": "<string>",
    "html_url": "<string>",
    "commit": {
      "url": "<string>",
      "message": "<string>",
      "author": {
        "name": "<string>",
        "email": "<string>",
        "date": "<string>"
      },
      "committer": {
        "name": "<string>",
        "email": "<string>",
        "date": "<string>"
      },
      "tree": {
        "url": "<string>",
        "sha": "<string>"
      }
    },
    "author": {
      "id": 123,
      "username": "<string>",
      "login": "<string>",
      "full_name": "<string>",
      "email": "jsmith@example.com",
      "avatar_url": "<string>"
    },
    "committer": {
      "id": 123,
      "username": "<string>",
      "login": "<string>",
      "full_name": "<string>",
      "email": "jsmith@example.com",
      "avatar_url": "<string>"
    },
    "parents": [
      {
        "url": "<string>",
        "sha": "<string>"
      }
    ]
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

commits

List all commits

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/commits \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "url": "<string>",
    "sha": "<string>",
    "html_url": "<string>",
    "commit": {
      "url": "<string>",
      "message": "<string>",
      "author": {
        "name": "<string>",
        "email": "<string>",
        "date": "<string>"
      },
      "committer": {
        "name": "<string>",
        "email": "<string>",
        "date": "<string>"
      },
      "tree": {
        "url": "<string>",
        "sha": "<string>"
      }
    },
    "author": {
      "id": 123,
      "username": "<string>",
      "login": "<string>",
      "full_name": "<string>",
      "email": "jsmith@example.com",
      "avatar_url": "<string>"
    },
    "committer": {
      "id": 123,
      "username": "<string>",
      "login": "<string>",
      "full_name": "<string>",
      "email": "jsmith@example.com",
      "avatar_url": "<string>"
    },
    "parents": [
      {
        "url": "<string>",
        "sha": "<string>"
      }
    ]
  }
]
```

#### Authorizations

[​](https://gogs.io/api-reference/repositories/list-all-commits#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/repositories/list-all-commits#parameter-owner)

owner

string

required

Owner of the repository

[​](https://gogs.io/api-reference/repositories/list-all-commits#parameter-repo)

repo

string

required

Name of the repository

#### Query Parameters

[​](https://gogs.io/api-reference/repositories/list-all-commits#parameter-page-size)

pageSize

integer

default:30

Number of commits to return

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/repositories/list-all-commits#response-items-url)

url

string

[​](https://gogs.io/api-reference/repositories/list-all-commits#response-items-sha)

sha

string

[​](https://gogs.io/api-reference/repositories/list-all-commits#response-items-html-url)

html\_url

string

[​](https://gogs.io/api-reference/repositories/list-all-commits#response-items-commit)

commit

object

Show child attributes

[​](https://gogs.io/api-reference/repositories/list-all-commits#response-items-author)

author

object

Show child attributes

[​](https://gogs.io/api-reference/repositories/list-all-commits#response-items-committer)

committer

object

Show child attributes

[​](https://gogs.io/api-reference/repositories/list-all-commits#response-items-parents)

parents

object\[\]

Show child attributes

[List tags](https://gogs.io/api-reference/repositories/list-tags) [Edit wiki settings](https://gogs.io/api-reference/repositories/edit-wiki-settings)

⌘I