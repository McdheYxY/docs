# Source: https://gogs.io/api-reference/repositories/get-a-branch

Get a branch

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/branches/{branch} \
  --header 'Authorization: <api-key>'
```

200

```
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

/

{branch}

Get a branch

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/branches/{branch} \
  --header 'Authorization: <api-key>'
```

200

```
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
```

#### Authorizations

[​](https://gogs.io/api-reference/repositories/get-a-branch#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/repositories/get-a-branch#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/repositories/get-a-branch#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/repositories/get-a-branch#parameter-branch)

branch

string

required

Branch name

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/repositories/get-a-branch#response-name)

name

string

[​](https://gogs.io/api-reference/repositories/get-a-branch#response-commit)

commit

object

Show child attributes

[List branches](https://gogs.io/api-reference/repositories/list-branches) [Get a single commit](https://gogs.io/api-reference/repositories/get-a-single-commit)

⌘I