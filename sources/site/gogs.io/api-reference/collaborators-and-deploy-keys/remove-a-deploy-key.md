# Source: https://gogs.io/api-reference/collaborators-and-deploy-keys/remove-a-deploy-key

Remove a deploy key

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/keys/{id} \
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

keys

/

{id}

Remove a deploy key

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/keys/{id} \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/remove-a-deploy-key#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/remove-a-deploy-key#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/remove-a-deploy-key#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/remove-a-deploy-key#parameter-id)

id

string

required

Key ID

#### Response

204

The resource has been successfully deleted.

[Get a deploy key](https://gogs.io/api-reference/collaborators-and-deploy-keys/get-a-deploy-key) [List releases](https://gogs.io/api-reference/releases/list-releases)

⌘I