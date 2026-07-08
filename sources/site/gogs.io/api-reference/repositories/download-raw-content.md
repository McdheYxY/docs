# Source: https://gogs.io/api-reference/repositories/download-raw-content

Download raw content

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/raw/{ref}/{filepath} \
  --header 'Authorization: <api-key>'
```

200

```
"<string>"
```

GET

/

repos

/

{owner}

/

{repo}

/

raw

/

{ref}

/

{filepath}

Download raw content

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/raw/{ref}/{filepath} \
  --header 'Authorization: <api-key>'
```

200

```
"<string>"
```

#### Authorizations

[​](https://gogs.io/api-reference/repositories/download-raw-content#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/repositories/download-raw-content#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/repositories/download-raw-content#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/repositories/download-raw-content#parameter-ref)

ref

string

required

Branch, tag, or commit

[​](https://gogs.io/api-reference/repositories/download-raw-content#parameter-filepath)

filepath

string

required

File path

#### Response

200

text/plain

Raw file content

The response is of type `string`.

[Get a single commit](https://gogs.io/api-reference/repositories/get-a-single-commit) [Download archive](https://gogs.io/api-reference/repositories/download-archive)

⌘I