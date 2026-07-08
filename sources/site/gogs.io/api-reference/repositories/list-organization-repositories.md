# Source: https://gogs.io/api-reference/repositories/list-organization-repositories

List organization repositories

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/orgs/{orgname}/repos \
  --header 'Authorization: <api-key>'
```

200

```
[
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
]
```

GET

/

orgs

/

{orgname}

/

repos

List organization repositories

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/orgs/{orgname}/repos \
  --header 'Authorization: <api-key>'
```

200

```
[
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
]
```

#### Authorizations

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#parameter-orgname)

orgname

string

required

Organization name

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-id)

id

integer

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-owner)

owner

object

Show child attributes

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-name)

name

string

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-full-name)

full\_name

string

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-description)

description

string

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-private)

private

boolean

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-fork)

fork

boolean

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-parent)

parent

object

Present when fork is true

Show child attributes

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-empty)

empty

boolean

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-mirror)

mirror

boolean

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-size)

size

integer

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-html-url)

html\_url

string

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-ssh-url)

ssh\_url

string

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-clone-url)

clone\_url

string

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-website)

website

string

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-stars-count)

stars\_count

integer

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-forks-count)

forks\_count

integer

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-watchers-count)

watchers\_count

integer

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-open-issues-count)

open\_issues\_count

integer

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-default-branch)

default\_branch

string

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-created-at)

created\_at

string<date-time>

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-updated-at)

updated\_at

string<date-time>

[​](https://gogs.io/api-reference/repositories/list-organization-repositories#response-items-permissions)

permissions

object

Show child attributes

[List user repositories](https://gogs.io/api-reference/repositories/list-user-repositories) [Create a repository in an organization](https://gogs.io/api-reference/repositories/create-a-repository-in-an-organization)

⌘I