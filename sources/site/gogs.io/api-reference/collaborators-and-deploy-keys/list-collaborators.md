# Source: https://gogs.io/api-reference/collaborators-and-deploy-keys/list-collaborators

List collaborators

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/collaborators \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "username": "<string>",
    "login": "<string>",
    "full_name": "<string>",
    "email": "jsmith@example.com",
    "avatar_url": "<string>",
    "permissions": {
      "admin": true,
      "push": true,
      "pull": true
    }
  }
]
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

List collaborators

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/collaborators \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "username": "<string>",
    "login": "<string>",
    "full_name": "<string>",
    "email": "jsmith@example.com",
    "avatar_url": "<string>",
    "permissions": {
      "admin": true,
      "push": true,
      "pull": true
    }
  }
]
```

#### Authorizations

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-collaborators#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-collaborators#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-collaborators#parameter-repo)

repo

string

required

Repository name

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-collaborators#response-items-id)

id

integer

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-collaborators#response-items-username)

username

string

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-collaborators#response-items-login)

login

string

Alias of username for GitHub API compatibility

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-collaborators#response-items-full-name)

full\_name

string

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-collaborators#response-items-email)

email

string<email>

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-collaborators#response-items-avatar-url)

avatar\_url

string

[​](https://gogs.io/api-reference/collaborators-and-deploy-keys/list-collaborators#response-items-permissions)

permissions

object

Show child attributes

[Get editorconfig definition](https://gogs.io/api-reference/repositories/get-editorconfig-definition) [Check if a user is a collaborator](https://gogs.io/api-reference/collaborators-and-deploy-keys/check-if-user-is-collaborator)

⌘I