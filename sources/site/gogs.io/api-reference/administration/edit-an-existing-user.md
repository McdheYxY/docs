# Source: https://gogs.io/api-reference/administration/edit-an-existing-user

Edit an existing user

cURL

```
curl --request PATCH \
  --url https://gogs.example.com/api/v1/admin/users/{username} \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "email": "jsmith@example.com",
  "source_id": 123,
  "login_name": "<string>",
  "full_name": "<string>",
  "password": "<string>",
  "website": "<string>",
  "location": "<string>",
  "active": true,
  "admin": true,
  "allow_git_hook": true,
  "allow_import_local": true,
  "max_repo_creation": 123
}
'
```

200

```
{
  "id": 123,
  "username": "<string>",
  "login": "<string>",
  "full_name": "<string>",
  "email": "jsmith@example.com",
  "avatar_url": "<string>"
}
```

PATCH

/

admin

/

users

/

{username}

Edit an existing user

cURL

```
curl --request PATCH \
  --url https://gogs.example.com/api/v1/admin/users/{username} \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "email": "jsmith@example.com",
  "source_id": 123,
  "login_name": "<string>",
  "full_name": "<string>",
  "password": "<string>",
  "website": "<string>",
  "location": "<string>",
  "active": true,
  "admin": true,
  "allow_git_hook": true,
  "allow_import_local": true,
  "max_repo_creation": 123
}
'
```

200

```
{
  "id": 123,
  "username": "<string>",
  "login": "<string>",
  "full_name": "<string>",
  "email": "jsmith@example.com",
  "avatar_url": "<string>"
}
```

#### Authorizations

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#parameter-username)

username

string

required

Username

#### Body

application/json

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#body-email)

email

string<email>

required

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#body-source-id)

source\_id

integer

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#body-login-name)

login\_name

string

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#body-full-name)

full\_name

string

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#body-password)

password

string

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#body-website)

website

string

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#body-location)

location

string

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#body-active)

active

boolean

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#body-admin)

admin

boolean

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#body-allow-git-hook)

allow\_git\_hook

boolean

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#body-allow-import-local)

allow\_import\_local

boolean

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#body-max-repo-creation)

max\_repo\_creation

integer

Maximum number of repositories the user can create. -1 means no limit.

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#response-id)

id

integer

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#response-username)

username

string

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#response-login)

login

string

Alias of username for GitHub API compatibility

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#response-full-name)

full\_name

string

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#response-email)

email

string<email>

[​](https://gogs.io/api-reference/administration/edit-an-existing-user#response-avatar-url)

avatar\_url

string

[Create a new user](https://gogs.io/api-reference/administration/create-a-new-user) [Delete a user](https://gogs.io/api-reference/administration/delete-a-user)

⌘I