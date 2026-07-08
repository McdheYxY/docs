# Source: https://gogs.io/api-reference/miscellaneous/get-a-tree

Get a tree

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/git/trees/{sha} \
  --header 'Authorization: <api-key>'
```

200

```
{
  "sha": "<string>",
  "url": "<string>",
  "tree": [
    {
      "path": "<string>",
      "mode": "<string>",
      "type": "<string>",
      "size": 123,
      "sha": "<string>",
      "url": "<string>"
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

git

/

trees

/

{sha}

Get a tree

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/git/trees/{sha} \
  --header 'Authorization: <api-key>'
```

200

```
{
  "sha": "<string>",
  "url": "<string>",
  "tree": [
    {
      "path": "<string>",
      "mode": "<string>",
      "type": "<string>",
      "size": 123,
      "sha": "<string>",
      "url": "<string>"
    }
  ]
}
```

#### Authorizations

[​](https://gogs.io/api-reference/miscellaneous/get-a-tree#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/miscellaneous/get-a-tree#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/miscellaneous/get-a-tree#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/miscellaneous/get-a-tree#parameter-sha)

sha

string

required

Tree SHA

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/miscellaneous/get-a-tree#response-sha)

sha

string

[​](https://gogs.io/api-reference/miscellaneous/get-a-tree#response-url)

url

string

[​](https://gogs.io/api-reference/miscellaneous/get-a-tree#response-tree)

tree

object\[\]

Show child attributes

[Render a Markdown document in raw mode](https://gogs.io/api-reference/miscellaneous/render-a-markdown-document-in-raw-mode) [Get a git blob](https://gogs.io/api-reference/miscellaneous/get-a-git-blob)

⌘I