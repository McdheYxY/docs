# Source: https://gogs.io/api-reference/repositories/migrate-a-repository

Migrate a repository

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/repos/migrate \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "clone_addr": "<string>",
  "uid": 123,
  "repo_name": "<string>",
  "auth_username": "<string>",
  "auth_password": "<string>",
  "mirror": false,
  "private": false,
  "description": "<string>"
}
'
```

201

```
{
  "id": 123,
  "owner": {
    "id": 123,
    "username": "<string>",
    "login": "<string>",
    "full_name": "<string>",
    "email": "jsmith@example.com",
    "avatar_url": "<string>"
  },
  "name": "<string>",
  "full_name": "<string>",
  "description": "<string>",
  "private": true,
  "fork": true,
  "parent": "<unknown>",
  "empty": true,
  "mirror": true,
  "size": 123,
  "html_url": "<string>",
  "ssh_url": "<string>",
  "clone_url": "<string>",
  "website": "<string>",
  "stars_count": 123,
  "forks_count": 123,
  "watchers_count": 123,
  "open_issues_count": 123,
  "default_branch": "<string>",
  "created_at": "2023-11-07T05:31:56Z",
  "updated_at": "2023-11-07T05:31:56Z",
  "permissions": {
    "admin": true,
    "push": true,
    "pull": true
  }
}
```

POST

/

repos

/

migrate

Migrate a repository

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/repos/migrate \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "clone_addr": "<string>",
  "uid": 123,
  "repo_name": "<string>",
  "auth_username": "<string>",
  "auth_password": "<string>",
  "mirror": false,
  "private": false,
  "description": "<string>"
}
'
```

201

```
{
  "id": 123,
  "owner": {
    "id": 123,
    "username": "<string>",
    "login": "<string>",
    "full_name": "<string>",
    "email": "jsmith@example.com",
    "avatar_url": "<string>"
  },
  "name": "<string>",
  "full_name": "<string>",
  "description": "<string>",
  "private": true,
  "fork": true,
  "parent": "<unknown>",
  "empty": true,
  "mirror": true,
  "size": 123,
  "html_url": "<string>",
  "ssh_url": "<string>",
  "clone_url": "<string>",
  "website": "<string>",
  "stars_count": 123,
  "forks_count": 123,
  "watchers_count": 123,
  "open_issues_count": 123,
  "default_branch": "<string>",
  "created_at": "2023-11-07T05:31:56Z",
  "updated_at": "2023-11-07T05:31:56Z",
  "permissions": {
    "admin": true,
    "push": true,
    "pull": true
  }
}
```

#### Authorizations

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Body

application/json

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#body-clone-addr)

clone\_addr

string

required

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#body-uid)

uid

integer

required

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#body-repo-name)

repo\_name

string

required

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#body-auth-username)

auth\_username

string

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#body-auth-password)

auth\_password

string

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#body-mirror)

mirror

boolean

default:false

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#body-private)

private

boolean

default:false

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#body-description)

description

string

#### Response

201

application/json

Created

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-id)

id

integer

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-owner)

owner

object

Show child attributes

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-name)

name

string

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-full-name)

full\_name

string

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-description)

description

string

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-private)

private

boolean

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-fork)

fork

boolean

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-parent)

parent

object

Present when fork is true

Show child attributes

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-empty)

empty

boolean

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-mirror)

mirror

boolean

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-size)

size

integer

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-html-url)

html\_url

string

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-ssh-url)

ssh\_url

string

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-clone-url)

clone\_url

string

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-website)

website

string

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-stars-count)

stars\_count

integer

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-forks-count)

forks\_count

integer

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-watchers-count)

watchers\_count

integer

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-open-issues-count)

open\_issues\_count

integer

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-default-branch)

default\_branch

string

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-created-at)

created\_at

string<date-time>

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-updated-at)

updated\_at

string<date-time>

[​](https://gogs.io/api-reference/repositories/migrate-a-repository#response-permissions)

permissions

object

Show child attributes

[Create a repository in an organization](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization) [Get a repository](https://gogs.io/api-reference/repositories/get-a-repository)

⌘I