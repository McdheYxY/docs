# Source: https://gogs.io/api-reference/repositories/download-archive

Download archive

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/archive/{archive} \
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

archive

/

{archive}

Download archive

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/archive/{archive} \
  --header 'Authorization: <api-key>'
```

200

```
"<string>"
```

#### Authorizations

[​](https://gogs.io/api-reference/repositories/download-archive#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/repositories/download-archive#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/repositories/download-archive#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/repositories/download-archive#parameter-archive)

archive

string

required

Ref and format, e.g. master.zip or master.tar.gz

#### Response

200

application/octet-stream

Archive file

The response is of type `file`.

[Download raw content](https://gogs.io/api-reference/repositories/download-raw-content) [Get contents](https://gogs.io/api-reference/repositories/get-contents)

Ctrl+I