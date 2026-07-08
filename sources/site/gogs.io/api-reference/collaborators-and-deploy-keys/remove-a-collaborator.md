# Source: https://gogs.io/api-reference/collaborators-and-deploy-keys/remove-a-collaborator

Remove a collaborator

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/collaborators/{collaborator} \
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

collaborators

/

{collaborator}

Remove a collaborator

cURL

```
curl --request DELETE \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/collaborators/{collaborator} \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/remove-a-collaborator#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/remove-a-collaborator#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/remove-a-collaborator#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/remove-a-collaborator#parameter-collaborator)

collaborator

string

required

Collaborator username

#### Response

204

The resource has been successfully deleted.

[Add a collaborator](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-collaborator) [List deploy keys](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-deploy-keys)

Ctrl+I