# Source: https://gogs.io/api-reference/issues/add-labels-to-an-issue

Add labels to an issue

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues/{index}/labels \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "labels": [
    123
  ]
}
'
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

POST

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

Add labels to an issue

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues/{index}/labels \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "labels": [
    123
  ]
}
'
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

[​](https://gogs.io/api-reference/issues/add-labels-to-an-issue#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/add-labels-to-an-issue#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/add-labels-to-an-issue#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/issues/add-labels-to-an-issue#parameter-index)

index

string

required

Issue index

#### Body

application/json

[​](https://gogs.io/api-reference/issues/add-labels-to-an-issue#body-labels)

labels

integer\[\]

required

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/issues/add-labels-to-an-issue#response-items-id)

id

integer

[​](https://gogs.io/api-reference/issues/add-labels-to-an-issue#response-items-name)

name

string

[​](https://gogs.io/api-reference/issues/add-labels-to-an-issue#response-items-color)

color

string

[​](https://gogs.io/api-reference/issues/add-labels-to-an-issue#response-items-url)

url

string

[List labels on an issue](https://gogs.io/api-reference/issues/list-labels-on-an-issue) [Replace all labels for an issue](https://gogs.io/api-reference/issues/replace-all-labels-for-an-issue)

⌘I