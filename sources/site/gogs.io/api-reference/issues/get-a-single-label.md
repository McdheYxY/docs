# Source: https://gogs.io/api-reference/issues/get-a-single-label

Get a single label

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/labels/{id} \
  --header 'Authorization: <api-key>'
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

GET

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

Get a single label

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/labels/{id} \
  --header 'Authorization: <api-key>'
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

[​](https://gogs.io/api-reference/issues/get-a-single-label#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/get-a-single-label#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/get-a-single-label#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/issues/get-a-single-label#parameter-id)

id

string

required

Label ID

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/issues/get-a-single-label#response-id)

id

integer

[​](https://gogs.io/api-reference/issues/get-a-single-label#response-name)

name

string

[​](https://gogs.io/api-reference/issues/get-a-single-label#response-color)

color

string

[​](https://gogs.io/api-reference/issues/get-a-single-label#response-url)

url

string

[Create a label](https://gogs.io/api-reference/issues/create-a-label) [Update a label](https://gogs.io/api-reference/issues/update-a-label)

⌘I