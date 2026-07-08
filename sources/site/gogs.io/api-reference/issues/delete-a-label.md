# Source: https://gogs.io/api-reference/issues/delete-a-label

Delete a label

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/labels/{id} \
  --header 'Authorization: <api-key>'
```

DELETE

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

Delete a label

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/labels/{id} \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/issues/delete-a-label#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/delete-a-label#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/delete-a-label#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/issues/delete-a-label#parameter-id)

id

string

required

Label ID

#### Response

204

The resource has been successfully deleted.

[Update a label](https://gogs.io/api-reference/issues/update-a-label) [List labels on an issue](https://gogs.io/api-reference/issues/list-labels-on-an-issue)

⌘I