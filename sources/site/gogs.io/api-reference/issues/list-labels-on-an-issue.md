# Source: https://gogs.io/api-reference/issues/list-labels-on-an-issue

List labels on an issue

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues/{index}/labels \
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

issues

/

{index}

/

labels

List labels on an issue

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues/{index}/labels \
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

[​](https://gogs.io/api-reference/issues/list-labels-on-an-issue#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/list-labels-on-an-issue#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/list-labels-on-an-issue#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/issues/list-labels-on-an-issue#parameter-index)

index

string

required

Issue index

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/issues/list-labels-on-an-issue#response-items-id)

id

integer

[​](https://gogs.io/api-reference/issues/list-labels-on-an-issue#response-items-name)

name

string

[​](https://gogs.io/api-reference/issues/list-labels-on-an-issue#response-items-color)

color

string

[​](https://gogs.io/api-reference/issues/list-labels-on-an-issue#response-items-url)

url

string

[Delete a label](https://gogs.io/api-reference/issues/delete-a-label) [Add labels to an issue](https://gogs.io/api-reference/issues/add-labels-to-an-issue)

⌘I