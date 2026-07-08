# Source: https://gogs.io/api-reference/issues/list-user-issues

List issues assigned to the authenticated user

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/user/issues \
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

user

/

issues

List issues assigned to the authenticated user

cURL

```
curl --request GET \
  --url https://gogs.example.com/api/v1/user/issues \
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

[​](https://gogs.io/api-reference/issues/list-user-issues#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Query Parameters

[​](https://gogs.io/api-reference/issues/list-user-issues#parameter-page)

page

integer

Page number

[​](https://gogs.io/api-reference/issues/list-user-issues#parameter-state)

state

enum<string>

default:open

Filter by state

Available options:

`open`,

`closed`

#### Response

200 - application/json

Success

[​](https://gogs.io/api-reference/issues/list-user-issues#response-items-id)

id

integer

[​](https://gogs.io/api-reference/issues/list-user-issues#response-items-number)

number

integer

[​](https://gogs.io/api-reference/issues/list-user-issues#response-items-state)

state

enum<string>

Available options:

`open`,

`closed`

[​](https://gogs.io/api-reference/issues/list-user-issues#response-items-title)

title

string

[​](https://gogs.io/api-reference/issues/list-user-issues#response-items-body)

body

string

[​](https://gogs.io/api-reference/issues/list-user-issues#response-items-user)

user

object

Show child attributes

[​](https://gogs.io/api-reference/issues/list-user-issues#response-items-labels)

labels

object\[\]

Show child attributes

[​](https://gogs.io/api-reference/issues/list-user-issues#response-items-assignee-one-of-0)

assignee

object | null

Show child attributes

[​](https://gogs.io/api-reference/issues/list-user-issues#response-items-milestone-one-of-0)

milestone

object | null

Show child attributes

[​](https://gogs.io/api-reference/issues/list-user-issues#response-items-comments)

comments

integer

[​](https://gogs.io/api-reference/issues/list-user-issues#response-items-pull-request-one-of-0)

pull\_request

object | null

[​](https://gogs.io/api-reference/issues/list-user-issues#response-items-created-at)

created\_at

string<date-time>

[​](https://gogs.io/api-reference/issues/list-user-issues#response-items-updated-at)

updated\_at

string<date-time>

[Delete a hook](https://gogs.io/api-reference/webhooks/delete-a-hook) [List issues for a repository](https://gogs.io/api-reference/issues/list-issues-for-a-repository)

⌘I