# Source: https://gogs.io/api-reference/issues/create-a-label

Create a label

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/labels \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "name": "<string>",
  "color": "<string>"
}
'
```

201

```
{
  "id": 123,
  "name": "<string>",
  "color": "<string>",
  "url": "<string>"
}
```

POST

/

repos

/

{owner}

/

{repo}

/

labels

Create a label

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/labels \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "name": "<string>",
  "color": "<string>"
}
'
```

201

```
{
  "id": 123,
  "name": "<string>",
  "color": "<string>",
  "url": "<string>"
}
```

#### Authorizations

[​](https://gogs.io/api-reference/issues/create-a-label#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/create-a-label#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/create-a-label#parameter-repo)

repo

string

required

Repository name

#### Body

application/json

[​](https://gogs.io/api-reference/issues/create-a-label#body-name)

name

string

required

[​](https://gogs.io/api-reference/issues/create-a-label#body-color)

color

string

required

Hex color code with leading #

#### Response

201

application/json

Created

[​](https://gogs.io/api-reference/issues/create-a-label#response-id)

id

integer

[​](https://gogs.io/api-reference/issues/create-a-label#response-name)

name

string

[​](https://gogs.io/api-reference/issues/create-a-label#response-color)

color

string

[​](https://gogs.io/api-reference/issues/create-a-label#response-url)

url

string

[List all labels for a repository](https://gogs.io/api-reference/issues/list-all-labels-for-a-repository) [Get a single label](https://gogs.io/api-reference/issues/get-a-single-label)

⌘I