# Source: https://gogs.io/api-reference/repositories/get-contents

Get contents

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/contents/{path} \
  --header 'Authorization: <api-key>'
```

200

```
{
  "encoding": "<string>",
  "size": 123,
  "name": "<string>",
  "path": "<string>",
  "content": "<string>",
  "sha": "<string>",
  "url": "<string>",
  "git_url": "<string>",
  "html_url": "<string>",
  "download_url": "<string>",
  "_links": {
    "git": "<string>",
    "self": "<string>",
    "html": "<string>"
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

contents

/

{path}

Get contents

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/contents/{path} \
  --header 'Authorization: <api-key>'
```

200

```
{
  "encoding": "<string>",
  "size": 123,
  "name": "<string>",
  "path": "<string>",
  "content": "<string>",
  "sha": "<string>",
  "url": "<string>",
  "git_url": "<string>",
  "html_url": "<string>",
  "download_url": "<string>",
  "_links": {
    "git": "<string>",
    "self": "<string>",
    "html": "<string>"
  }
}
```

#### Authorizations

[​](https://gogs.io/api-reference/repositories/get-contents#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/repositories/get-contents#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/repositories/get-contents#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/repositories/get-contents#parameter-path)

path

string

required

File or directory path

#### Query Parameters

[​](https://gogs.io/api-reference/repositories/get-contents#parameter-ref)

ref

string

Branch, tag, or commit. Defaults to the default branch.

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/repositories/get-contents#response-type)

type

enum<string>

Available options:

`file`,

`dir`,

`symlink`,

`submodule`

[​](https://gogs.io/api-reference/repositories/get-contents#response-encoding)

encoding

string

[​](https://gogs.io/api-reference/repositories/get-contents#response-size)

size

integer

[​](https://gogs.io/api-reference/repositories/get-contents#response-name)

name

string

[​](https://gogs.io/api-reference/repositories/get-contents#response-path)

path

string

[​](https://gogs.io/api-reference/repositories/get-contents#response-content)

content

string

[​](https://gogs.io/api-reference/repositories/get-contents#response-sha)

sha

string

[​](https://gogs.io/api-reference/repositories/get-contents#response-url)

url

string

[​](https://gogs.io/api-reference/repositories/get-contents#response-git-url)

git\_url

string

[​](https://gogs.io/api-reference/repositories/get-contents#response-html-url)

html\_url

string

[​](https://gogs.io/api-reference/repositories/get-contents#response-download-url)

download\_url

string

[​](https://gogs.io/api-reference/repositories/get-contents#response-links)

\_links

object

Show child attributes

[Download archive](https://gogs.io/api-reference/repositories/download-archive) [Create or update a file](https://gogs.io/api-reference/repositories/create-or-update-a-file)

⌘I