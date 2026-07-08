# Source: https://gogs.io/api-reference/webhooks/delete-a-hook

Delete a hook

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/hooks/{id} \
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

hooks

/

{id}

Delete a hook

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/hooks/{id} \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/webhooks/delete-a-hook#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/webhooks/delete-a-hook#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/webhooks/delete-a-hook#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/webhooks/delete-a-hook#parameter-id)

id

string

required

Hook ID

#### Response

204

The resource has been successfully deleted.

[Edit a hook](https://gogs.io/api-reference/webhooks/edit-a-hook) [List user issues](https://gogs.io/api-reference/issues/list-user-issues)

⌘I