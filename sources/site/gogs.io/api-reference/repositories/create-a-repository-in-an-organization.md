# Source: https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization

Create a repository in an organization

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/org/{org}/repos \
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

org

/

{org}

/

repos

Create a repository in an organization

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/org/{org}/repos \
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

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#parameter-org)

org

string

required

Organization name

#### Body

application/json

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#body-name)

name

string

required

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#body-description)

description

string

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#body-private)

private

boolean

default:false

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#body-auto-init)

auto\_init

boolean

default:false

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#body-gitignores)

gitignores

string

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#body-license)

license

string

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#body-readme)

readme

string

default:Default

#### Response

201

application/json

Created

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-id)

id

integer

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-owner)

owner

object

Show child attributes

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-name)

name

string

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-full-name)

full\_name

string

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-description)

description

string

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-private)

private

boolean

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-fork)

fork

boolean

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-parent)

parent

object

Present when fork is true

Show child attributes

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-empty)

empty

boolean

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-mirror)

mirror

boolean

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-size)

size

integer

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-html-url)

html\_url

string

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-ssh-url)

ssh\_url

string

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-clone-url)

clone\_url

string

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-website)

website

string

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-stars-count)

stars\_count

integer

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-forks-count)

forks\_count

integer

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-watchers-count)

watchers\_count

integer

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-open-issues-count)

open\_issues\_count

integer

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-default-branch)

default\_branch

string

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-created-at)

created\_at

string<date-time>

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-updated-at)

updated\_at

string<date-time>

[​](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization#response-permissions)

permissions

object

Show child attributes

[List organization repositories](https://gogs.io/api-reference/repositories/list-organization-repositories) [Migrate a repository](https://gogs.io/api-reference/repositories/migrate-a-repository)

⌘I