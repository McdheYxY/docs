# Source: https://gogs.io/api-reference/issues/update-a-label

Update a label

cURL

```
curl --request PATCH \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/labels/{id} \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "name": "<string>",
  "color": "<string>"
}
'
```

200

```
{
  "id": 123,
  "name": "<string>",
  "color": "<string>",
  "url": "<string>"
}
```

PATCH

/

repos

/

{owner}

/

{repo}

/

labels

/

{id}

Update a label

cURL

```
curl --request PATCH \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/labels/{id} \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "name": "<string>",
  "color": "<string>"
}
'
```

200

```
{
  "id": 123,
  "name": "<string>",
  "color": "<string>",
  "url": "<string>"
}
```

#### Authorizations

[​](https://gogs.io/api-reference/issues/update-a-label#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/update-a-label#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/update-a-label#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/issues/update-a-label#parameter-id)

id

string

required

Label ID

#### Body

application/json

[​](https://gogs.io/api-reference/issues/update-a-label#body-name)

name

string

[​](https://gogs.io/api-reference/issues/update-a-label#body-color)

color

string

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/issues/update-a-label#response-id)

id

integer

[​](https://gogs.io/api-reference/issues/update-a-label#response-name)

name

string

[​](https://gogs.io/api-reference/issues/update-a-label#response-color)

color

string

[​](https://gogs.io/api-reference/issues/update-a-label#response-url)

url

string

[Get a single label](https://gogs.io/api-reference/issues/get-a-single-label) [Delete a label](https://gogs.io/api-reference/issues/delete-a-label)

Ctrl+I