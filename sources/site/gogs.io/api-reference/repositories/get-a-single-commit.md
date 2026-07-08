# Source: https://gogs.io/api-reference/repositories/get-a-single-commit

Get a single commit

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/commits/{sha} \
  --header 'Authorization: <api-key>'
```

200

```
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

/

{sha}

Get a single commit

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/commits/{sha} \
  --header 'Authorization: <api-key>'
```

200

```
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
```

#### Authorizations

[​](https://gogs.io/api-reference/repositories/get-a-single-commit#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/repositories/get-a-single-commit#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/repositories/get-a-single-commit#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/repositories/get-a-single-commit#parameter-sha)

sha

string

required

Commit SHA

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/repositories/get-a-single-commit#response-url)

url

string

[​](https://gogs.io/api-reference/repositories/get-a-single-commit#response-sha)

sha

string

[​](https://gogs.io/api-reference/repositories/get-a-single-commit#response-html-url)

html\_url

string

[​](https://gogs.io/api-reference/repositories/get-a-single-commit#response-commit)

commit

object

Show child attributes

[​](https://gogs.io/api-reference/repositories/get-a-single-commit#response-author)

author

object

Show child attributes

[​](https://gogs.io/api-reference/repositories/get-a-single-commit#response-committer)

committer

object

Show child attributes

[​](https://gogs.io/api-reference/repositories/get-a-single-commit#response-parents)

parents

object\[\]

Show child attributes

[Get a branch](https://gogs.io/api-reference/repositories/get-a-branch) [Download raw content](https://gogs.io/api-reference/repositories/download-raw-content)

⌘I