# Source: https://gogs.io/api-reference/administration/create-a-repository-for-a-user

Create a repository for a user

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/admin/users/{username}/repos \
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

admin

/

users

/

{username}

/

repos

Create a repository for a user

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/admin/users/{username}/repos \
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

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#parameter-username)

username

string

required

Username

#### Body

application/json

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#body-name)

name

string

required

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#body-description)

description

string

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#body-private)

private

boolean

default:false

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#body-auto-init)

auto\_init

boolean

default:false

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#body-gitignores)

gitignores

string

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#body-license)

license

string

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#body-readme)

readme

string

default:Default

#### Response

201

application/json

Created

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-id)

id

integer

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-owner)

owner

object

Show child attributes

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-name)

name

string

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-full-name)

full\_name

string

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-description)

description

string

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-private)

private

boolean

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-fork)

fork

boolean

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-parent)

parent

object

Present when fork is true

Show child attributes

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-empty)

empty

boolean

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-mirror)

mirror

boolean

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-size)

size

integer

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-html-url)

html\_url

string

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-ssh-url)

ssh\_url

string

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-clone-url)

clone\_url

string

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-website)

website

string

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-stars-count)

stars\_count

integer

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-forks-count)

forks\_count

integer

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-watchers-count)

watchers\_count

integer

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-open-issues-count)

open\_issues\_count

integer

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-default-branch)

default\_branch

string

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-created-at)

created\_at

string<date-time>

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-updated-at)

updated\_at

string<date-time>

[​](https://gogs.io/api-reference/administration/create-a-repository-for-a-user#response-permissions)

permissions

object

Show child attributes

[Create a public key for a user](https://gogs.io/api-reference/administration/create-a-public-key-for-a-user) [Create an organization](https://gogs.io/api-reference/administration/create-an-organization)

⌘I