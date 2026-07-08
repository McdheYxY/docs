# Source: https://gogs.io/api-reference/collaborators-and-deploy-keys/check-if-user-is-collaborator

Check if a user is a collaborator

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/collaborators/{collaborator} \
  --header 'Authorization: <api-key>'
```

GET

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

Check if a user is a collaborator

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/collaborators/{collaborator} \
  --header 'Authorization: <api-key>'
```

#### Authorizations

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/check-if-user-is-collaborator#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/check-if-user-is-collaborator#parameter-owner)

owner

string

required

Owner of the repository

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/check-if-user-is-collaborator#parameter-repo)

repo

string

required

Name of the repository

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/check-if-user-is-collaborator#parameter-collaborator)

collaborator

string

required

Username to check

#### Response

204

User is a collaborator.

[List collaborators](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-collaborators) [Add a collaborator](https://gogs.io/api-reference/collaborators-and-deploy-keys/add-a-collaborator)

Ctrl+I