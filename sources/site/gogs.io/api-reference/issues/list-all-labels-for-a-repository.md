# Source: https://gogs.io/api-reference/issues/list-all-labels-for-a-repository

List all labels for a repository

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/labels \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "name": "<string>",
    "color": "<string>",
    "url": "<string>"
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

labels

List all labels for a repository

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/labels \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "name": "<string>",
    "color": "<string>",
    "url": "<string>"
  }
]
```

#### Authorizations

[​](https://gogs.io/api-reference/issues/list-all-labels-for-a-repository#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/list-all-labels-for-a-repository#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/list-all-labels-for-a-repository#parameter-repo)

repo

string

required

Repository name

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/issues/list-all-labels-for-a-repository#response-items-id)

id

integer

[​](https://gogs.io/api-reference/issues/list-all-labels-for-a-repository#response-items-name)

name

string

[​](https://gogs.io/api-reference/issues/list-all-labels-for-a-repository#response-items-color)

color

string

[​](https://gogs.io/api-reference/issues/list-all-labels-for-a-repository#response-items-url)

url

string

[Delete a comment](https://gogs.io/api-reference/issues/delete-a-comment) [Create a label](https://gogs.io/api-reference/issues/create-a-label)

⌘I