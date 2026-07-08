# Source: https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-collaborator

Add a collaborator

cURL

```
curl --request PUT \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/collaborators/{collaborator} \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "permission": "write"
}
'
```

PUT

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

Add a collaborator

cURL

```
curl --request PUT \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/collaborators/{collaborator} \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "permission": "write"
}
'
```

#### Authorizations

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-collaborator#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-collaborator#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-collaborator#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-collaborator#parameter-collaborator)

collaborator

string

required

Collaborator username

#### Body

application/json

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-collaborator#body-permission)

permission

enum<string>

default:write

Available options:

`read`,

`write`,

`admin`

#### Response

204

Collaborator has been added.

[Check if a user is a collaborator](https://gogs.io/api-reference/collaborators-and-deploy-keys/check-if-user-is-collaborator) [Remove a collaborator](https://gogs.io/api-reference/collaborators-and-deploy-keys/remove-a-collaborator)

⌘I