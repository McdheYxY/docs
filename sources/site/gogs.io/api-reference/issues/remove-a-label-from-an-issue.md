# Source: https://gogs.io/api-reference/issues/remove-a-label-from-an-issue

Remove a label from an issue

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues/{index}/labels/{id} \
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

labels

/

{id}

Remove a label from an issue

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues/{index}/labels/{id} \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/issues/remove-a-label-from-an-issue#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/remove-a-label-from-an-issue#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/remove-a-label-from-an-issue#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/issues/remove-a-label-from-an-issue#parameter-index)

index

string

required

Issue index

[​](https://gogs.io/api-reference/issues/remove-a-label-from-an-issue#parameter-id)

id

string

required

Label ID

#### Response

204

The resource has been successfully deleted.

[Remove all labels from an issue](https://gogs.io/api-reference/issues/remove-all-labels-from-an-issue) [List milestones for a repository](https://gogs.io/api-reference/issues/list-milestones-for-a-repository)

⌘I