# Source: https://gogs.io/api-reference/issues/create-an-issue

Create an issue

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "title": "<string>",
  "body": "<string>",
  "assignee": "<string>",
  "milestone": 123,
  "labels": [
    123
  ],
  "closed": false
}
'
```

201

```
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
```

POST

/

repos

/

{owner}

/

{repo}

/

issues

Create an issue

cURL

```
curl --request POST \
  --url https://gogs.example.com/api/v1/repos/{owner}/{repo}/issues \
  --header 'Authorization: <api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "title": "<string>",
  "body": "<string>",
  "assignee": "<string>",
  "milestone": 123,
  "labels": [
    123
  ],
  "closed": false
}
'
```

201

```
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
```

#### Authorizations

[​](https://gogs.io/api-reference/issues/create-an-issue#authorization-authorization)

Authorization

string

header

required

Personal access token. Use format: token {YOUR\_ACCESS\_TOKEN}

#### Path Parameters

[​](https://gogs.io/api-reference/issues/create-an-issue#parameter-owner)

owner

string

required

Repository owner

[​](https://gogs.io/api-reference/issues/create-an-issue#parameter-repo)

repo

string

required

Repository name

#### Body

application/json

[​](https://gogs.io/api-reference/issues/create-an-issue#body-title)

title

string

required

[​](https://gogs.io/api-reference/issues/create-an-issue#body-body)

body

string

[​](https://gogs.io/api-reference/issues/create-an-issue#body-assignee)

assignee

string

[​](https://gogs.io/api-reference/issues/create-an-issue#body-milestone)

milestone

integer

[​](https://gogs.io/api-reference/issues/create-an-issue#body-labels)

labels

integer\[\]

[​](https://gogs.io/api-reference/issues/create-an-issue#body-closed)

closed

boolean

default:false

#### Response

201

application/json

Created

[​](https://gogs.io/api-reference/issues/create-an-issue#response-id)

id

integer

[​](https://gogs.io/api-reference/issues/create-an-issue#response-number)

number

integer

[​](https://gogs.io/api-reference/issues/create-an-issue#response-state)

state

enum<string>

Available options:

`open`,

`closed`

[​](https://gogs.io/api-reference/issues/create-an-issue#response-title)

title

string

[​](https://gogs.io/api-reference/issues/create-an-issue#response-body)

body

string

[​](https://gogs.io/api-reference/issues/create-an-issue#response-user)

user

object

Show child attributes

[​](https://gogs.io/api-reference/issues/create-an-issue#response-labels)

labels

object\[\]

Show child attributes

[​](https://gogs.io/api-reference/issues/create-an-issue#response-assignee-one-of-0)

assignee

object | null

Show child attributes

[​](https://gogs.io/api-reference/issues/create-an-issue#response-milestone-one-of-0)

milestone

object | null

Show child attributes

[​](https://gogs.io/api-reference/issues/create-an-issue#response-comments)

comments

integer

[​](https://gogs.io/api-reference/issues/create-an-issue#response-pull-request-one-of-0)

pull\_request

object | null

[​](https://gogs.io/api-reference/issues/create-an-issue#response-created-at)

created\_at

string<date-time>

[​](https://gogs.io/api-reference/issues/create-an-issue#response-updated-at)

updated\_at

string<date-time>

[List issues for a repository](https://gogs.io/api-reference/issues/list-issues-for-a-repository) [Get a single issue](https://gogs.io/api-reference/issues/get-a-single-issue)

⌘I