# Source: https://gogs.io/api-reference/repositories/list-user-repositories

List user repositories

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/users/{username}/repos \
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

users

/

{username}

/

repos

List user repositories

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/users/{username}/repos \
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

[​](https://gogs.io/api-reference/repositories/list-user-repositories#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/repositories/list-user-repositories#parameter-username)

username

string

required

Username

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-id)

id

integer

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-owner)

owner

object

Show child attributes

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-name)

name

string

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-full-name)

full\_name

string

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-description)

description

string

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-private)

private

boolean

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-fork)

fork

boolean

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-parent)

parent

object

Present when fork is true

Show child attributes

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-empty)

empty

boolean

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-mirror)

mirror

boolean

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-size)

size

integer

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-html-url)

html\_url

string

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-ssh-url)

ssh\_url

string

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-clone-url)

clone\_url

string

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-website)

website

string

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-stars-count)

stars\_count

integer

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-forks-count)

forks\_count

integer

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-watchers-count)

watchers\_count

integer

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-open-issues-count)

open\_issues\_count

integer

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-default-branch)

default\_branch

string

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-created-at)

created\_at

string<date-time>

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-updated-at)

updated\_at

string<date-time>

[​](https://gogs.io/api-reference/repositories/list-user-repositories#response-items-permissions)

permissions

object

Show child attributes

[Create a repository](https://gogs.io/api-reference/repositories/create-a-repository) [List organization repositories](https://gogs.io/api-reference/repositories/list-organization-repositories)

⌘I