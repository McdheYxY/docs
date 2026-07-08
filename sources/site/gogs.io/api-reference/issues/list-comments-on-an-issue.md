# Source: https://gogs.io/api-reference/issues/list-comments-on-an-issue

List comments on an issue

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues/{index}/comments \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "html_url": "<string>",
    "user": {
      "id": 123,
      "username": "<string>",
      "login": "<string>",
      "full_name": "<string>",
      "email": "jsmith@example.com",
      "avatar_url": "<string>"
    },
    "body": "<string>",
    "created_at": "2023-11-07T05:31:56Z",
    "updated_at": "2023-11-07T05:31:56Z"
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

issues

/

{index}

/

comments

List comments on an issue

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues/{index}/comments \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "html_url": "<string>",
    "user": {
      "id": 123,
      "username": "<string>",
      "login": "<string>",
      "full_name": "<string>",
      "email": "jsmith@example.com",
      "avatar_url": "<string>"
    },
    "body": "<string>",
    "created_at": "2023-11-07T05:31:56Z",
    "updated_at": "2023-11-07T05:31:56Z"
  }
]
```

#### Authorizations

[​](https://gogs.io/api-reference/issues/list-comments-on-an-issue#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/list-comments-on-an-issue#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/list-comments-on-an-issue#parameter-repo)

repo

string

required

Repository name

[​](https://gogs.io/api-reference/issues/list-comments-on-an-issue#parameter-index)

index

string

required

Issue index

#### Query Parameters

[​](https://gogs.io/api-reference/issues/list-comments-on-an-issue#parameter-since)

since

string

Only comments updated at or after this time (RFC 3339)

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/issues/list-comments-on-an-issue#response-items-id)

id

integer

[​](https://gogs.io/api-reference/issues/list-comments-on-an-issue#response-items-html-url)

html\_url

string

[​](https://gogs.io/api-reference/issues/list-comments-on-an-issue#response-items-user)

user

object

Show child attributes

[​](https://gogs.io/api-reference/issues/list-comments-on-an-issue#response-items-body)

body

string

[​](https://gogs.io/api-reference/issues/list-comments-on-an-issue#response-items-created-at)

created\_at

string<date-time>

[​](https://gogs.io/api-reference/issues/list-comments-on-an-issue#response-items-updated-at)

updated\_at

string<date-time>

[Edit an issue](https://gogs.io/api-reference/issues/edit-an-issue) [Create a comment](https://gogs.io/api-reference/issues/create-a-comment)

⌘I