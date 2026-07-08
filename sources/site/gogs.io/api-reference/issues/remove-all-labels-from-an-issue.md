# Source: https://gogs.io/api-reference/issues/remove-all-labels-from-an-issue

Remove all labels from an issue

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues/{index}/labels \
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

Remove all labels from an issue

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues/{index}/labels \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/issues/remove-all-labels-from-an-issue#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/remove-all-labels-from-an-issue#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/remove-all-labels-from-an-issue#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/issues/remove-all-labels-from-an-issue#parameter-index)

index

string

required

Issue index

#### Response

204

The resource has been successfully deleted.

[Replace all labels for an issue](https://gogs.io/api-reference/issues/replace-all-labels-for-an-issue) [Remove a label from an issue](https://gogs.io/api-reference/issues/remove-a-label-from-an-issue)

⌘I