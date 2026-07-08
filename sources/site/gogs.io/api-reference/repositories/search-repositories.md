# Source: https://gogs.io/api-reference/repositories/search-repositories

Search repositories

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/search \
  --header 'Authorization: <api-key>'
```

200

```
{
  "data": [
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
  ],
  "ok": true
}
```

GET

/

repos

/

search

Search repositories

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/search \
  --header 'Authorization: <api-key>'
```

200

```
{
  "data": [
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
  ],
  "ok": true
}
```

#### Authorizations

[​](https://gogs.io/api-reference/repositories/search-repositories#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Query Parameters

[​](https://gogs.io/api-reference/repositories/search-repositories#parameter-q)

q

string

required

Search keyword

[​](https://gogs.io/api-reference/repositories/search-repositories#parameter-uid)

uid

integer

User ID to filter by

[​](https://gogs.io/api-reference/repositories/search-repositories#parameter-limit)

limit

integer

default:10

Max results

[​](https://gogs.io/api-reference/repositories/search-repositories#parameter-page)

page

integer

default:1

Page number

#### Response

200 - application/json

Success

[​](https://gogs.io/api-reference/repositories/search-repositories#response-data)

data

object\[\]

Show child attributes

[​](https://gogs.io/api-reference/repositories/search-repositories#response-ok)

ok

boolean

[Introduction](https://gogs.io/api-reference/introduction) [List your repositories](https://gogs.io/api-reference/repositories/list-your-repositories)

⌘I