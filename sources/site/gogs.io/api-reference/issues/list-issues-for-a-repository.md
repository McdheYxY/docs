# Source: https://gogs.io/api-reference/issues/list-issues-for-a-repository

List issues for a repository

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "number": 123,
    "title": "<string>",
    "body": "<string>",
    "user": {
      "id": 123,
      "username": "<string>",
      "login": "<string>",
      "full_name": "<string>",
      "email": "jsmith@example.com",
      "avatar_url": "<string>"
    },
    "labels": [
      {
        "id": 123,
        "name": "<string>",
        "color": "<string>",
        "url": "<string>"
      }
    ],
    "assignee": {
      "id": 123,
      "username": "<string>",
      "login": "<string>",
      "full_name": "<string>",
      "email": "jsmith@example.com",
      "avatar_url": "<string>"
    },
    "milestone": {
      "id": 123,
      "title": "<string>",
      "description": "<string>",
      "open_issues": 123,
      "closed_issues": 123,
      "closed_at": "2023-11-07T05:31:56Z",
      "due_on": "2023-11-07T05:31:56Z"
    },
    "comments": 123,
    "pull_request": {},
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

List issues for a repository

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues \
  --header 'Authorization: <api-key>'
```

200

```
[
  {
    "id": 123,
    "number": 123,
    "title": "<string>",
    "body": "<string>",
    "user": {
      "id": 123,
      "username": "<string>",
      "login": "<string>",
      "full_name": "<string>",
      "email": "jsmith@example.com",
      "avatar_url": "<string>"
    },
    "labels": [
      {
        "id": 123,
        "name": "<string>",
        "color": "<string>",
        "url": "<string>"
      }
    ],
    "assignee": {
      "id": 123,
      "username": "<string>",
      "login": "<string>",
      "full_name": "<string>",
      "email": "jsmith@example.com",
      "avatar_url": "<string>"
    },
    "milestone": {
      "id": 123,
      "title": "<string>",
      "description": "<string>",
      "open_issues": 123,
      "closed_issues": 123,
      "closed_at": "2023-11-07T05:31:56Z",
      "due_on": "2023-11-07T05:31:56Z"
    },
    "comments": 123,
    "pull_request": {},
    "created_at": "2023-11-07T05:31:56Z",
    "updated_at": "2023-11-07T05:31:56Z"
  }
]
```

#### Authorizations

[​](https://gogs.io/api-reference/issues/list-issues-for-a-repository#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/list-issues-for-a-repository#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/list-issues-for-a-repository#parameter-repo)

repo

string

required

Repository name

#### Response

200

application/json

Success

[​](https://gogs.io/api-reference/issues/list-issues-for-a-repository#response-items-id)

id

integer

[​](https://gogs.io/api-reference/issues/list-issues-for-a-repository#response-items-number)

number

integer

[​](https://gogs.io/api-reference/issues/list-issues-for-a-repository#response-items-state)

state

enum<string>

Available options:

`open`,

`closed`

[​](https://gogs.io/api-reference/issues/list-issues-for-a-repository#response-items-title)

title

string

[​](https://gogs.io/api-reference/issues/list-issues-for-a-repository#response-items-body)

body

string

[​](https://gogs.io/api-reference/issues/list-issues-for-a-repository#response-items-user)

user

object

Show child attributes

[​](https://gogs.io/api-reference/issues/list-issues-for-a-repository#response-items-labels)

labels

object\[\]

Show child attributes

[​](https://gogs.io/api-reference/issues/list-issues-for-a-repository#response-items-assignee-one-of-0)

assignee

object | null

Show child attributes

[​](https://gogs.io/api-reference/issues/list-issues-for-a-repository#response-items-milestone-one-of-0)

milestone

object | null

Show child attributes

[​](https://gogs.io/api-reference/issues/list-issues-for-a-repository#response-items-comments)

comments

integer

[​](https://gogs.io/api-reference/issues/list-issues-for-a-repository#response-items-pull-request-one-of-0)

pull\_request

object | null

[​](https://gogs.io/api-reference/issues/list-issues-for-a-repository#response-items-created-at)

created\_at

string<date-time>

[​](https://gogs.io/api-reference/issues/list-issues-for-a-repository#response-items-updated-at)

updated\_at

string<date-time>

[List user issues](https://gogs.io/api-reference/issues/list-user-issues) [Create an issue](https://gogs.io/api-reference/issues/create-an-issue)

⌘I