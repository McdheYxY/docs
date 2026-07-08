# Source: https://gogs.io/api-reference/miscellaneous/get-a-git-blob

Get a git blob

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/git/blobs/{sha} \
  --header 'Authorization: <api-key>'
```

200

```
{
  "content": "<string>",
  "encoding": "base64",
  "url": "<string>",
  "sha": "<string>",
  "size": 123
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

git

/

blobs

/

{sha}

Get a git blob

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/git/blobs/{sha} \
  --header 'Authorization: <api-key>'
```

200

```
{
  "content": "<string>",
  "encoding": "base64",
  "url": "<string>",
  "sha": "<string>",
  "size": 123
}
```

#### Authorizations

[​](https://gogs.io/api-reference/miscellaneous/get-a-git-blob#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/miscellaneous/get-a-git-blob#parameter-owner)

owner

string

required

Owner of the repository

[​](https://gogs.io/api-reference/miscellaneous/get-a-git-blob#parameter-repo)

repo

string

required

Name of the repository

[​](https://gogs.io/api-reference/miscellaneous/get-a-git-blob#parameter-sha)

sha

string

required

SHA of the git blob

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/miscellaneous/get-a-git-blob#response-content)

content

string

Base64-encoded blob content

[​](https://gogs.io/api-reference/miscellaneous/get-a-git-blob#response-encoding)

encoding

string

Example:

`"base64"`

[​](https://gogs.io/api-reference/miscellaneous/get-a-git-blob#response-url)

url

string

[​](https://gogs.io/api-reference/miscellaneous/get-a-git-blob#response-sha)

sha

string

[​](https://gogs.io/api-reference/miscellaneous/get-a-git-blob#response-size)

size

integer

[Get a tree](https://gogs.io/api-reference/miscellaneous/get-a-tree)

⌘I