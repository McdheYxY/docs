# Source: https://gogs.io/api-reference/issues/delete-a-comment

Delete a comment

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues/{index}/comments/{id} \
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

issues

/

{index}

/

comments

/

{id}

Delete a comment

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues/{index}/comments/{id} \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/issues/delete-a-comment#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/delete-a-comment#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/delete-a-comment#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/issues/delete-a-comment#parameter-index)

index

string

required

Issue index

[​](https://gogs.io/api-reference/issues/delete-a-comment#parameter-id)

id

string

required

Comment ID

#### Response

204

The resource has been successfully deleted.

[Edit a comment](https://gogs.io/api-reference/issues/edit-a-comment) [List all labels for a repository](https://gogs.io/api-reference/issues/list-all-labels-for-a-repository)

⌘I