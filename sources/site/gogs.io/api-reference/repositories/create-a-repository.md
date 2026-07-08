# Source: https://gogs.io/api-reference/repositories/create-a-repository

Create a repository

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/user/repos \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "name": "<string>",
  "description": "<string>",
  "private": false,
  "auto_init": false,
  "gitignores": "<string>",
  "license": "<string>",
  "readme": "Default"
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

user

/

repos

Create a repository

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/user/repos \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "name": "<string>",
  "description": "<string>",
  "private": false,
  "auto_init": false,
  "gitignores": "<string>",
  "license": "<string>",
  "readme": "Default"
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

[​](https://gogs.io/api-reference/repositories/create-a-repository#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Body

application/json

[​](https://gogs.io/api-reference/repositories/create-a-repository#body-name)

name

string

required

[​](https://gogs.io/api-reference/repositories/create-a-repository#body-description)

description

string

[​](https://gogs.io/api-reference/repositories/create-a-repository#body-private)

private

boolean

default:false

[​](https://gogs.io/api-reference/repositories/create-a-repository#body-auto-init)

auto\_init

boolean

default:false

[​](https://gogs.io/api-reference/repositories/create-a-repository#body-gitignores)

gitignores

string

[​](https://gogs.io/api-reference/repositories/create-a-repository#body-license)

license

string

[​](https://gogs.io/api-reference/repositories/create-a-repository#body-readme)

readme

string

default:Default

#### Response

201

application/json

Created

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-id)

id

integer

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-owner)

owner

object

Show child attributes

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-name)

name

string

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-full-name)

full\_name

string

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-description)

description

string

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-private)

private

boolean

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-fork)

fork

boolean

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-parent)

parent

object

Present when fork is true

Show child attributes

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-empty)

empty

boolean

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-mirror)

mirror

boolean

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-size)

size

integer

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-html-url)

html\_url

string

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-ssh-url)

ssh\_url

string

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-clone-url)

clone\_url

string

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-website)

website

string

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-stars-count)

stars\_count

integer

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-forks-count)

forks\_count

integer

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-watchers-count)

watchers\_count

integer

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-open-issues-count)

open\_issues\_count

integer

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-default-branch)

default\_branch

string

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-created-at)

created\_at

string<date-time>

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-updated-at)

updated\_at

string<date-time>

[​](https://gogs.io/api-reference/repositories/create-a-repository#response-permissions)

permissions

object

Show child attributes

[List your repositories](https://gogs.io/api-reference/repositories/list-your-repositories) [List user repositories](https://gogs.io/api-reference/repositories/list-user-repositories)

Ctrl+I